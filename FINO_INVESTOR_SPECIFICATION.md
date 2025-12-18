# Fino Earnings Aggregator
## Technical Specification for Investors

**Version:** 1.0
**Date:** December 18, 2025
**Status:** Investment Review

---

## Executive Summary

**Fino** is a comprehensive earnings aggregation platform designed for content creators who monetize across multiple platforms. The application consolidates financial data from various content platforms (OnlyFans, YouTube, TikTok, Facebook, etc.) into a unified dashboard with advanced analytics, filtering, and visualization tools.

### The Problem

Modern content creators typically earn income from 5-10+ different platforms simultaneously. Managing earnings across these platforms is challenging:
- Each platform has its own dashboard with different layouts and data formats
- No unified view of total earnings
- Difficult to track trends across platforms
- Time-consuming to compile tax documentation
- Hard to make data-driven content decisions

### The Solution

Fino provides a single, unified dashboard that:
- **Aggregates earnings** from all connected platforms automatically
- **Normalizes data** into a consistent format for easy analysis
- **Provides analytics** with charts, trends, and insights
- **Tracks all transaction types** (subscriptions, tips, ad revenue, sponsorships, etc.)
- **Updates automatically** through scheduled synchronization
- **Maintains security** with encrypted credential storage

### Target Market

- **Primary**: Content creators earning $50K+ annually across multiple platforms
- **Secondary**: Creator management agencies and multi-channel networks
- **Market Size**: 50M+ content creators worldwide, 2M+ earning $50K+

---

## Table of Contents

