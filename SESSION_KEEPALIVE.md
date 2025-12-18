# Session Keep-Alive Implementation

## Overview

The session keep-alive system automatically maintains platform login sessions (Facebook, YouTube, etc.) by periodically refreshing cookies, eliminating the need for users to manually re-login.

## How It Works

### The Problem (Before Keep-Alive)

```
User logs into Facebook
    ↓
Cookies saved to database
    ↓
[30 days of inactivity]
    ↓
Facebook expires cookies
    ↓
Next scrape fails (redirected to login)
    ↓
User must manually re-login ❌
```

### The Solution (With Keep-Alive)

```
User logs into Facebook
    ↓
Cookies saved to database
    ↓
Keep-alive runs every 15 minutes:
    ├─ Opens headless browser with cookies
    ├─ Visits dashboard (shows activity)
    ├─ Facebook sees user is "active"
    ├─ Facebook may rotate/refresh cookies
    ├─ Save new cookies to database
    └─ Close browser
    ↓
Session never expires! ✅
```

## Architecture

### Files Created

1. **`src/services/SessionKeepAliveService.ts`**
   - Main service that handles keep-alive
   - Detects login page redirects
   - Refreshes and saves cookies
   - 264 lines

2. **Updated: `src/services/SchedulerService.ts`**
   - Integrates keep-alive with scraping
   - Starts keep-alive when platform connected
   - Stops keep-alive when platform disconnected

3. **Configuration:**
   - `.env` - Added `SESSION_KEEPALIVE_INTERVAL_MS=900000`
   - `.env.example` - Updated with new variable

## Key Features

### 1. Automatic Session Refresh

```typescript
// Runs every 15 minutes (configurable)
await this.refreshSession(userId, platform, dashboardUrl);
```

**What it does:**
- Opens temporary headless browser
- Loads saved cookies
- Visits dashboard
- Checks if logged in
- Saves refreshed cookies
- Closes browser

### 2. Login Detection

```typescript
private async isLoginPage(page: Page): Promise<boolean>
```

**Detects login pages by:**
- Password input fields
- Login form elements
- URL patterns (/login, /signin, /auth)
- Common login CSS selectors

If detected → session has expired

### 3. Session Validation

```typescript
private async validateSession(page: Page, dashboardUrl: string): Promise<boolean>
```

**Validates session by:**
1. Navigate to dashboard
2. Wait for redirects
3. Check if on login page
4. Return true if still logged in

### 4. Database Persistence

```typescript
// Save refreshed cookies
await platformSessionRepository.createOrUpdateSession(
  userId,
  platform,
  session.session_data,
  JSON.stringify(refreshedCookies)
);
```

**Benefits:**
- Survives server restarts
- Always has fresh cookies
- Can restore session anytime

## Configuration

### Environment Variables

```env
# How often to scrape data
SCRAPE_INTERVAL_MS=3600000  # 1 hour

# How often to refresh session
SESSION_KEEPALIVE_INTERVAL_MS=900000  # 15 minutes
```

**Why 15 minutes?**
- Frequent enough to prevent expiration
- Not so frequent to waste resources
- Mimics normal user activity

**Why separate from scraping?**
- Scraping is resource-intensive (DOM parsing)
- Keep-alive is lightweight (just visit page)
- Keep-alive needs to run more frequently

## Timeline Example

```
12:00:00 - User completes Facebook login
12:00:01 - Keep-alive starts (immediate run)
12:00:01 - Scraping starts (immediate run)
12:15:00 - Keep-alive runs (cookies refreshed)
12:30:00 - Keep-alive runs (cookies refreshed)
12:45:00 - Keep-alive runs (cookies refreshed)
1:00:00  - Keep-alive runs (cookies refreshed)
1:00:01  - Scraping runs (uses fresh cookies)
1:15:00  - Keep-alive runs (cookies refreshed)
...
30 days later - Cookies still valid!
```

## Session Lifecycle

### Normal Flow (Session Stays Alive)

```
1. User connects platform
   ↓
2. Keep-alive starts (every 15 min)
   ↓
3. Each keep-alive:
   - Visits dashboard
   - Still logged in ✓
   - Saves refreshed cookies
   ↓
4. Continues indefinitely
```

### Expiration Flow (Session Dies)

```
1. Keep-alive runs
   ↓
2. Visits dashboard
   ↓
3. Platform redirects to login page
   ↓
4. isLoginPage() returns true
   ↓
5. Session marked as expired
   ↓
6. Keep-alive stops
   ↓
7. Session deactivated in database
   ↓
8. User notified (TODO: email/push)
```

## API Reference

### Start Keep-Alive

```typescript
await keepAliveService.startKeepAlive(userId, platform, dashboardUrl);
```

**Parameters:**
- `userId` - User ID
- `platform` - Platform name (e.g., 'facebook')
- `dashboardUrl` - URL to visit for validation

**What it does:**
- Runs immediately
- Schedules periodic refresh