1. [Application Overview](#1-application-overview)
2. [System Architecture](#2-system-architecture)
3. [User Interaction Flows](#3-user-interaction-flows)
4. [Data Model](#4-data-model)
5. [Platform Integration Strategy](#5-platform-integration-strategy)
6. [Security & Compliance](#6-security--compliance)
7. [Technology Stack](#7-technology-stack)
8. [Scalability & Performance](#8-scalability--performance)
9. [Development Roadmap](#9-development-roadmap)
10. [Competitive Advantages](#10-competitive-advantages)

---

## 1. Application Overview

### 1.1 Core Features

**Unified Dashboard**
- Real-time view of total earnings across all platforms
- Monthly, quarterly, and annual summaries
- Currency normalization (all amounts converted to user's preferred currency)

**Multi-Platform Support**
- Support for 15+ major content platforms at launch
- Two integration methods: API-based and web scraping
- Automatic detection of best integration method per platform

**Advanced Analytics**
- Earnings by platform visualization
- Earnings by transaction type (subscriptions, tips, ad revenue, etc.)
- Time-series analysis with customizable date ranges
- Top performers by content type
- Revenue trends and forecasting

**Automated Synchronization**
- Scheduled data pulls (configurable frequency per platform)
- Real-time sync available for supported platforms
- Automatic retry logic for failed syncs
- User notifications for sync issues

**Transaction-Level Details**
- View individual transactions with full details
- Search and filter by date, platform, amount, type
- Export capabilities for accounting/tax purposes
- Dispute tracking and resolution status

**Session Management** (for web scraping platforms)
- Automated maintenance of logged-in sessions
- Session health monitoring
- Automatic refresh of credentials
- User notifications when re-authentication needed

### 1.2 Supported Platforms

**Launch Platforms (API Integration):**
1. OnlyFans - Subscription and tip-based content
2. YouTube - Ad revenue and memberships
3. Patreon - Subscription patronage
4. Twitch - Streaming revenue and subscriptions

**Launch Platforms (Web Scraping):**
5. Facebook Creator Studio - Video ad revenue
6. TikTok Creator Fund - Video performance payments
7. Instagram Creator Fund - Reels and content revenue
8. Spotify for Artists - Music streaming revenue
9. Substack - Newsletter subscriptions

**Phase 2 Platforms:**
- Snapchat Spotlight
- Pinterest Creator Fund
- Medium Partner Program
- Ko-fi
- Buy Me a Coffee
- Gumroad

### 1.3 User Interface

**Web Application**
- Responsive design for desktop and tablet
- Modern, intuitive interface
- Real-time updates
- Interactive charts and visualizations
- Dark mode support

**Mobile Application**
- Native iOS and Android apps
- Shared codebase (React Native)
- Push notifications for milestones and issues
- Biometric authentication
- On-the-go earnings monitoring

---

## 2. System Architecture

### 2.1 High-Level Architecture

The Fino platform is built on a modern, scalable, multi-tier architecture:

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Layer                              │
│                                                                   │
│     Web Application (React)    Mobile App (React Native)        │
│     - Dashboard UI              - iOS/Android                    │
│     - Analytics & Charts        - Push Notifications             │
│     - Platform Management       - Biometric Auth                 │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                   HTTPS/REST API
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                      API Gateway Layer                           │
│                                                                   │
│     - Authentication & Authorization (JWT)                       │
│     - Request Validation & Rate Limiting                         │
│     - Load Balancing                                             │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                     Application Layer                            │
│                                                                   │
│   User Management    Platform Integration    Analytics Service  │
│   Service            Service                                     │
│                                                                   │
│   Earnings           Session Management      Notification        │
│   Aggregation        Service                 Service             │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                  Integration Layer                               │
│                                                                   │
│   API Integrations              Web Scrapers                     │
│   - OnlyFans                    - Facebook                       │
│   - YouTube                     - TikTok                         │
│   - Patreon                     - Instagram                      │
│   - Twitch                      - Others                         │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                  Background Jobs Layer                           │
│                                                                   │
│   Earnings Sync        Session Keep-Alive    Data Validation    │
│   Scheduler            Scheduler             Jobs                │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                      Data Layer                                  │
│                                                                   │
│   PostgreSQL           Redis Cache           File Storage        │
│   - Users              - Sessions            - Logs              │
│   - Earnings           - Job Queue           - Backups           │
│   - Platforms          - Cache                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Component Responsibilities

**Client Layer**
- User interface rendering and interaction
- Data visualization (charts, graphs, tables)
- Local state management
- Client-side validation

**API Gateway Layer**
- User authentication and authorization
- Request/response validation
- Rate limiting to prevent abuse
- Load distribution across servers

**Application Layer**
- Business logic execution
- Service orchestration
- Data transformation and aggregation
- Transaction management

**Integration Layer**
- Platform-specific API clients
- Web scraping engines
- Data mapping and normalization
- Error handling and retry logic

**Background Jobs Layer**
- Scheduled earnings synchronization
- Session maintenance for web scraping
- Data validation and cleanup
- Automated notifications

**Data Layer**
- Persistent storage (PostgreSQL)
- Session and cache storage (Redis)
- File storage for logs and backups

### 2.3 Key Architectural Principles

**Scalability**
- Horizontal scaling of API servers
- Stateless application design
- Database read replicas for analytics
- Queue-based job processing

**Reliability**
- Automatic retry logic for failed operations
- Health monitoring of all services
- Graceful degradation when platforms are unavailable
- Comprehensive error logging

**Security**
- End-to-end encryption for sensitive data
- Secure credential storage (AES-256-GCM)
- JWT-based authentication
- Regular security audits

**Maintainability**
- Modular architecture
- Clear separation of concerns
- Comprehensive documentation
- Standardized coding practices

---

## 3. User Interaction Flows

### 3.1 User Registration Flow

**Step-by-Step Process:**

1. **Access Application**
   - User navigates to Fino website or downloads mobile app
   - Presented with login/signup screen

2. **Create Account**
   - User provides: email, username, password
   - Optional: first name, last name
   - System validates input (unique email/username, strong password)

3. **Account Creation**
   - Password is securely hashed (bcrypt)
   - User record created in database
   - Verification email sent (optional)

4. **Authentication**
   - JWT access token generated (15-minute expiration)
   - JWT refresh token generated (30-day expiration)
   - Tokens returned to client

5. **Dashboard Access**
   - User redirected to empty dashboard
   - Prompted to connect first platform

**Security Measures:**
- Passwords never stored in plain text
- Email verification to prevent fake accounts
- Rate limiting on registration endpoint
- CAPTCHA to prevent bot registrations

### 3.2 API-Based Platform Connection Flow

This flow applies to platforms with public APIs (OnlyFans, YouTube, Patreon, etc.)

**Step-by-Step Process:**

1. **Platform Selection**
   - User clicks "Connect Platform" button
   - Presented with list of supported platforms
   - Selects desired platform (e.g., "OnlyFans")

2. **Credential Input**
   - System displays platform-specific form
   - For OnlyFans: User enters their OnlyFans user ID
   - Instructions provided: "Find your user ID in account settings"
   - Optional: API key if required by platform

3. **Validation**
   - System makes test API call to platform
   - Verifies credentials are valid
   - Checks that user has necessary permissions

4. **Connection Established**
   - Credentials encrypted using AES-256-GCM
   - Connection record stored in database
   - Connection marked as "active"

5. **Initial Synchronization**
   - System immediately triggers first sync
   - Fetches all historical earnings data
   - Progress shown to user in real-time
   - Typical initial sync: 30 seconds - 2 minutes

6. **Data Processing**
   - Raw data from platform API mapped to standard format
   - Transactions inserted into unified earnings table
   - Currency conversions applied
   - User notified of success: "Successfully imported 247 transactions"

7. **Scheduled Sync Setup**
   - Recurring sync job scheduled (default: every 60 minutes)
   - User can adjust frequency in settings
   - Background process runs automatically

**User Experience:**
- Clear, step-by-step instructions
- Real-time progress indicators
- Success confirmation with transaction count
- Immediate visibility of earnings in dashboard

### 3.3 Web Scraping Platform Connection Flow

This flow applies to platforms without public APIs (Facebook, TikTok, Instagram, etc.)

**Step-by-Step Process:**

1. **Platform Selection**
   - User clicks "Connect Platform"
   - Selects platform that requires web login (e.g., "Facebook")
   - System detects scraping-type integration

2. **Login Instruction**
   - User shown clear instructions:
     - "We'll open a browser window"
     - "Please log into your Facebook Creator Studio account"
     - "We never see or store your password"
   - User clicks "Start Login Process"

3. **Browser Launch**
   - System opens visible browser window (Puppeteer)
   - Browser navigates to platform login page
   - User sees actual Facebook login screen
   - Connection record created with "pending_login" status

4. **Manual Login**
   - User enters credentials in browser
   - Completes any 2FA requirements
   - Navigates to earnings dashboard
   - User confirms in Fino app: "I'm Logged In"

5. **Session Capture**
   - System extracts browser cookies
   - Detects current dashboard URL
   - Closes visible browser window
   - Encrypts and stores cookies

6. **Session Validation**
   - Opens headless browser with saved cookies
   - Navigates to dashboard
   - Verifies successful login (not redirected to login page)
   - Confirms earnings data is accessible

7. **Initial Scrape**
   - Extracts earnings data from dashboard
   - Uses CSS selectors to identify data elements
   - Parses amounts, dates, descriptions
   - Maps to standard transaction format

8. **Data Import**
   - Scraped data inserted into earnings table
   - Currency normalization applied
   - User notified: "Successfully imported 143 transactions"

9. **Automated Maintenance Setup**
   - **Recurring Scrape**: Scheduled every 60 minutes
   - **Keep-Alive Job**: Scheduled every 15 minutes
     - Refreshes session cookies
     - Detects if session expired
     - Notifies user if re-login needed

**Session Management:**

The keep-alive job ensures sessions remain active:

- **Every 15 minutes:**
  - Opens headless browser with saved cookies
  - Navigates to dashboard
  - Checks if still logged in

- **If session valid:**
  - Extracts refreshed cookies
  - Updates stored cookies
  - Continues normal operation

- **If session expired:**
  - Marks connection as inactive
  - Stops sync and keep-alive jobs
  - Emails user: "Your Facebook session expired, please reconnect"
  - Shows in-app notification

**User Experience:**
- No password ever sent to our servers
- Clear progress at each step
- Transparent about what's happening
- Immediate feedback on success/failure

### 3.4 Viewing Earnings Dashboard

**Main Dashboard View:**

1. **Summary Cards** (top of page)
   - Total Earnings (all-time)
   - This Month's Earnings
   - Connected Platforms Count
   - Last Sync Status

2. **Earnings Chart**
   - Time-series graph (line or bar chart)
   - Selectable date ranges: 7 days, 30 days, 90 days, 1 year, all-time
   - Breakdown by platform (stacked or grouped)
   - Hover for detailed tooltips

3. **Platform Breakdown**
   - Pie chart or bar chart
   - Shows earnings percentage by platform
   - Click platform to drill down

4. **Recent Transactions Table**
   - Last 50 transactions
   - Columns: Date, Platform, Type, Amount, Description
   - Sortable and filterable
   - Click row for full details

5. **Connected Platforms Panel**
   - List of connected platforms
   - Status indicator (active, syncing, error)
   - Last sync time
   - Manual sync button
   - Settings/disconnect options

**Filtering & Search:**

Users can filter earnings by:
- Date range (custom picker)
- Platform (multi-select)
- Transaction type (subscription, tip, ad_revenue, etc.)
- Amount range (min/max)
- Search description text

**Export Capabilities:**

- Export to CSV for all transactions
- Export to PDF report with charts
- Date range selection for exports
- Useful for tax preparation and accounting

---

## 4. Data Model

### 4.1 Overview

The Fino data model is designed around a **single unified earnings table** that stores all transaction types from all platforms. This approach provides:
- Consistent data structure across platforms
- Simplified analytics queries
- Easy addition of new platforms
- Flexible platform-specific metadata storage

### 4.2 Core Database Tables

#### Users Table

Stores user account information.

**Key Fields:**
- User ID (unique identifier)
- Email (unique, required)
- Username (unique, required)
- Password Hash (bcrypt hashed, never plain text)
- First Name, Last Name
- Timezone (for accurate date display)
- Currency Preference (USD, EUR, GBP, etc.)
- Account Status (active/inactive)
- Email Verified (boolean)
- Created Date, Last Login Date

**Purpose:**
- User authentication
- Account management
- Personalization settings

#### Platforms Table

Master list of all supported content platforms.

**Key Fields:**
- Platform ID (unique identifier)
- Platform Code (e.g., "onlyfans", "youtube", "tiktok")
- Platform Name (display name)
- Integration Type ("api" or "scraping")
- Active Status (boolean)
- Requires OAuth (boolean)
- Base URL
- Documentation URL
- Icon URL

**Purpose:**
- Central registry of supported platforms
- Configuration reference
- UI display information

**Current Platforms:**
1. OnlyFans (API)
2. YouTube (API)
3. Patreon (API)
4. Twitch (API)
5. Facebook Creator Studio (Scraping)
6. TikTok Creator Fund (Scraping)
7. Instagram (Scraping)
8. Spotify for Artists (Scraping)
9. Substack (Scraping)

#### User Platform Connections Table

Links users to their connected platforms and stores connection credentials.

**Key Fields:**
- Connection ID (unique identifier)
- User ID (foreign key to users)
- Platform ID (foreign key to platforms)

**For API Integrations:**
- Platform User ID (user's ID on external platform)
- API Key (encrypted)
- API Secret (encrypted)
- OAuth Token (encrypted)
- OAuth Refresh Token (encrypted)
- OAuth Token Expiration

**For Web Scraping:**
- Session Cookies (encrypted browser cookies)
- Login URL
- Dashboard URL
- Scraping Configuration (custom CSS selectors)

**Common Fields:**
- Active Status (boolean)
- Last Sync Timestamp
- Last Sync Status (success/failed/partial/pending)
- Last Sync Error Message
- Sync Frequency (minutes between syncs)
- Created Date, Updated Date

**Purpose:**
- Store connection state
- Manage credentials securely
- Track sync status
- Configure sync frequency

#### Earnings Table (Core Table)

**This is the heart of the system** - stores ALL transactions from ALL platforms in a unified format.

**Transaction Identity:**
- Earning ID (unique identifier)
- User ID (foreign key to users)
- Platform Connection ID (foreign key)
- Platform ID (foreign key to platforms)
- External Transaction ID (platform's transaction ID, if available)

**Transaction Classification:**
- Transaction Type (subscription, tip, ad_revenue, paid_message, etc.)
- Transaction Category (revenue, payout, refund, chargeback, fee)

**Financial Data:**
- Amount (decimal, original currency)
- Currency (ISO currency code: USD, EUR, GBP, etc.)
- Amount USD (normalized for analytics)
- Platform Fee (if applicable)
- Platform Fee Currency
- Net Amount (after fees)

**Temporal Data:**
- Transaction Date (when transaction occurred)
- Posted Date (when transaction was posted/settled)
- Payout Date (when paid out to creator)

**Descriptive Data:**
- Description (transaction description)
- Payer Information (JSON: username, display name, subscriber status)
- Content Information (JSON: content type, content ID, title)

**Metadata:**
- Raw Data (JSON: original response from platform)
- Additional Metadata (JSON: platform-specific fields)
- Data Source (api or scraping)
- Scraped Timestamp
- Verified Flag (manual verification)
- Deleted Flag (soft delete)
- Created Date, Updated Date

**Purpose:**
- Single source of truth for all earnings
- Support analytics across platforms
- Transaction-level detail for auditing
- Flexible storage for platform differences

**Transaction Type Taxonomy:**

To ensure consistency, we use standardized transaction types:

**Revenue Types:**
- `subscription` - Recurring subscriptions
- `subscription_renewal` - Auto-renewals
- `tip` - Direct tips/donations
- `paid_message` - Paid DMs
- `paid_post` - Pay-per-view posts
- `paid_content` - Pay-per-view videos/photos
- `ad_revenue` - Advertising revenue
- `merchandise` - Merchandise sales
- `gift` - Virtual gifts
- `super_chat` - Live stream donations
- `channel_membership` - Platform memberships
- `sponsorship` - Brand deals
- `affiliate` - Affiliate commissions

**Expense Types:**
- `platform_fee` - Service fees
- `chargeback` - Payment chargebacks
- `refund` - Refunds issued
- `tax_withholding` - Taxes withheld

**Payout Types:**
- `payout_pending` - Pending withdrawal
- `payout_completed` - Paid out
- `payout_failed` - Failed payout

#### Platform Integration Configs Table

Stores platform-specific technical configuration.

**API Configuration:**
- API Base URL
- API Endpoints (JSON map)
- Authentication Method (api_key, oauth2, bearer_token)
- Rate Limit (requests per minute)
- Rate Limit Window (seconds)

**Web Scraping Configuration:**
- Default CSS Selectors (JSON)
- Wait Time (milliseconds after page load)
- Pagination Configuration (JSON)

**Data Mapping:**
- Field Mappings (platform fields → our fields)
- Transaction Type Mappings (platform types → our types)

**Session Management:**
- Session Duration (hours)
- Keep-Alive Interval (minutes)

**Purpose:**
- Technical configuration per platform
- Centralized integration settings
- Easy updates without code changes

#### Sync Jobs Table

Tracks all data synchronization jobs for monitoring and debugging.

**Key Fields:**
- Job ID (unique identifier)
- User ID (foreign key)
- Platform Connection ID (foreign key)
- Job Type (scheduled, manual, initial)
- Status (pending, running, completed, failed, cancelled)

**Timing:**
- Started Timestamp
- Completed Timestamp
- Execution Time (milliseconds)

**Results:**
- Records Fetched
- Records Inserted
- Records Updated
- Records Skipped

**Error Handling:**
- Error Message
- Error Stack Trace
- Retry Count
- Max Retries

**Configuration:**
- Job Configuration (JSON: date ranges, options)

**Purpose:**
- Monitor sync performance
- Debug sync failures
- Track sync history
- Generate reports

#### Audit Logs Table

Comprehensive audit trail for compliance and security.

**Key Fields:**
- Log ID (unique identifier)
- User ID (foreign key, nullable)
- Action (e.g., "user.login", "platform.connected")
- Entity Type (user, platform_connection, earnings)
- Entity ID
- Old Values (JSON snapshot before change)
- New Values (JSON snapshot after change)
- IP Address
- User Agent (browser/device info)
- Timestamp

**Purpose:**
- Security auditing
- Compliance requirements
- Debugging user issues
- Fraud detection

### 4.3 Data Model Diagram

```
                    ┌─────────────┐
                    │    users    │
                    └──────┬──────┘
                           │
                           │ 1:N (one user, many connections)
                           │
                           ▼
            ┌──────────────────────────────┐
            │ user_platform_connections    │
            └──────┬───────────────────────┘
                   │
                   │ 1:N (one connection, many earnings)
                   │
                   ▼
            ┌──────────────┐
            │   earnings   │ ◄─── Core Table (all transactions)
            └──────────────┘


┌──────────────────────────────┐
│ user_platform_connections    │
└──────┬───────────────────────┘
       │
       │ N:1 (many connections to one platform)
       │
       ▼
┌─────────────────┐
│   platforms     │
└──────┬──────────┘
       │
       │ 1:1 (one platform, one config)
       │
       ▼
┌─────────────────────────────┐
│ platform_integration_configs│
└─────────────────────────────┘


┌──────────────────────────────┐
│ user_platform_connections    │
└──────┬───────────────────────┘
       │
       │ 1:N (one connection, many sync jobs)
       │
       ▼
┌──────────────┐
│  sync_jobs   │
└──────────────┘
```

### 4.4 Data Flow

**Inbound Data Flow (Sync):**

1. Scheduled job triggers sync for a platform connection
2. Integration service fetches data from platform (API or scraping)
3. Raw platform data mapped to standardized transaction format
4. System checks for duplicate transactions
5. New transactions inserted, existing ones updated if changed
6. Currency conversion to USD applied
7. Sync job record updated with results
8. User notified if any errors occurred

**Outbound Data Flow (Analytics):**

1. User requests dashboard view
2. API queries earnings table with filters
3. Aggregations calculated (sum, group by, etc.)
4. Results returned to client
5. Client renders charts and tables
6. Results cached in Redis for subsequent requests

### 4.5 Data Retention & Privacy

**Retention Policy:**
- Earnings data: Retained indefinitely (unless user requests deletion)
- Sync jobs: Last 1000 jobs per connection retained
- Audit logs: Retained for 2 years
- Deleted users: All associated data permanently deleted after 30-day grace period

**Privacy Measures:**
- All sensitive data encrypted at rest
- PII (personally identifiable information) anonymized in logs
- Users can export all their data (GDPR compliance)
- Users can request complete data deletion

---

## 5. Platform Integration Strategy

### 5.1 Integration Approach

Fino supports two integration methods, selected based on platform capabilities:

**Method 1: API Integration** (Preferred)
- Used when platform provides official public API
- Most reliable and stable approach
- Faster and more efficient
- Better rate limits and data freshness
- Examples: OnlyFans, YouTube, Patreon, Twitch

**Method 2: Web Scraping Integration** (Fallback)
- Used when no public API available
- Extracts data from web dashboard
- Requires session management
- More fragile (changes when UI changes)
- Examples: Facebook, TikTok, Instagram

### 5.2 Common Integration Interface

All platform integrations implement a common interface, regardless of integration method:

**Core Methods:**

1. **Validate Connection**
   - Tests that credentials/session are valid
   - Returns success or error message
   - Used before establishing connection

2. **Fetch Earnings**
   - Retrieves earnings data from platform
   - Accepts date range parameters
   - Returns standardized transaction list
   - Handles pagination automatically

3. **Check Connection Health**
   - Verifies connection still works
   - Used by monitoring systems
   - Returns health status

4. **Get Recommended Sync Frequency**
   - Returns optimal sync interval for this platform
   - Based on platform rate limits and data update frequency
   - Examples: YouTube (60 min), TikTok (120 min)

**Standardized Transaction Format:**

All platforms return transactions in this format:

- External Transaction ID (platform's ID, if available)
- Transaction Type (from our taxonomy)
- Transaction Category (revenue, payout, refund, etc.)
- Amount (original currency)
- Currency (ISO code)
- Platform Fee (if applicable)
- Net Amount (after fees)
- Transaction Date
- Posted Date (if different)
- Payout Date (if applicable)
- Description
- Payer Information (who paid, their status)
- Content Information (what content generated this)
- Raw Data (original platform response)
- Metadata (additional fields)

This standardization allows the rest of the system to work identically regardless of platform.

### 5.3 API Integration Details

**Example: OnlyFans Integration**

**API Configuration:**
- Base URL: `https://api.onlyfans.com/v1`
- Authentication: API Key in header
- Rate Limit: 100 requests/minute

**Endpoints Used:**
- `GET /{account_id}/transactions` - Fetch individual transactions
  - Supports pagination (cursor-based)
  - Returns: transaction ID, type, amount, date, payer info
- `GET /{account_id}/balance` - Current balance
  - Used for connection validation

**Data Mapping:**
- OnlyFans "tip" → Our "tip"
- OnlyFans "subscription" → Our "subscription"
- OnlyFans "message" → Our "paid_message"
- OnlyFans "post" → Our "paid_post"

**Sync Process:**
1. Make authenticated API call to transactions endpoint
2. Fetch all transactions since last sync
3. Handle pagination (fetch next page until no more)
4. Map each transaction to standard format
5. Insert/update in earnings table
6. Record sync job results

**Error Handling:**
- Invalid API key → Notify user to update credentials
- Rate limit exceeded → Wait and retry
- Platform downtime → Retry with exponential backoff

### 5.4 Web Scraping Integration Details

**Example: Facebook Creator Studio Integration**

**Configuration:**
- Login URL: `https://www.facebook.com/login`
- Dashboard URL: `https://business.facebook.com/creatorstudio/monetization`
- Session Duration: 24 hours
- Keep-Alive Interval: 15 minutes

**CSS Selectors:**
```
Earnings Row: div[data-testid="earnings-row"]
Date: div[data-testid="earnings-date"]
Amount: div[data-testid="earnings-amount"]
Type: div[data-testid="earnings-type"]
Description: div[data-testid="earnings-description"]
```

**Login Process:**
1. User logs in manually via visible browser
2. System captures cookies after successful login
3. Cookies encrypted and stored
4. Session validated by loading dashboard

**Scraping Process:**
1. Open headless browser
2. Load saved cookies
3. Navigate to earnings dashboard
4. Wait for page load (network idle + 5 seconds)
5. Execute JavaScript to extract data using selectors
6. Parse extracted data (amounts, dates, descriptions)
7. Map to standard transaction format
8. Insert/update in earnings table
9. Close browser

**Session Keep-Alive:**
- Every 15 minutes:
  - Open headless browser with cookies
  - Navigate to dashboard
  - Check for login redirect (indicates session expired)
  - If logged in: Save refreshed cookies
  - If expired: Notify user to reconnect

**Challenges & Solutions:**

**Challenge:** UI changes break selectors
- **Solution:** Multiple fallback selectors, AI-assisted selector detection

**Challenge:** Session expires unpredictably
- **Solution:** Frequent keep-alive checks, immediate user notification

**Challenge:** Anti-scraping measures (CAPTCHA, rate limits)
- **Solution:** Residential proxies, human-like behavior simulation, respectful scraping intervals

### 5.5 Adding New Platforms

**Process for Adding a New Platform:**

1. **Research Phase**
   - Determine if platform has public API
   - Document API endpoints, authentication, rate limits
   - Or document web dashboard structure and selectors
   - Identify available earnings data fields

2. **Configuration Phase**
   - Add platform to platforms table
   - Create integration config entry
   - Define field mappings
   - Define transaction type mappings

3. **Implementation Phase**
   - Create integration class (API or Scraping)
   - Implement common interface methods
   - Implement platform-specific mapping logic
   - Add error handling

4. **Testing Phase**
   - Test with real platform account
   - Verify data accuracy
   - Test edge cases (no data, errors, pagination)
   - Test session expiration (for scraping)

5. **Launch Phase**
   - Deploy integration to production
   - Make available to users
   - Monitor for errors
   - Gather user feedback

**Timeline:** Approximately 1-2 weeks per platform integration

---

## 6. Security & Compliance

### 6.1 Security Architecture

**Data Encryption**

**At Rest:**
- API keys and tokens: AES-256-GCM encryption
- Session cookies: AES-256-GCM encryption
- Passwords: bcrypt hashing (one-way, never decrypted)
- Database backups: Encrypted before storage

**In Transit:**
- All API communication: HTTPS/TLS 1.3
- Mobile apps: Certificate pinning to prevent man-in-the-middle attacks
- WebSockets (if used): WSS (secure WebSocket)

**Key Management:**
- Encryption keys stored in secure key management service
- Keys rotated every 90 days
- Separate keys for production and staging environments
- Keys never committed to version control

**Authentication & Authorization**

**User Authentication:**
- JWT (JSON Web Token) based authentication
- Access tokens: 15-minute expiration (short-lived)
- Refresh tokens: 30-day expiration (long-lived)
- Tokens stored in httpOnly cookies (web) or secure storage (mobile)

**Multi-Factor Authentication (Planned):**
- Time-based One-Time Password (TOTP)
- SMS backup codes
- Recovery codes for account recovery

**Authorization:**
- Role-based access control (user, admin)
- Users can only access their own data
- Platform connections scoped to specific user

**API Security**

**Rate Limiting:**
- Authentication endpoints: 10 requests per 15 minutes per IP
- General API: 1,000 requests per hour per user
- Platform connection: 5 requests per minute per user
- Manual sync: 10 requests per hour per user

**Request Validation:**
- All inputs sanitized to prevent injection attacks
- Schema validation for all API requests
- SQL injection prevention via parameterized queries
- XSS prevention via output encoding

**CORS (Cross-Origin Resource Sharing):**
- Restricted to known domains (web app, mobile app)
- Credentials required for all requests

**Platform Credential Security**

**Storage:**
- Never logged or displayed in plaintext
- Encrypted immediately upon receipt
- Decrypted only in memory during API calls
- Memory cleared immediately after use

**Access:**
- Only background job workers can decrypt credentials
- Admin users cannot view encrypted credentials
- Audit log created for all credential access

**Rotation:**
- Users can update credentials without disconnecting
- System detects expired/invalid credentials
- User notified to update when necessary

### 6.2 Compliance

**GDPR Compliance (European Union):**
- Right to access: Users can export all their data
- Right to deletion: Users can delete account and all data
- Right to rectification: Users can update incorrect data
- Data portability: Export in machine-readable format (JSON/CSV)
- Privacy by design: Minimal data collection, encrypted storage

**CCPA Compliance (California):**
- Right to know: Users can see what data we collect
- Right to delete: Same as GDPR
- Right to opt-out: Users control data sharing (none by default)

**SOC 2 Type II (Planned):**
- Security controls audit
- Availability monitoring
- Processing integrity verification
- Confidentiality measures
- Privacy protection

**PCI DSS (Not Applicable):**
- Fino does not process credit card payments
- All payments handled by third-party processors (Stripe, etc.)

### 6.3 Privacy Measures

**Data Minimization:**
- Only collect data necessary for service function
- No tracking cookies or analytics without consent
- No sale of user data (ever)

**Anonymization:**
- Personal identifiable information (PII) anonymized in logs
- Analytics data aggregated and anonymized
- Error reports scrubbed of PII before submission

**User Control:**
- Users control which platforms to connect
- Users can disconnect platforms anytime
- Users can delete specific transactions
- Users can delete entire account

**Transparency:**
- Clear privacy policy in plain language
- Notification of any data breaches within 72 hours
- Regular transparency reports

### 6.4 Security Monitoring

**Intrusion Detection:**
- Unusual login patterns detected
- Multiple failed login attempts trigger account lock
- Geographic anomalies flagged for review

**Audit Logging:**
- All user actions logged with timestamp
- All API calls logged
- All credential access logged
- Logs retained for 2 years

**Vulnerability Management:**
- Regular security audits
- Dependency scanning for known vulnerabilities
- Penetration testing (annual)
- Bug bounty program (planned)

**Incident Response:**
- 24/7 security monitoring
- Defined incident response plan
- User notification within 24 hours of confirmed breach
- Post-incident review and remediation

---

## 7. Technology Stack

### 7.1 Backend Technologies

**Core Platform:**
- **Runtime:** Node.js 18 LTS (Long-Term Support)
- **Language:** TypeScript 5+ (type safety, modern JavaScript features)
- **Framework:** Express.js 4.18 (battle-tested, lightweight, extensible)

**Why Node.js + TypeScript:**
- Excellent for I/O-intensive operations (API calls, web scraping)
- Large ecosystem of packages
- Same language across frontend and backend (developer efficiency)
- Strong typing reduces bugs in production
- High performance for concurrent requests

**Database:**
- **Primary Database:** PostgreSQL 15+
  - Robust, proven relational database
  - Excellent JSON support (JSONB for flexible data)
  - Strong consistency guarantees
  - Advanced indexing capabilities
  - Open source, no licensing costs

- **Cache & Queue:** Redis 7+
  - In-memory data store for caching
  - Job queue backing store
  - Session storage
  - Real-time features support

**Why PostgreSQL + Redis:**
- PostgreSQL: Best-in-class for complex queries and analytics
- Redis: Ultra-fast caching reduces database load
- Proven combination used by major platforms

**Job Processing:**
- **Queue:** Bull (Redis-backed job queue)
  - Reliable job scheduling
  - Retry logic built-in
  - Priority queues
  - Job progress tracking

- **Scheduler:** node-cron
  - Cron-like job scheduling
  - Flexible timing configurations

**Web Scraping:**
- **Browser Automation:** Puppeteer 21+
  - Headless Chrome for scraping
  - Full browser environment (JavaScript execution)
  - Screenshot capabilities for debugging
  - Cookie management

**Security Libraries:**
- **Authentication:** jsonwebtoken (JWT generation/validation)
- **Password Hashing:** bcrypt (industry standard, slow by design)
- **Encryption:** Node.js crypto (native, AES-256-GCM)
- **Validation:** Joi or Zod (schema validation)

**HTTP Client:**
- **API Requests:** axios
  - Promise-based
  - Interceptor support
  - Automatic retry capabilities

**Observability:**
- **Logging:** Winston or Pino (structured logging)
- **Monitoring:** Prometheus + Grafana (metrics, alerting)
- **Error Tracking:** Sentry (crash reporting, performance monitoring)

### 7.2 Frontend Technologies

**Web Application:**
- **Framework:** React 18+
  - Component-based architecture
  - Virtual DOM for performance
  - Huge ecosystem
  - Excellent developer experience

- **Language:** TypeScript
  - Type safety in frontend
  - Better IDE support
  - Fewer runtime errors

- **State Management:** Zustand or Redux Toolkit
  - Predictable state management
  - DevTools for debugging
  - Time-travel debugging

- **Routing:** React Router 6+
  - Client-side routing
  - Deep linking support
  - Protected routes

- **UI Components:** Material-UI or shadcn/ui
  - Pre-built, accessible components
  - Consistent design system
  - Customizable themes

- **Charts:** Recharts or Chart.js
  - Interactive data visualizations
  - Responsive charts
  - Multiple chart types

- **Build Tool:** Vite
  - Lightning-fast dev server
  - Optimized production builds
  - Hot module replacement

**Mobile Application:**
- **Framework:** React Native 0.72+
  - Write once, deploy to iOS and Android
  - Share business logic with web app
  - Native performance

- **Navigation:** React Navigation
  - Native-like navigation
  - Gesture support
  - Deep linking

- **UI Components:** React Native Paper
  - Material Design for mobile
  - Consistent with web design

- **Charts:** react-native-chart-kit
  - Mobile-optimized charts

**Why React + React Native:**
- Code sharing between web and mobile (50-70% reuse)
- Single team can build for all platforms
- Large talent pool
- Proven at scale (Facebook, Instagram, Airbnb)

### 7.3 DevOps & Infrastructure

**Containerization:**
- **Docker:** All services containerized
  - Consistent environments (dev, staging, production)
  - Easy deployment
  - Resource isolation

- **Docker Compose:** Local development
  - Start all services with single command
  - Database, Redis, API, workers all configured

**Continuous Integration/Deployment:**
- **CI/CD:** GitHub Actions
  - Automated testing on every commit
  - Automated deployment to staging
  - Manual approval for production

**Hosting Options:**
- **API Servers:**
  - AWS EC2 / Google Cloud Compute Engine / DigitalOcean Droplets
  - Auto-scaling groups for traffic spikes
  - Load balancer for high availability

- **Database:**
  - AWS RDS PostgreSQL / Google Cloud SQL / Managed PostgreSQL
  - Automated backups
  - Read replicas for analytics

- **Redis:**
  - AWS ElastiCache / Redis Cloud
  - High availability configuration

- **File Storage:**
  - AWS S3 / Google Cloud Storage
  - For logs, backups, screenshots

- **CDN:**
  - CloudFlare
  - Global content delivery
  - DDoS protection
  - Web Application Firewall (WAF)

**Monitoring & Alerting:**
- **Application Performance Monitoring (APM):** New Relic or Datadog
  - API response times
  - Error rates
  - Database query performance
  - User experience metrics

- **Log Aggregation:** AWS CloudWatch or Grafana Loki
  - Centralized logs from all servers
  - Search and filter logs
  - Log-based alerts

- **Uptime Monitoring:** UptimeRobot or Pingdom
  - 24/7 uptime checks
  - Alert via SMS/email/Slack
  - Status page for users

**Backup Strategy:**
- **Database:** Automated daily backups, retained 30 days
- **Redis:** Persistence enabled, snapshots every 6 hours
- **Application State:** Stateless design, no backup needed
- **Recovery Time Objective (RTO):** < 1 hour
- **Recovery Point Objective (RPO):** < 24 hours

---

## 8. Scalability & Performance

### 8.1 Scalability Strategy

**Horizontal Scaling:**

**API Servers:**
- Stateless design (no session state on servers)
- Can add/remove servers dynamically
- Load balancer distributes traffic
- Auto-scaling based on CPU/memory usage

**Background Workers:**
- Separate worker processes for job processing
- Can scale workers independently from API
- Queue-based distribution ensures even load
- Workers can be added during high-sync periods

**Database Scaling:**

**Read Scaling:**
- Read replicas for analytics queries
- Write to primary, read from replicas
- Reduces load on primary database

**Write Scaling:**
- Connection pooling to handle high concurrency
- Batch inserts for earnings (faster than individual inserts)
- Partitioning by date (future enhancement)

**Caching Strategy:**

**What to Cache:**
- User authentication state (Redis sessions)
- Dashboard aggregations (expensive queries)
- Platform configurations (rarely change)
- Rate limit counters

**Cache Invalidation:**
- Time-based expiration (e.g., dashboard cache expires after 5 minutes)
- Event-based invalidation (new earnings → clear cache)

**Queue Performance:**
- Redis-backed job queue (extremely fast)
- Priority queues (manual syncs higher priority)
- Concurrent job processing (10+ jobs simultaneously)

### 8.2 Performance Targets

**API Response Times:**
- Authentication: < 200ms (p95)
- Dashboard load: < 500ms (p95)
- Transaction list: < 300ms (p95)
- Manual sync trigger: < 100ms (returns immediately, job runs async)

**Background Job Performance:**
- API-based sync: 30-120 seconds per platform
- Scraping-based sync: 60-180 seconds per platform
- Keep-alive job: < 10 seconds
- Job queue latency: < 5 seconds

**Database Performance:**
- Query response times: < 100ms (p95)
- Analytics queries: < 1 second (p95)
- Concurrent connections: 200+ (with pooling)

**Uptime Target:**
- 99.9% uptime (< 8.77 hours downtime per year)
- Scheduled maintenance windows announced 7 days in advance

### 8.3 Load Capacity

**Current Architecture Capacity:**

**Users:**
- 10,000 active users (simultaneous)
- 100,000 registered users (total)
- 50 new registrations per hour

**Requests:**
- 1,000 requests per second (API)
- 10,000 concurrent WebSocket connections (if implemented)

**Data:**
- 100 million earnings transactions
- 50 GB database size
- 1,000 sync jobs per minute

**Scaling Plan:**

**Phase 1 (Launch):** 1,000 users
- 2 API servers
- 1 PostgreSQL instance
- 1 Redis instance
- 2 worker processes

**Phase 2 (Growth):** 10,000 users
- 5 API servers
- 1 PostgreSQL primary + 2 read replicas
- 2 Redis instances (primary + replica)
- 5 worker processes

**Phase 3 (Scale):** 100,000 users
- 20 API servers
- PostgreSQL cluster (primary + 5 replicas)
- Redis cluster (3-node)
- 20 worker processes
- Database partitioning implemented

### 8.4 Performance Monitoring

**Key Metrics Tracked:**
- API response times (percentiles: p50, p95, p99)
- Error rates (by endpoint)
- Database query times
- Job queue depth and processing time
- Memory and CPU usage
- Cache hit rates
- Active user count

**Alerts Configured:**
- API response time > 1 second for 5 minutes
- Error rate > 5% for 5 minutes
- Database CPU > 80% for 10 minutes
- Job queue depth > 1,000 jobs
- Disk space < 20% free

**Performance Testing:**
- Load testing before major releases
- Simulate peak traffic (10x normal load)
- Identify bottlenecks before production
- Regular chaos engineering exercises

---

## 9. Development Roadmap

### 9.1 Phase 1: MVP (Minimum Viable Product)

**Timeline:** 3-4 months

**Core Features:**
- User registration and authentication
- API integration for 2 platforms (OnlyFans, YouTube)
- Web scraping integration for 2 platforms (Facebook, TikTok)
- Basic dashboard (total earnings, platform breakdown)
- Transaction list with filtering
- Manual and scheduled syncs
- Web application (responsive)

**Goals:**
- Prove concept with real users
- Validate platform integration approach
- Gather user feedback
- Establish product-market fit

**Success Metrics:**
- 100 active users
- 1,000+ connected platforms
- 90%+ sync success rate
- < 5% error rate

### 9.2 Phase 2: Enhanced Features

**Timeline:** 3-4 months after MVP

**Features:**
- 6 additional platform integrations (Patreon, Twitch, Instagram, Spotify, Substack, Snapchat)
- Advanced analytics (trends, forecasting)
- Custom date range reports
- Export to CSV/PDF
- Email notifications (sync errors, milestones)
- Mobile application (iOS and Android)
- User settings (timezone, currency preference)
- Two-factor authentication

**Goals:**
- Expand platform coverage
- Improve analytics capabilities
- Launch mobile apps
- Enhance security

**Success Metrics:**
- 1,000 active users
- 8 platform integrations
- 50% of users connect 3+ platforms
- 4.5+ app store rating

### 9.3 Phase 3: Advanced Features

**Timeline:** 4-6 months after Phase 2

**Features:**
- Tax features (1099 generation, quarterly estimates)
- Content performance analytics (which content earns most)
- Audience insights (demographic data from platforms)
- Team accounts (for agencies managing multiple creators)
- Public API (third-party integrations)
- Webhooks (real-time notifications)
- Advanced forecasting (ML-based predictions)
- Comparative analytics (benchmark against similar creators)

**Goals:**
- Become indispensable tool for creators
- Add revenue streams (API access, premium features)
- Expand to agency/enterprise market

**Success Metrics:**
- 10,000 active users
- 50+ agency/enterprise accounts
- 10% adoption of premium features
- 95%+ retention rate

### 9.4 Phase 4: Platform & Ecosystem

**Timeline:** 6-12 months after Phase 3

**Features:**
- Marketplace (sell data insights, benchmarks)
- Creator network (community features)
- Financial services integration (banking, loans)
- Tax filing service integration
- Advanced AI features (content recommendations, optimal posting times)
- White-label solution for agencies
- International expansion (localization)

**Goals:**
- Build platform ecosystem
- Multiple revenue streams
- Become industry standard

**Success Metrics:**
- 100,000 active users
- 1,000+ enterprise accounts
- Profitable operations
- Industry recognition and awards

---

## 10. Competitive Advantages

### 10.1 Unique Value Propositions

**1. True Multi-Platform Support**
- Most competitors focus on 1-3 platforms
- Fino supports 15+ platforms at launch
- Covers 90%+ of creator earnings sources

**2. Dual Integration Strategy**
- Competitors use only APIs (limited platform support)
- Fino uses both APIs and web scraping
- Can integrate any platform with dashboard

**3. Transaction-Level Granularity**
- Competitors show aggregated totals only
- Fino shows every individual transaction
- Full detail for tax and accounting purposes

**4. Unified Data Model**
- Single format for all platforms
- Easy cross-platform analytics
- Consistent user experience

**5. Automated Session Management**
- Competitors require frequent re-login
- Fino maintains sessions automatically
- Better user experience, higher reliability

### 10.2 Competitive Landscape

**Direct Competitors:**

**Streamlabs** (For streamers only)
- Strengths: Established brand, integrated with OBS
- Weaknesses: Limited to streaming platforms, no web scraping
- Differentiation: Fino covers all creator types, not just streamers

**Social Blade** (Analytics, not earnings)
- Strengths: Large user base, free tier
- Weaknesses: Public data only, no actual earnings
- Differentiation: Fino shows real earnings, private and secure

**Patreon Analytics** (Patreon only)
- Strengths: Native integration, detailed insights
- Weaknesses: Single platform only
- Differentiation: Fino aggregates across all platforms

**Indirect Competitors:**

**Spreadsheets** (Manual tracking)
- Strengths: Free, customizable
- Weaknesses: Time-consuming, error-prone, no automation
- Differentiation: Fino is fully automated, accurate, saves hours per week

**Accounting Software** (QuickBooks, FreshBooks)
- Strengths: Comprehensive financial management
- Weaknesses: Not creator-focused, manual data entry
- Differentiation: Fino is purpose-built for creators, automatic data import

### 10.3 Market Positioning

**Target Positioning:**
"The Financial Hub for Content Creators"

**Brand Promise:**
"Know Your Worth - See all your creator earnings in one place, automatically."

**Key Differentiators:**
1. **Comprehensive** - All platforms in one dashboard
2. **Automated** - Set it and forget it, data syncs automatically
3. **Secure** - Bank-level encryption, your data stays private
4. **Actionable** - Insights that help you earn more

**Pricing Strategy (Planned):**

**Free Tier:**
- Up to 2 connected platforms
- Basic analytics
- 30-day data retention
- Perfect for hobbyists

**Pro Tier ($9.99/month):**
- Unlimited platforms
- Advanced analytics
- Unlimited data retention
- Export capabilities
- Priority support

**Agency Tier ($49.99/month):**
- Multiple creator accounts (up to 10)
- Team collaboration features
- White-label reports
- Dedicated support

**Enterprise (Custom pricing):**
- Unlimited creators
- API access
- Custom integrations
- SLA guarantees

### 10.4 Go-to-Market Strategy

**Phase 1: Beta Launch (Months 1-3)**
- Private beta with 100 hand-selected creators
- Gather feedback, iterate quickly
- Build case studies and testimonials
- Refine product based on real usage

**Phase 2: Public Launch (Months 4-6)**
- Launch on Product Hunt, Hacker News
- Press release to tech and creator media
- Influencer partnerships (creators with large audiences)
- Content marketing (blog, YouTube tutorials)

**Phase 3: Growth (Months 7-12)**
- Paid advertising (Google, Facebook, YouTube)
- Creator conference sponsorships (VidCon, Playlist Live)
- Referral program (invite friends, get premium)
- Partnership with creator tools (OBS, Canva, etc.)

**Phase 4: Scale (Year 2+)**
- Enterprise sales team
- International expansion
- Strategic partnerships with platforms
- Potential acquisition discussions

---

## Conclusion

Fino Earnings Aggregator represents a significant opportunity in the rapidly growing creator economy. With 50+ million content creators worldwide and the market expected to grow to $100+ billion by 2027, the need for financial management tools is critical.

### Key Strengths:

1. **Technically Sound**: Architecture designed for scale, reliability, and security
2. **Market Need**: Solves real pain point for millions of creators
3. **Defensible**: Dual integration strategy is difficult to replicate
4. **Scalable**: Can grow from 1,000 to 1,000,000 users with same architecture
5. **Monetizable**: Clear path to revenue with freemium and enterprise tiers

### Investment Opportunity:

**Funding Round:** Seed
**Amount Sought:** $500K - $1M
**Use of Funds:**
- 50% Engineering (development team of 3-4)
- 20% Infrastructure & Operations
- 20% Marketing & Growth
- 10% Legal, Compliance, Admin

**Timeline to Revenue:** 6-9 months
**Path to Profitability:** 18-24 months
**5-Year Revenue Projection:** $10M+ ARR

### Next Steps:

1. Complete technical review with engineering team
2. Finalize go-to-market strategy
3. Begin MVP development (Month 1)
4. Beta launch with 100 creators (Month 3)
5. Public launch (Month 6)

**We are building the financial operating system for the creator economy.**

---

## Appendix: Visual Diagrams

The following pages contain detailed visual diagrams of:
- System architecture
- User interaction flows
- Database entity relationships
- Platform integration workflows
- Scheduled job processes

(Diagrams to be inserted on following pages)

---

**Document Prepared By:** Fino Technical Team
**Date:** December 18, 2025
**Version:** 1.0
**Contact:** [Contact information to be added]

---

*This document contains proprietary and confidential information. Distribution is restricted to authorized investors and partners only.*