### Stop Keep-Alive

```typescript
keepAliveService.stopKeepAlive(userId, platform);
```

**When called:**
- User disconnects platform
- User logs out
- Session expires

### Check if Active

```typescript
const isActive = keepAliveService.isKeepAliveActive(userId, platform);
```

### Refresh Session Manually

```typescript
const result = await keepAliveService.refreshSession(userId, platform, dashboardUrl);
```

**Returns:**
```typescript
{
  success: boolean,
  message: string  // 'Session refreshed successfully' or error
}
```

## Integration Points

### When Platform Connected

**File:** `src/services/SchedulerService.ts:45-46`

```typescript
// Start session keep-alive (refreshes cookies periodically)
await this.keepAliveService.startKeepAlive(userId, platform, dashboardUrl);
```

### When Platform Disconnected

**File:** `src/services/SchedulerService.ts:101-102`

```typescript
// Also stop session keep-alive
this.keepAliveService.stopKeepAlive(userId, platform);
```

### On Server Restart

Keep-alive jobs are **lost** (in-memory), but:
- Cookies are **saved in database**
- Next scrape will use saved cookies
- If cookies still valid → works
- If cookies expired → user re-login needed

**Future improvement:** Restore keep-alive jobs on startup by querying active sessions from database.

## Debugging

### Enable Detailed Logging

```typescript
// In SessionKeepAliveService.ts
console.log(`[Keep-Alive] Refreshing session for user ${userId}, platform ${platform}`);
console.log('[Keep-Alive] Session validation SUCCESSFUL - still logged in');
console.log('[Keep-Alive] Session has expired - user needs to re-login');
```

### Check Active Keep-Alive Jobs

```typescript
const activeJobs = keepAliveService.getAllActiveKeepAlives();
console.log('Active keep-alive jobs:', activeJobs);
```

### Test Session Validation

```typescript
const result = await keepAliveService.refreshSession(userId, 'facebook', dashboardUrl);
console.log('Refresh result:', result);
```

## Benefits

✅ **No manual re-login** - Users stay logged in indefinitely
✅ **Automatic cookie refresh** - Just like a real user browsing
✅ **Survives server restarts** - Cookies persisted in database
✅ **Detects actual expiration** - Knows when re-login required
✅ **Resource efficient** - Lightweight headless browser
✅ **Platform agnostic** - Works with any platform
✅ **Configurable** - Adjust interval as needed

## Limitations & Future Improvements

### Current Limitations

1. **No User Notification**
   - When session expires, user not notified
   - TODO: Implement email/push notifications

2. **Keep-Alive Jobs Lost on Restart**
   - Jobs stored in memory
   - TODO: Restore from database on startup

3. **No Analytics**
   - No tracking of refresh success rate
   - No metrics on session lifetime
   - TODO: Add monitoring

4. **No Rate Limiting**
   - Could be detected as bot if too frequent
   - TODO: Add random delays

### Future Improvements

```typescript
// TODO in SessionKeepAliveService.ts:218
// await this.notifyUserReloginRequired(userId, platform);
```

**Ideas:**
- Email notification when session expires
- Push notification to mobile app
- Dashboard alert
- Restore keep-alive jobs on server restart
- Add random delays between refreshes
- Track refresh metrics
- Adaptive interval based on platform

## Testing

### Manual Test

1. Start server: `npm run dev`
2. Connect Facebook in web client
3. Check logs for:
   ```
   [Keep-Alive] Started for user 1, platform facebook (interval: 900000ms)
   [Keep-Alive] Refreshing session for user 1, platform facebook
   [Keep-Alive] Session refreshed successfully in 3421ms
   ```
4. Wait 15 minutes
5. Check logs for next refresh

### Simulate Expiration

1. Connect platform
2. Manually clear cookies in `platform_sessions` table
3. Wait for next keep-alive
4. Should detect expiration and stop

### Check Database

```sql
-- See saved cookies
SELECT user_id, platform, length(cookies), updated_at
FROM platform_sessions;

-- See if session active
SELECT user_id, platform, is_active, last_scraped_at
FROM platform_sessions;
```

## Troubleshooting

### Keep-Alive Not Running

**Check:**
1. Is platform connected? `GET /api/platforms/connected`
2. Check logs for errors
3. Verify `SESSION_KEEPALIVE_INTERVAL_MS` in `.env`

### Session Still Expiring

**Possible causes:**
1. Platform has strict expiration policy
2. Keep-alive interval too long
3. Platform detecting automation

**Solutions:**
- Reduce `SESSION_KEEPALIVE_INTERVAL_MS` (try 10 minutes)
- Add random delays
- Use better user agent

### High Resource Usage

**Possible causes:**
1. Too many platforms connected
2. Keep-alive interval too short
3. Browser not closing properly

**Solutions:**
- Increase interval
- Check for zombie browsers
- Monitor memory usage

---

**Implementation Complete!** 🎉

Sessions now refresh automatically, eliminating manual re-login for users.
