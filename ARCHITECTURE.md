# Fino Earnings Aggregator - Architectural Specification

## Executive Summary

Fino is a multi-platform financial earnings aggregation application designed for content creators. The platform consolidates earnings data from multiple content platforms (OnlyFans, YouTube, TikTok, Facebook, etc.) into a unified dashboard with analytics, filtering, and visualization tools.

### Key Features
- **Unified Earnings Dashboard**: Single view of all earnings across platforms
- **Dual Integration Strategy**: API-based integration where available, web scraping for platforms without public APIs
- **Automated Data Synchronization**: Scheduled jobs for periodic earnings updates
- **Advanced Analytics**: Charts, filtering, date ranges, and transaction-level insights
- **Session Management**: Automated maintenance of authenticated sessions for web scraping

---

## Table of Contents

1. [System Architecture](#system-architecture)
2. [Data Model](#data-model)
3. [User Flows](#user-flows)
4. [Platform Integration Architecture](#platform-integration-architecture)
5. [Scheduled Jobs & Data Synchronization](#scheduled-jobs--data-synchronization)
6. [Security & Authentication](#security--authentication)
7. [Technology Stack](#technology-stack)
8. [Deployment Architecture](#deployment-architecture)

---

## 1. System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Client Layer                              │
│  ┌──────────────────┐              ┌──────────────────┐         │
│  │   Web Application │              │  Mobile App      │         │
│  │   (React)         │              │  (React Native)  │         │
│  └──────────────────┘              └──────────────────┘         │
└───────────────────────────┬─────────────────────────────────────┘
                            │ HTTPS/REST API
┌───────────────────────────▼─────────────────────────────────────┐
│                      API Gateway Layer                           │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  Express.js API Server                                 │     │
│  │  - Authentication & Authorization                      │     │
│  │  - Request Validation & Rate Limiting                  │     │
│  │  - API Routing                                         │     │
│  └────────────────────────────────────────────────────────┘     │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                     Application Layer                            │
│  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────┐ │
│  │ User Management  │  │ Platform         │  │ Analytics     │ │
│  │ Service          │  │ Integration      │  │ Service       │ │
│  │                  │  │ Service          │  │               │ │
│  └──────────────────┘  └──────────────────┘  └───────────────┘ │
│  ┌──────────────────┐  ┌──────────────────┐  ┌───────────────┐ │
│  │ Earnings         │  │ Session          │  │ Notification  │ │
│  │ Aggregation      │  │ Management       │  │ Service       │ │
│  │ Service          │  │ Service          │  │               │ │
│  └──────────────────┘  └──────────────────┘  └───────────────┘ │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                  Integration Layer                               │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │           Platform Integration Manager                   │   │
│  │  ┌────────────────┐          ┌────────────────┐         │   │
│  │  │ API Integrations│          │ Web Scrapers   │         │   │
│  │  ├────────────────┤          ├────────────────┤         │   │
│  │  │ - OnlyFans     │          │ - Facebook     │         │   │
│  │  │ - YouTube      │          │ - TikTok       │         │   │
│  │  │ - Patreon      │          │ - Instagram    │         │   │
│  │  │ - Twitch       │          │ - Custom       │         │   │
│  │  └────────────────┘          └────────────────┘         │   │
│  └──────────────────────────────────────────────────────────┘   │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                  Background Jobs Layer                           │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐    │
│  │ Earnings       │  │ Session        │  │ Data           │    │
│  │ Sync           │  │ Keep-Alive     │  │ Validation     │    │
│  │ Scheduler      │  │ Scheduler      │  │ Jobs           │    │
│  └────────────────┘  └────────────────┘  └────────────────┘    │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                      Data Layer                                  │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐    │
│  │  PostgreSQL    │  │  Redis         │  │  File Storage  │    │
│  │  - Users       │  │  - Sessions    │  │  - Logs        │    │
│  │  - Earnings    │  │  - Job Queue   │  │  - Screenshots │    │
│  │  - Platforms   │  │  - Cache       │  │                │    │
│  └────────────────┘  └────────────────┘  └────────────────┘    │
└─────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

**Client Layer**
- User interface rendering
- User interaction handling
- Data visualization (charts, graphs)
- Client-side validation
- State management

**API Gateway Layer**
- JWT-based authentication
- Request/response validation
- Rate limiting per user
- CORS handling
- Error normalization

**Application Layer**
- Business logic execution
- Data transformation
- Service orchestration
- Transaction management
- Event publishing

**Integration Layer**
- Platform-specific API clients
- Web scraping engines
- Data mapping/normalization
- Error handling & retry logic
- Rate limiting per platform

**Background Jobs Layer**
- Scheduled data synchronization
- Session maintenance
- Data cleanup
- Reporting & notifications

**Data Layer**
- Persistent storage
- Caching
- Session storage
- File storage for logs/screenshots

---

## 2. Data Model

### 2.1 Core Database Schema

#### `users`
Primary user accounts.

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(100) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    timezone VARCHAR(50) DEFAULT 'UTC',
    currency_preference VARCHAR(10) DEFAULT 'USD',
    is_active BOOLEAN DEFAULT true,
    email_verified BOOLEAN DEFAULT false,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login_at TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
```

#### `platforms`
Master list of supported platforms.

```sql
CREATE TABLE platforms (
    id SERIAL PRIMARY KEY,
    platform_code VARCHAR(50) UNIQUE NOT NULL, -- 'onlyfans', 'youtube', 'tiktok', etc.
    platform_name VARCHAR(100) NOT NULL,
    integration_type VARCHAR(20) NOT NULL, -- 'api' or 'scraping'
    is_active BOOLEAN DEFAULT true,
    requires_oauth BOOLEAN DEFAULT false,
    base_url VARCHAR(255),
    documentation_url VARCHAR(255),
    icon_url VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_platforms_code ON platforms(platform_code);
```

#### `user_platform_connections`
Links users to their connected platforms.

```sql
CREATE TABLE user_platform_connections (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    platform_id INTEGER NOT NULL REFERENCES platforms(id) ON DELETE CASCADE,

    -- For API-based integrations
    platform_user_id VARCHAR(255), -- User's ID on the external platform
    api_key TEXT, -- Encrypted API key/token
    api_secret TEXT, -- Encrypted API secret
    oauth_token TEXT, -- Encrypted OAuth token
    oauth_refresh_token TEXT, -- Encrypted refresh token
    oauth_expires_at TIMESTAMP,

    -- For web scraping integrations
    session_cookies TEXT, -- Encrypted serialized cookies
    login_url VARCHAR(500),
    dashboard_url VARCHAR(500),
    scraping_config JSONB, -- Stores CSS selectors and scraping rules

    -- Common fields
    is_active BOOLEAN DEFAULT true,
    last_sync_at TIMESTAMP,
    last_sync_status VARCHAR(20), -- 'success', 'failed', 'partial', 'pending'
    last_sync_error TEXT,
    sync_frequency_minutes INTEGER DEFAULT 60, -- How often to sync

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    UNIQUE(user_id, platform_id)
);

CREATE INDEX idx_upc_user_id ON user_platform_connections(user_id);
CREATE INDEX idx_upc_platform_id ON user_platform_connections(platform_id);
CREATE INDEX idx_upc_active ON user_platform_connections(is_active) WHERE is_active = true;
CREATE INDEX idx_upc_last_sync ON user_platform_connections(last_sync_at);
```

#### `earnings` (Unified Transaction Table)
**This is the core table that stores ALL transaction types from ALL platforms.**

```sql
CREATE TABLE earnings (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    platform_connection_id INTEGER NOT NULL REFERENCES user_platform_connections(id) ON DELETE CASCADE,
    platform_id INTEGER NOT NULL REFERENCES platforms(id) ON DELETE CASCADE,

    -- Transaction identification
    external_transaction_id VARCHAR(255), -- Platform's transaction ID (if available)
    transaction_type VARCHAR(100) NOT NULL, -- 'subscription', 'tip', 'ad_revenue', 'chat', 'post_unlock', etc.
    transaction_category VARCHAR(50), -- 'revenue', 'payout', 'refund', 'chargeback', 'fee'

    -- Financial data
    amount DECIMAL(12, 2) NOT NULL,
    currency VARCHAR(10) NOT NULL DEFAULT 'USD',
    amount_usd DECIMAL(12, 2), -- Normalized to USD for analytics

    -- Platform-specific fees
    platform_fee DECIMAL(12, 2) DEFAULT 0,
    platform_fee_currency VARCHAR(10),
    net_amount DECIMAL(12, 2), -- Amount after platform fees

    -- Temporal data
    transaction_date TIMESTAMP NOT NULL, -- When the transaction occurred on the platform
    posted_date TIMESTAMP, -- When the transaction was posted/settled
    payout_date TIMESTAMP, -- When the money was/will be paid out

    -- Descriptive data
    description TEXT,
    payer_info JSONB, -- { "username": "...", "display_name": "...", "is_subscriber": true }
    content_info JSONB, -- { "content_type": "video", "content_id": "...", "title": "..." }

    -- Metadata
    raw_data JSONB, -- Original raw data from platform (for debugging/auditing)
    metadata JSONB, -- Additional platform-specific fields

    -- Data tracking
    data_source VARCHAR(20) NOT NULL, -- 'api' or 'scraping'
    scraped_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_verified BOOLEAN DEFAULT false, -- Manual verification flag
    is_deleted BOOLEAN DEFAULT false, -- Soft delete

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    UNIQUE(user_id, platform_id, external_transaction_id, transaction_date)
);

CREATE INDEX idx_earnings_user_id ON earnings(user_id);
CREATE INDEX idx_earnings_platform_connection_id ON earnings(platform_connection_id);
CREATE INDEX idx_earnings_platform_id ON earnings(platform_id);
CREATE INDEX idx_earnings_transaction_date ON earnings(transaction_date);
CREATE INDEX idx_earnings_transaction_type ON earnings(transaction_type);
CREATE INDEX idx_earnings_category ON earnings(transaction_category);
CREATE INDEX idx_earnings_amount ON earnings(amount);
CREATE INDEX idx_earnings_currency ON earnings(currency);
CREATE INDEX idx_earnings_user_date ON earnings(user_id, transaction_date);
CREATE INDEX idx_earnings_user_platform ON earnings(user_id, platform_id);
CREATE INDEX idx_earnings_data_source ON earnings(data_source);
CREATE INDEX idx_earnings_not_deleted ON earnings(user_id) WHERE is_deleted = false;
```

#### `platform_integration_configs`
Stores platform-specific integration configurations.

```sql
CREATE TABLE platform_integration_configs (
    id SERIAL PRIMARY KEY,
    platform_id INTEGER UNIQUE NOT NULL REFERENCES platforms(id) ON DELETE CASCADE,

    -- API Integration Config
    api_base_url VARCHAR(255),
    api_endpoints JSONB, -- { "transactions": "/api/v1/transactions", "balance": "/api/v1/balance" }
    api_auth_method VARCHAR(50), -- 'api_key', 'oauth2', 'bearer_token'
    api_rate_limit INTEGER, -- Requests per minute
    api_rate_limit_window INTEGER, -- Window in seconds

    -- Web Scraping Config
    scraping_selectors JSONB, -- Default CSS selectors for this platform
    scraping_wait_time INTEGER DEFAULT 3000, -- Milliseconds to wait after page load
    scraping_pagination_config JSONB, -- Pagination rules

    -- Data Mapping Config
    field_mappings JSONB, -- Maps platform fields to our earnings table
    transaction_type_mappings JSONB, -- Maps platform transaction types to our types

    -- Session Management
    session_duration_hours INTEGER DEFAULT 24,
    keepalive_interval_minutes INTEGER DEFAULT 15,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### `sync_jobs`
Tracks all synchronization jobs (both scheduled and manual).

```sql
CREATE TABLE sync_jobs (
    id SERIAL PRIMARY KEY,
    user_id INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    platform_connection_id INTEGER NOT NULL REFERENCES user_platform_connections(id) ON DELETE CASCADE,

    job_type VARCHAR(50) NOT NULL, -- 'scheduled', 'manual', 'initial'
    status VARCHAR(20) NOT NULL, -- 'pending', 'running', 'completed', 'failed', 'cancelled'

    -- Job execution details
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    execution_time_ms INTEGER,

    -- Results
    records_fetched INTEGER DEFAULT 0,
    records_inserted INTEGER DEFAULT 0,
    records_updated INTEGER DEFAULT 0,
    records_skipped INTEGER DEFAULT 0,

    -- Error handling
    error_message TEXT,
    error_stack TEXT,
    retry_count INTEGER DEFAULT 0,
    max_retries INTEGER DEFAULT 3,

    -- Job configuration
    job_config JSONB, -- Date ranges, pagination settings, etc.

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_sync_jobs_user_id ON sync_jobs(user_id);
CREATE INDEX idx_sync_jobs_platform_connection_id ON sync_jobs(platform_connection_id);
CREATE INDEX idx_sync_jobs_status ON sync_jobs(status);
CREATE INDEX idx_sync_jobs_created_at ON sync_jobs(created_at);
```

#### `audit_logs`
Comprehensive audit trail for compliance and debugging.

```sql
CREATE TABLE audit_logs (
    id SERIAL PRIMARY KEY,
    user_id INTEGER REFERENCES users(id) ON DELETE SET NULL,

    action VARCHAR(100) NOT NULL, -- 'user.login', 'platform.connected', 'earnings.synced'
    entity_type VARCHAR(50), -- 'user', 'platform_connection', 'earnings'
    entity_id INTEGER,

    old_values JSONB,
    new_values JSONB,

    ip_address VARCHAR(45),
    user_agent TEXT,

    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_audit_logs_user_id ON audit_logs(user_id);
CREATE INDEX idx_audit_logs_action ON audit_logs(action);
CREATE INDEX idx_audit_logs_created_at ON audit_logs(created_at);
```

### 2.2 Data Model Diagram

```
┌─────────────┐
│    users    │
└──────┬──────┘
       │
       │ 1:N
       │
       ▼
┌──────────────────────────────┐
│ user_platform_connections    │◄────┐
└──────┬───────────────────────┘     │
       │                              │ N:1
       │ 1:N                          │
       │                              │
       ▼                   ┌──────────┴─────────┐
┌──────────────┐           │    platforms       │
│   earnings   │           └──────────┬─────────┘
└──────────────┘                      │
                                      │ 1:1
                                      │
                                      ▼
                           ┌─────────────────────────────┐
                           │ platform_integration_configs│
                           └─────────────────────────────┘

       ┌──────────────────────────────┐
       │ user_platform_connections    │
       └──────┬───────────────────────┘
              │
              │ 1:N
              │
              ▼
       ┌──────────────┐
       │  sync_jobs   │
       └──────────────┘
```

### 2.3 Transaction Type Taxonomy

To ensure consistency across platforms, we define a standard taxonomy of transaction types:

**Revenue Types:**
- `subscription` - Recurring subscription payments
- `subscription_renewal` - Auto-renewal of subscription
- `tip` - Direct tips/donations
- `paid_message` - Paid private messages
- `paid_post` - Pay-per-view posts
- `paid_content` - Pay-per-view content (videos, photos)
- `ad_revenue` - Advertising revenue
- `merchandise` - Merchandise sales
- `gift` - Virtual gifts
- `super_chat` - Live stream donations/super chats
- `channel_membership` - Platform-specific memberships
- `sponsorship` - Brand sponsorships
- `affiliate` - Affiliate commissions
- `other_revenue` - Other revenue types

**Expense/Deduction Types:**
- `platform_fee` - Platform service fees
- `chargeback` - Payment chargebacks
- `refund` - Refunds issued
- `tax_withholding` - Tax withholdings
- `payout_fee` - Fee for withdrawing funds

**Payout Types:**
- `payout_pending` - Pending payout
- `payout_completed` - Completed payout to creator
- `payout_failed` - Failed payout attempt

---

## 3. User Flows

### 3.1 User Registration Flow

```
┌─────────┐
│  START  │
└────┬────┘
     │
     ▼
┌─────────────────────────┐
│ User visits website     │
└────┬────────────────────┘
     │
     ▼
┌─────────────────────────┐
│ Click "Sign Up"         │
└────┬────────────────────┘
     │
     ▼
┌─────────────────────────────────┐
│ Fill Registration Form:         │
│ - Email                         │
│ - Username                      │
│ - Password                      │
│ - First/Last Name (optional)    │
└────┬────────────────────────────┘
     │
     ▼
┌─────────────────────────┐
│ Submit Form             │
└────┬────────────────────┘
     │
     ▼
┌──────────────────────────────┐      ┌─────────────────────┐
│ Backend Validation:          │─────►│ Validation Failed   │
│ - Email unique & valid       │ NO   │ - Show errors       │
│ - Username unique            │      │ - Return to form    │
│ - Password strength          │      └─────────────────────┘
└────┬─────────────────────────┘
     │ YES
     ▼
┌──────────────────────────────┐
│ Create User Account:         │
│ - Hash password              │
│ - Generate user ID           │
│ - Send verification email    │
└────┬─────────────────────────┘
     │
     ▼
┌──────────────────────────────┐
│ Generate JWT Token           │
└────┬─────────────────────────┘
     │
     ▼
┌──────────────────────────────┐
│ Return Token to Client       │
└────┬─────────────────────────┘
     │
     ▼
┌──────────────────────────────┐
│ Redirect to Dashboard        │
│ (No platforms connected yet) │
└────┬─────────────────────────┘
     │
     ▼
┌─────────┐
│   END   │
└─────────┘
```

**API Endpoint:**
```
POST /api/auth/register

Request:
{
  "email": "creator@example.com",
  "username": "creator123",
  "password": "SecurePass123!",
  "first_name": "Jane",
  "last_name": "Doe"
}

Response (Success):
{
  "success": true,
  "data": {
    "user": {
      "id": 1,
      "email": "creator@example.com",
      "username": "creator123",
      "first_name": "Jane",
      "last_name": "Doe"
    },
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}

Response (Error):
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email already exists"
  }
}
```

### 3.2 API-Based Platform Connection Flow

**Example: Connecting OnlyFans via API**

```
┌─────────┐
│  START  │
└────┬────┘
     │
     ▼
┌─────────────────────────────┐
│ User clicks                 │
│ "Connect Platform"          │
└────┬────────────────────────┘
     │
     ▼
┌─────────────────────────────┐
│ Select Platform from List   │
│ (e.g., OnlyFans)            │
└────┬────────────────────────┘
     │
     ▼
┌─────────────────────────────┐      ┌──────────────────────┐
│ System checks               │ YES  │ Show OAuth Flow      │
│ requires_oauth flag         │─────►│ (Future enhancement) │
└────┬────────────────────────┘      └──────────────────────┘
     │ NO
     ▼
┌─────────────────────────────────┐
│ Show API Key Input Form:        │
│ - Platform User ID              │
│ - API Key (if required)         │
│ - API Secret (if required)      │
│                                 │
│ Instructions displayed:         │
│ "Enter your OnlyFans user ID    │
│  found in your account settings"│
└────┬────────────────────────────┘
     │
     ▼
┌─────────────────────────────┐
│ User enters credentials     │
│ Example: User ID = "12345"  │
└────┬────────────────────────┘
     │
     ▼
┌─────────────────────────────┐
│ Submit Form                 │
└────┬────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Backend: Validate & Test         │
│ 1. Fetch integration config      │
│ 2. Make test API call            │
│ 3. Verify credentials work       │
└────┬─────────────────────────────┘
     │
     ▼
┌─────────────────────┐              ┌──────────────────────┐
│ Credentials Valid?  │─────NO──────►│ Show error message   │
│                     │              │ Return to form       │
└────┬────────────────┘              └──────────────────────┘
     │ YES
     ▼
┌──────────────────────────────────┐
│ Create platform_connection:      │
│ - Encrypt & store credentials    │
│ - Set is_active = true           │
│ - Set sync_frequency = 60 min    │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Trigger IMMEDIATE sync:          │
│ - Create sync_job (type=initial) │
│ - Fetch all historical earnings  │
│ - Map & insert to earnings table │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Show sync progress to user       │
│ "Fetching your OnlyFans          │
│  earnings... (45/100 records)"   │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Sync completes                   │
│ Show success message:            │
│ "Successfully imported 247       │
│  transactions from OnlyFans"     │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Schedule RECURRING sync:         │
│ - Every 60 minutes (default)     │
│ - User can adjust frequency      │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Redirect to Dashboard            │
│ (Now showing OnlyFans earnings)  │
└────┬─────────────────────────────┘
     │
     ▼
┌─────────┐
│   END   │
└─────────┘
```

**API Endpoints:**

```
POST /api/platforms/connect

Request:
{
  "platform_code": "onlyfans",
  "platform_user_id": "12345",
  "api_key": "optional_api_key_if_required",
  "sync_frequency_minutes": 60
}

Response (Success):
{
  "success": true,
  "data": {
    "connection_id": 42,
    "platform": "onlyfans",
    "status": "connected",
    "initial_sync_job_id": 123
  }
}

GET /api/sync-jobs/:job_id

Response:
{
  "success": true,
  "data": {
    "job_id": 123,
    "status": "completed",
    "records_inserted": 247,
    "execution_time_ms": 3421
  }
}
```

### 3.3 Web Scraping Platform Connection Flow

**Example: Connecting Facebook via Web Scraping**

```
┌─────────┐
│  START  │
└────┬────┘
     │
     ▼
┌─────────────────────────────┐
│ User clicks                 │
│ "Connect Platform"          │
└────┬────────────────────────┘
     │
     ▼
┌─────────────────────────────┐
│ Select Platform from List   │
│ (e.g., Facebook)            │
└────┬────────────────────────┘
     │
     ▼
┌─────────────────────────────┐      ┌──────────────────────┐
│ System checks               │ YES  │ Show API Flow        │
│ integration_type            │─────►│ (See 3.2)            │
└────┬────────────────────────┘      └──────────────────────┘
     │ integration_type = 'scraping'
     ▼
┌─────────────────────────────────┐
│ Show Login Instructions:        │
│                                 │
│ "We'll open a browser window.   │
│  Please log into your Facebook  │
│  Creator Studio account."       │
│                                 │
│ [Advanced Options]              │
│ - Custom dashboard URL          │
│ - Custom CSS selectors          │
└────┬────────────────────────────┘
     │
     ▼
┌─────────────────────────────┐
│ User clicks                 │
│ "Start Login Process"       │
└────┬────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Backend:                         │
│ 1. Create platform_connection    │
│    (status = 'pending_login')    │
│ 2. Launch Puppeteer browser      │
│    (visible mode, not headless)  │
│ 3. Navigate to platform login    │
│ 4. Return browser session ID     │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Browser window opens             │
│ User sees Facebook login page    │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ User manually logs in:           │
│ 1. Enters email/password         │
│ 2. Completes 2FA (if required)   │
│ 3. Accepts permissions           │
│ 4. Navigates to Creator Studio   │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ User clicks "I'm Logged In"      │
│ in our app interface             │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Backend:                         │
│ 1. Extract cookies from browser  │
│ 2. Detect dashboard URL          │
│ 3. Encrypt & save cookies        │
│ 4. Close browser window          │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Validate session:                │
│ 1. Open headless browser         │
│ 2. Load saved cookies            │
│ 3. Navigate to dashboard         │
│ 4. Check for earnings data       │
└────┬─────────────────────────────┘
     │
     ▼
┌─────────────────────┐              ┌──────────────────────┐
│ Session Valid?      │─────NO──────►│ Show error           │
│                     │              │ Ask user to re-login │
└────┬────────────────┘              └──────────────────────┘
     │ YES
     ▼
┌──────────────────────────────────┐
│ Update platform_connection:      │
│ - status = 'active'              │
│ - Save dashboard_url             │
│ - Save scraping_config           │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Trigger IMMEDIATE scrape:        │
│ 1. Load platform config          │
│ 2. Navigate to dashboard         │
│ 3. Execute scraping script       │
│ 4. Map data to earnings table    │
│ 5. Insert transactions           │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Show scraping progress:          │
│ "Extracting earnings from        │
│  Facebook... Found 143 records"  │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Scrape completes                 │
│ Show success message:            │
│ "Successfully imported 143       │
│  transactions from Facebook"     │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Schedule RECURRING scrape:       │
│ - Every 60 minutes (default)     │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Schedule SESSION KEEP-ALIVE:     │
│ - Every 15 minutes               │
│ - Refreshes cookies              │
│ - Detects session expiration     │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Redirect to Dashboard            │
│ (Now showing Facebook earnings)  │
└────┬─────────────────────────────┘
     │
     ▼
┌─────────┐
│   END   │
└─────────┘
```

**Session Expiration Handling:**

```
┌──────────────────────────────────┐
│ Keep-Alive Job Runs              │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Open headless browser            │
│ Load saved cookies               │
│ Navigate to dashboard            │
└────┬─────────────────────────────┘
     │
     ▼
┌─────────────────────┐
│ Redirected to       │─────NO──────►┌──────────────────────┐
│ login page?         │              │ Session still valid  │
│ (detect login form) │              │ Extract fresh cookies│
└────┬────────────────┘              │ Save to database     │
     │ YES                           └──────────────────────┘
     ▼
┌──────────────────────────────────┐
│ Session expired!                 │
│ 1. Mark connection inactive      │
│ 2. Stop scraping jobs            │
│ 3. Stop keep-alive jobs          │
└────┬─────────────────────────────┘
     │
     ▼
┌──────────────────────────────────┐
│ Notify user:                     │
│ - Email notification             │
│ - In-app notification            │
│ "Your Facebook session expired.  │
│  Please reconnect."              │
└────┬─────────────────────────────┘
     │
     ▼
┌─────────┐
│   END   │
└─────────┘
```

**API Endpoints:**

```
POST /api/platforms/scraping/start-login

Request:
{
  "platform_code": "facebook",
  "dashboard_url": "https://business.facebook.com/creatorstudio" (optional)
}

Response:
{
  "success": true,
  "data": {
    "connection_id": 43,
    "browser_session_id": "sess_abc123",
    "status": "awaiting_login"
  }
}

POST /api/platforms/scraping/complete-login

Request:
{
  "connection_id": 43,
  "browser_session_id": "sess_abc123"
}

Response:
{
  "success": true,
  "data": {
    "connection_id": 43,
    "status": "connected",
    "initial_scrape_job_id": 124
  }
}
```

---

## 4. Platform Integration Architecture

### 4.1 Integration Interface Design

All platform integrations implement a common interface to ensure consistency:

```typescript
/**
 * Base interface that all platform integrations must implement
 */
interface IPlatformIntegration {
  /**
   * Platform identifier (e.g., 'onlyfans', 'youtube')
   */
  readonly platformCode: string;

  /**
   * Integration type: 'api' or 'scraping'
   */
  readonly integrationType: 'api' | 'scraping';

  /**
   * Validate connection credentials
   * @returns true if valid, throws error if invalid
   */
  validateConnection(connection: UserPlatformConnection): Promise<boolean>;

  /**
   * Fetch earnings data and return in standardized format
   * @param connection - User's platform connection
   * @param options - Fetch options (date range, pagination, etc.)
   * @returns Array of standardized transactions
   */
  fetchEarnings(
    connection: UserPlatformConnection,
    options: FetchOptions
  ): Promise<StandardizedTransaction[]>;

  /**
   * Get the recommended sync frequency in minutes
   */
  getRecommendedSyncFrequency(): number;

  /**
   * Check if the connection/session is still valid
   */
  checkConnectionHealth(connection: UserPlatformConnection): Promise<boolean>;
}

interface FetchOptions {
  startDate?: Date;
  endDate?: Date;
  limit?: number;
  offset?: number;
  cursor?: string; // For cursor-based pagination
}

interface StandardizedTransaction {
  externalTransactionId: string | null;
  transactionType: string;
  transactionCategory: 'revenue' | 'payout' | 'refund' | 'chargeback' | 'fee';
  amount: number;
  currency: string;
  platformFee?: number;
  platformFeeCurrency?: string;
  netAmount?: number;
  transactionDate: Date;
  postedDate?: Date;
  payoutDate?: Date;
  description: string;
  payerInfo?: {
    username?: string;
    displayName?: string;
    isSubscriber?: boolean;
    [key: string]: any;
  };
  contentInfo?: {
    contentType?: string;
    contentId?: string;
    title?: string;
    [key: string]: any;
  };
  rawData: any; // Original platform response
  metadata?: {
    [key: string]: any;
  };
}
```

### 4.2 API Integration Architecture

```typescript
/**
 * Base class for API-based integrations
 */
abstract class APIIntegration implements IPlatformIntegration {
  abstract readonly platformCode: string;
  readonly integrationType = 'api' as const;

  protected config: PlatformIntegrationConfig;
  protected httpClient: AxiosInstance;

  constructor(config: PlatformIntegrationConfig) {
    this.config = config;
    this.httpClient = this.createHttpClient();
  }

  /**
   * Create configured HTTP client with rate limiting, retries, etc.
   */
  protected createHttpClient(): AxiosInstance {
    return axios.create({
      baseURL: this.config.apiBaseUrl,
      timeout: 30000,
      // Add interceptors for rate limiting, auth, error handling
    });
  }

  /**
   * Make authenticated API request
   */
  protected async makeAuthenticatedRequest(
    connection: UserPlatformConnection,
    endpoint: string,
    options?: any
  ): Promise<any> {
    // Decrypt credentials
    // Add auth headers
    // Make request
    // Handle rate limiting
    // Handle errors
  }

  /**
   * Map platform-specific data to standardized format
   */
  protected abstract mapToStandardTransaction(
    rawTransaction: any
  ): StandardizedTransaction;

  // Implement interface methods
  abstract validateConnection(connection: UserPlatformConnection): Promise<boolean>;
  abstract fetchEarnings(connection: UserPlatformConnection, options: FetchOptions): Promise<StandardizedTransaction[]>;
  abstract getRecommendedSyncFrequency(): number;
  abstract checkConnectionHealth(connection: UserPlatformConnection): Promise<boolean>;
}
```

**Example: OnlyFans API Integration**

```typescript
class OnlyFansIntegration extends APIIntegration {
  readonly platformCode = 'onlyfans';

  async validateConnection(connection: UserPlatformConnection): Promise<boolean> {
    try {
      // Test API call to verify credentials
      const endpoint = this.config.apiEndpoints.balance;
      await this.makeAuthenticatedRequest(connection, endpoint);
      return true;
    } catch (error) {
      throw new Error(`Invalid OnlyFans credentials: ${error.message}`);
    }
  }

  async fetchEarnings(
    connection: UserPlatformConnection,
    options: FetchOptions
  ): Promise<StandardizedTransaction[]> {
    const transactions: StandardizedTransaction[] = [];

    // Fetch from transactions endpoint
    const endpoint = this.config.apiEndpoints.transactions;
    let cursor = options.cursor;
    let hasMore = true;

    while (hasMore && transactions.length < (options.limit || Infinity)) {
      const response = await this.makeAuthenticatedRequest(connection, endpoint, {
        params: {
          start_date: options.startDate?.toISOString(),
          end_date: options.endDate?.toISOString(),
          limit: 100,
          cursor: cursor
        }
      });

      // Map each transaction
      const mappedTransactions = response.data.transactions.map(
        (tx: any) => this.mapToStandardTransaction(tx)
      );

      transactions.push(...mappedTransactions);

      cursor = response.data.nextCursor;
      hasMore = !!cursor;
    }

    return transactions;
  }

  protected mapToStandardTransaction(rawTransaction: any): StandardizedTransaction {
    // Map OnlyFans transaction structure to our standard format
    return {
      externalTransactionId: rawTransaction.id,
      transactionType: this.mapTransactionType(rawTransaction.type),
      transactionCategory: this.mapTransactionCategory(rawTransaction.type),
      amount: rawTransaction.amount / 100, // Convert cents to dollars
      currency: rawTransaction.currency || 'USD',
      platformFee: rawTransaction.platform_fee / 100,
      platformFeeCurrency: rawTransaction.currency || 'USD',
      netAmount: (rawTransaction.amount - rawTransaction.platform_fee) / 100,
      transactionDate: new Date(rawTransaction.created_at),
      postedDate: new Date(rawTransaction.settled_at),
      description: rawTransaction.description,
      payerInfo: {
        username: rawTransaction.from_user?.username,
        displayName: rawTransaction.from_user?.name,
        isSubscriber: rawTransaction.from_user?.is_subscribed
      },
      contentInfo: rawTransaction.content ? {
        contentType: rawTransaction.content.type,
        contentId: rawTransaction.content.id,
        title: rawTransaction.content.title
      } : undefined,
      rawData: rawTransaction,
      metadata: {
        platform_transaction_type: rawTransaction.type
      }
    };
  }

  private mapTransactionType(ofType: string): string {
    const mapping: Record<string, string> = {
      'tip': 'tip',
      'subscription': 'subscription',
      'message': 'paid_message',
      'post': 'paid_post',
      'stream_tip': 'super_chat'
    };
    return mapping[ofType] || 'other_revenue';
  }

  private mapTransactionCategory(ofType: string): string {
    // All OnlyFans transaction types are revenue
    return 'revenue';
  }

  getRecommendedSyncFrequency(): number {
    return 60; // Every hour
  }

  async checkConnectionHealth(connection: UserPlatformConnection): Promise<boolean> {
    return this.validateConnection(connection);
  }
}
```

**Platform-Specific API Endpoints Documentation:**

Each API integration must document:

1. **Base URL**
2. **Authentication Method** (API key, OAuth, etc.)
3. **Endpoints Used:**

**OnlyFans:**
```
Base URL: https://api.onlyfans.com/v1 (hypothetical)
Auth: API Key in header

Endpoints:
- GET /{account_id}/transactions
  Query params: start_date, end_date, limit, cursor
  Rate limit: 100 requests/minute

- GET /{account_id}/balance
  Query params: none
  Rate limit: 10 requests/minute
```

**YouTube (via YouTube Analytics API):**
```
Base URL: https://youtubeanalytics.googleapis.com/v2
Auth: OAuth 2.0

Endpoints:
- GET /reports
  Query params: ids=channel==CHANNEL_ID, startDate, endDate, metrics=estimatedRevenue
  Rate limit: 10,000 queries/day
```

**Patreon:**
```
Base URL: https://www.patreon.com/api/oauth2/v2
Auth: OAuth 2.0

Endpoints:
- GET /campaigns/{campaign_id}/pledges
  Includes: patron.full_name, amount_cents, created_at
  Rate limit: 60 requests/minute
```

### 4.3 Web Scraping Integration Architecture

```typescript
/**
 * Base class for web scraping-based integrations
 */
abstract class ScrapingIntegration implements IPlatformIntegration {
  abstract readonly platformCode: string;
  readonly integrationType = 'scraping' as const;

  protected config: PlatformIntegrationConfig;
  protected browserManager: BrowserSessionManager;

  constructor(config: PlatformIntegrationConfig, browserManager: BrowserSessionManager) {
    this.config = config;
    this.browserManager = browserManager;
  }

  /**
   * Perform the actual scraping
   */
  protected async scrape(
    connection: UserPlatformConnection,
    page: Page
  ): Promise<any[]> {
    // Navigate to dashboard
    await page.goto(connection.dashboardUrl);

    // Wait for content to load
    await page.waitForNetworkIdle({ timeout: 10000 });
    await new Promise(resolve => setTimeout(resolve, this.config.scrapingWaitTime));

    // Get selectors (user custom or platform defaults)
    const selectors = connection.scrapingConfig?.selectors || this.config.scrapingSelectors;

    // Execute scraping script
    const scrapedData = await page.evaluate((selectors) => {
      // Client-side scraping logic
      return this.extractEarningsData(selectors);
    }, selectors);

    return scrapedData;
  }

  /**
   * Map scraped data to standardized format
   */
  protected abstract mapToStandardTransaction(
    scrapedData: any
  ): StandardizedTransaction;

  async validateConnection(connection: UserPlatformConnection): Promise<boolean> {
    const browser = await this.browserManager.getBrowser(connection.userId, this.platformCode);
    const page = await browser.newPage();

    try {
      // Load cookies
      const cookies = JSON.parse(decrypt(connection.sessionCookies));
      await page.setCookie(...cookies);

      // Navigate to dashboard
      await page.goto(connection.dashboardUrl);

      // Check if we're logged in (not redirected to login page)
      const isLoginPage = await this.isLoginPage(page);
      return !isLoginPage;
    } finally {
      await page.close();
    }
  }

  async fetchEarnings(
    connection: UserPlatformConnection,
    options: FetchOptions
  ): Promise<StandardizedTransaction[]> {
    const browser = await this.browserManager.getBrowser(connection.userId, this.platformCode);
    const page = await browser.newPage();

    try {
      // Load cookies
      const cookies = JSON.parse(decrypt(connection.sessionCookies));
      await page.setCookie(...cookies);

      // Scrape data
      const scrapedData = await this.scrape(connection, page);

      // Map to standard format
      const transactions = scrapedData.map(data =>
        this.mapToStandardTransaction(data)
      );

      // Filter by date range if specified
      return this.filterByDateRange(transactions, options);
    } finally {
      await page.close();
    }
  }

  /**
   * Detect if page is a login page
   */
  protected async isLoginPage(page: Page): Promise<boolean> {
    // Look for common login indicators
    const loginIndicators = [
      'input[type="password"]',
      'input[name="password"]',
      'form[action*="login"]',
      'a[href*="login"]'
    ];

    for (const selector of loginIndicators) {
      const element = await page.$(selector);
      if (element) return true;
    }

    // Check URL
    const url = page.url();
    return url.includes('login') || url.includes('signin');
  }

  protected filterByDateRange(
    transactions: StandardizedTransaction[],
    options: FetchOptions
  ): StandardizedTransaction[] {
    return transactions.filter(tx => {
      if (options.startDate && tx.transactionDate < options.startDate) return false;
      if (options.endDate && tx.transactionDate > options.endDate) return false;
      return true;
    });
  }

  abstract getRecommendedSyncFrequency(): number;
  abstract checkConnectionHealth(connection: UserPlatformConnection): Promise<boolean>;
}
```

**Example: Facebook Creator Studio Scraping Integration**

```typescript
class FacebookScrapingIntegration extends ScrapingIntegration {
  readonly platformCode = 'facebook';

  protected async scrape(
    connection: UserPlatformConnection,
    page: Page
  ): Promise<any[]> {
    // Navigate to Creator Studio earnings page
    const dashboardUrl = connection.dashboardUrl ||
      'https://business.facebook.com/creatorstudio/monetization';

    await page.goto(dashboardUrl);
    await page.waitForNetworkIdle();
    await new Promise(resolve => setTimeout(resolve, 5000)); // Extra wait for React to render

    // Get selectors
    const selectors = connection.scrapingConfig?.selectors || this.getDefaultSelectors();

    // Extract data from page
    const scrapedData = await page.evaluate((selectors: any) => {
      const earnings: any[] = [];

      // Find all earning rows
      const rows = document.querySelectorAll(selectors.earningRow);

      rows.forEach((row: Element) => {
        const dateEl = row.querySelector(selectors.date);
        const amountEl = row.querySelector(selectors.amount);
        const typeEl = row.querySelector(selectors.type);
        const descEl = row.querySelector(selectors.description);

        if (dateEl && amountEl) {
          earnings.push({
            date: dateEl.textContent?.trim(),
            amount: amountEl.textContent?.trim(),
            type: typeEl?.textContent?.trim() || 'Ad Revenue',
            description: descEl?.textContent?.trim() || ''
          });
        }
      });

      return earnings;
    }, selectors);

    return scrapedData;
  }

  private getDefaultSelectors() {
    return {
      earningRow: 'div[data-testid="earnings-row"]',
      date: 'div[data-testid="earnings-date"]',
      amount: 'div[data-testid="earnings-amount"]',
      type: 'div[data-testid="earnings-type"]',
      description: 'div[data-testid="earnings-description"]'
    };
  }

  protected mapToStandardTransaction(scrapedData: any): StandardizedTransaction {
    // Parse amount (e.g., "$123.45" -> 123.45)
    const amountMatch = scrapedData.amount.match(/[\d,]+\.?\d*/);
    const amount = amountMatch ? parseFloat(amountMatch[0].replace(/,/g, '')) : 0;

    // Parse currency
    const currency = scrapedData.amount.includes('$') ? 'USD' :
                    scrapedData.amount.includes('€') ? 'EUR' :
                    scrapedData.amount.includes('£') ? 'GBP' : 'USD';

    // Parse date
    const transactionDate = new Date(scrapedData.date);

    return {
      externalTransactionId: null, // Facebook doesn't provide transaction IDs in UI
      transactionType: 'ad_revenue',
      transactionCategory: 'revenue',
      amount,
      currency,
      transactionDate,
      description: scrapedData.description || 'Facebook Ad Revenue',
      rawData: scrapedData,
      metadata: {
        scraped_type: scrapedData.type
      }
    };
  }

  getRecommendedSyncFrequency(): number {
    return 120; // Every 2 hours (less frequent to avoid detection)
  }

  async checkConnectionHealth(connection: UserPlatformConnection): Promise<boolean> {
    return this.validateConnection(connection);
  }
}
```

**Platform-Specific Scraping Configuration:**

Each scraping integration must document:

1. **Login URL**
2. **Dashboard URL**
3. **CSS Selectors**
4. **Pagination Strategy**
5. **Wait Times**

**Facebook Creator Studio:**
```yaml
platform_code: facebook
login_url: https://www.facebook.com/login
dashboard_url: https://business.facebook.com/creatorstudio/monetization

selectors:
  earningRow: 'div[data-testid="earnings-row"]'
  date: 'div[data-testid="earnings-date"]'
  amount: 'div[data-testid="earnings-amount"]'
  type: 'div[data-testid="earnings-type"]'
  description: 'div[data-testid="earnings-description"]'

pagination:
  type: infinite_scroll
  scroll_delay_ms: 2000
  max_scrolls: 50

wait_time_ms: 5000
session_duration_hours: 24
keepalive_interval_minutes: 15
```

**TikTok Creator Fund:**
```yaml
platform_code: tiktok
login_url: https://www.tiktok.com/login
dashboard_url: https://www.tiktok.com/creator/fund/dashboard

selectors:
  earningRow: '.earnings-table-row'
  date: '.earnings-date'
  amount: '.earnings-amount'
  views: '.earnings-views'
  videos: '.earnings-videos'

pagination:
  type: button_click
  next_button_selector: 'button.next-page'
  disabled_class: 'disabled'

wait_time_ms: 3000
session_duration_hours: 12
keepalive_interval_minutes: 10
```

### 4.4 Integration Registry

```typescript
/**
 * Central registry of all platform integrations
 */
class PlatformIntegrationRegistry {
  private integrations = new Map<string, IPlatformIntegration>();

  register(integration: IPlatformIntegration): void {
    this.integrations.set(integration.platformCode, integration);
  }

  get(platformCode: string): IPlatformIntegration {
    const integration = this.integrations.get(platformCode);
    if (!integration) {
      throw new Error(`No integration found for platform: ${platformCode}`);
    }
    return integration;
  }

  getAllPlatforms(): string[] {
    return Array.from(this.integrations.keys());
  }
}

// Initialize registry
const registry = new PlatformIntegrationRegistry();

// Register API integrations
registry.register(new OnlyFansIntegration(onlyfansConfig));
registry.register(new YouTubeIntegration(youtubeConfig));
registry.register(new PatreonIntegration(patreonConfig));

// Register scraping integrations
registry.register(new FacebookScrapingIntegration(facebookConfig, browserManager));
registry.register(new TikTokScrapingIntegration(tiktokConfig, browserManager));
registry.register(new InstagramScrapingIntegration(instagramConfig, browserManager));
```

---

## 5. Scheduled Jobs & Data Synchronization

### 5.1 Job Scheduling Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Job Scheduler                             │
│                    (Bull Queue + Redis)                      │
└─────────────────┬───────────────────────────────────────────┘
                  │
     ┌────────────┼────────────┬──────────────────┐
     │            │            │                  │
     ▼            ▼            ▼                  ▼
┌──────────┐ ┌─────────┐ ┌──────────────┐ ┌────────────┐
│ Earnings │ │ Session │ │ Data         │ │ Cleanup    │
│ Sync     │ │ Keep-   │ │ Validation   │ │ Jobs       │
│ Jobs     │ │ Alive   │ │ Jobs         │ │            │
│          │ │ Jobs    │ │              │ │            │
└──────────┘ └─────────┘ └──────────────┘ └────────────┘
```

### 5.2 Earnings Sync Job

**Job Type:** `earnings-sync`

**Purpose:** Periodically fetch and sync earnings data from connected platforms

**Trigger:**
- Scheduled (based on `sync_frequency_minutes` per connection)
- Manual (user-initiated)
- Initial (immediately after connecting platform)

**Process:**

```typescript
interface EarningsSyncJob {
  userId: number;
  platformConnectionId: number;
  jobType: 'scheduled' | 'manual' | 'initial';
  options?: {
    startDate?: Date;
    endDate?: Date;
    fullSync?: boolean; // Sync all historical data
  };
}

async function processEarningsSyncJob(job: EarningsSyncJob): Promise<void> {
  const startTime = Date.now();
  const syncJob = await createSyncJobRecord(job);

  try {
    // 1. Get platform connection
    const connection = await platformConnectionRepo.findById(job.platformConnectionId);

    if (!connection.isActive) {
      throw new Error('Platform connection is not active');
    }

    // 2. Get integration handler
    const integration = registry.get(connection.platform.platformCode);

    // 3. Check connection health
    const isHealthy = await integration.checkConnectionHealth(connection);

    if (!isHealthy) {
      throw new Error('Connection health check failed');
    }

    // 4. Determine date range
    const options: FetchOptions = {
      startDate: job.options?.startDate || connection.lastSyncAt || getDefaultStartDate(),
      endDate: job.options?.endDate || new Date()
    };

    // 5. Fetch earnings
    await updateSyncJobStatus(syncJob.id, 'running');
    const transactions = await integration.fetchEarnings(connection, options);

    // 6. Transform and insert/update earnings
    let inserted = 0;
    let updated = 0;
    let skipped = 0;

    for (const transaction of transactions) {
      const result = await upsertEarning(connection, transaction);

      if (result.action === 'inserted') inserted++;
      else if (result.action === 'updated') updated++;
      else skipped++;
    }

    // 7. Update sync job record
    const executionTime = Date.now() - startTime;
    await completeSyncJob(syncJob.id, {
      status: 'completed',
      recordsFetched: transactions.length,
      recordsInserted: inserted,
      recordsUpdated: updated,
      recordsSkipped: skipped,
      executionTimeMs: executionTime
    });

    // 8. Update platform connection
    await platformConnectionRepo.update(connection.id, {
      lastSyncAt: new Date(),
      lastSyncStatus: 'success'
    });

    // 9. Schedule next sync
    await scheduleNextSync(connection);

  } catch (error) {
    // Handle error
    await failSyncJob(syncJob.id, error);

    // Update connection
    await platformConnectionRepo.update(job.platformConnectionId, {
      lastSyncStatus: 'failed',
      lastSyncError: error.message
    });

    // Retry logic
    if (syncJob.retryCount < syncJob.maxRetries) {
      await retrySync(job, syncJob.retryCount + 1);
    } else {
      // Notify user of failure
      await notifyUser(job.userId, 'sync_failed', {
        platform: connection.platform.platformName,
        error: error.message
      });
    }
  }
}

async function upsertEarning(
  connection: UserPlatformConnection,
  transaction: StandardizedTransaction
): Promise<{ action: 'inserted' | 'updated' | 'skipped' }> {
  // Check if transaction already exists
  const existing = await earningsRepo.findByExternalId(
    connection.userId,
    connection.platformId,
    transaction.externalTransactionId,
    transaction.transactionDate
  );

  if (existing) {
    // Check if data has changed
    if (hasChanged(existing, transaction)) {
      await earningsRepo.update(existing.id, {
        amount: transaction.amount,
        description: transaction.description,
        // ... other fields
        updatedAt: new Date()
      });
      return { action: 'updated' };
    } else {
      return { action: 'skipped' };
    }
  } else {
    // Insert new earning
    await earningsRepo.create({
      userId: connection.userId,
      platformConnectionId: connection.id,
      platformId: connection.platformId,
      externalTransactionId: transaction.externalTransactionId,
      transactionType: transaction.transactionType,
      transactionCategory: transaction.transactionCategory,
      amount: transaction.amount,
      currency: transaction.currency,
      amountUsd: await convertToUSD(transaction.amount, transaction.currency),
      platformFee: transaction.platformFee,
      platformFeeCurrency: transaction.platformFeeCurrency,
      netAmount: transaction.netAmount,
      transactionDate: transaction.transactionDate,
      postedDate: transaction.postedDate,
      payoutDate: transaction.payoutDate,
      description: transaction.description,
      payerInfo: transaction.payerInfo,
      contentInfo: transaction.contentInfo,
      rawData: transaction.rawData,
      metadata: transaction.metadata,
      dataSource: connection.platform.integrationType,
      scrapedAt: new Date()
    });
    return { action: 'inserted' };
  }
}
```

**Scheduling Strategy:**

```typescript
async function scheduleNextSync(connection: UserPlatformConnection): Promise<void> {
  const queue = getEarningsSyncQueue();

  // Remove any existing scheduled jobs for this connection
  await queue.removeRepeatable('earnings-sync', {
    jobId: `sync-${connection.id}`
  });

  // Schedule new job
  await queue.add(
    'earnings-sync',
    {
      userId: connection.userId,
      platformConnectionId: connection.id,
      jobType: 'scheduled'
    },
    {
      jobId: `sync-${connection.id}`,
      repeat: {
        every: connection.syncFrequencyMinutes * 60 * 1000 // Convert to milliseconds
      }
    }
  );
}
```

### 5.3 Session Keep-Alive Job

**Job Type:** `session-keepalive`

**Purpose:** Maintain active web scraping sessions by refreshing cookies

**Trigger:** Scheduled (every 15 minutes by default, configurable per platform)

**Process:**

```typescript
interface SessionKeepAliveJob {
  userId: number;
  platformConnectionId: number;
}

async function processSessionKeepAliveJob(job: SessionKeepAliveJob): Promise<void> {
  try {
    // 1. Get platform connection
    const connection = await platformConnectionRepo.findById(job.platformConnectionId);

    if (!connection.isActive || connection.platform.integrationType !== 'scraping') {
      return; // Skip if not active or not a scraping connection
    }

    // 2. Get integration handler
    const integration = registry.get(connection.platform.platformCode) as ScrapingIntegration;

    // 3. Open headless browser
    const browser = await browserManager.getBrowser(connection.userId, connection.platform.platformCode);
    const page = await browser.newPage();

    try {
      // 4. Load saved cookies
      const cookies = JSON.parse(decrypt(connection.sessionCookies));
      await page.setCookie(...cookies);

      // 5. Navigate to dashboard (this refreshes the session)
      await page.goto(connection.dashboardUrl, { waitUntil: 'networkidle2' });

      // 6. Check if still logged in
      const isLoginPage = await integration['isLoginPage'](page);

      if (isLoginPage) {
        // Session expired!
        await handleSessionExpiration(connection);
      } else {
        // Session still valid - save refreshed cookies
        const newCookies = await page.cookies();
        await platformConnectionRepo.update(connection.id, {
          sessionCookies: encrypt(JSON.stringify(newCookies)),
          updatedAt: new Date()
        });
      }

    } finally {
      await page.close();
    }

  } catch (error) {
    console.error(`Keep-alive failed for connection ${job.platformConnectionId}:`, error);
    // Don't throw - we'll try again in 15 minutes
  }
}

async function handleSessionExpiration(connection: UserPlatformConnection): Promise<void> {
  // 1. Mark connection as inactive
  await platformConnectionRepo.update(connection.id, {
    isActive: false,
    lastSyncStatus: 'failed',
    lastSyncError: 'Session expired - please reconnect'
  });

  // 2. Stop all sync jobs for this connection
  const queue = getEarningsSyncQueue();
  await queue.removeRepeatable('earnings-sync', {
    jobId: `sync-${connection.id}`
  });

  // 3. Stop keep-alive job
  const keepAliveQueue = getKeepAliveQueue();
  await keepAliveQueue.removeRepeatable('session-keepalive', {
    jobId: `keepalive-${connection.id}`
  });

  // 4. Notify user
  await notifyUser(connection.userId, 'session_expired', {
    platform: connection.platform.platformName,
    message: 'Your session has expired. Please reconnect your account.'
  });
}
```

### 5.4 Data Validation & Cleanup Jobs

**Currency Conversion Job:**
```typescript
// Runs daily to update USD conversions for non-USD transactions
async function processCurrencyConversionJob(): Promise<void> {
  // Find all earnings with non-USD currency and outdated USD conversion
  const earnings = await earningsRepo.findNeedingConversion();

  for (const earning of earnings) {
    const rate = await getExchangeRate(earning.currency, 'USD', earning.transactionDate);
    const amountUsd = earning.amount * rate;

    await earningsRepo.update(earning.id, { amountUsd });
  }
}
```

**Duplicate Detection Job:**
```typescript
// Runs weekly to detect and merge duplicate transactions
async function processDuplicateDetectionJob(): Promise<void> {
  const users = await userRepo.findAll();

  for (const user of users) {
    const duplicates = await earningsRepo.findPotentialDuplicates(user.id);

    for (const duplicateGroup of duplicates) {
      // Notify user or auto-merge based on confidence
      if (duplicateGroup.confidence > 0.95) {
        await mergeDuplicates(duplicateGroup);
      } else {
        await notifyUserOfPotentialDuplicate(user.id, duplicateGroup);
      }
    }
  }
}
```

### 5.5 Job Queue Configuration

```typescript
import Bull from 'bull';
import Redis from 'ioredis';

// Redis connection
const redisConfig = {
  host: process.env.REDIS_HOST || 'localhost',
  port: parseInt(process.env.REDIS_PORT || '6379'),
  password: process.env.REDIS_PASSWORD,
  db: 0
};

// Create job queues
const earningsSyncQueue = new Bull('earnings-sync', {
  redis: redisConfig,
  defaultJobOptions: {
    attempts: 3,
    backoff: {
      type: 'exponential',
      delay: 60000 // 1 minute
    },
    removeOnComplete: 100, // Keep last 100 completed jobs
    removeOnFail: 500 // Keep last 500 failed jobs
  }
});

const sessionKeepAliveQueue = new Bull('session-keepalive', {
  redis: redisConfig,
  defaultJobOptions: {
    attempts: 1, // Don't retry keep-alive
    removeOnComplete: 50
  }
});

// Process jobs
earningsSyncQueue.process(10, processEarningsSyncJob); // Process up to 10 jobs concurrently
sessionKeepAliveQueue.process(5, processSessionKeepAliveJob);

// Job event listeners
earningsSyncQueue.on('completed', (job, result) => {
  console.log(`Sync job ${job.id} completed`);
});

earningsSyncQueue.on('failed', (job, err) => {
  console.error(`Sync job ${job.id} failed:`, err);
});
```

---

## 6. Security & Authentication

### 6.1 User Authentication

**JWT-based authentication:**
- Access tokens: 15-minute expiration
- Refresh tokens: 30-day expiration
- Stored in httpOnly cookies (web) or secure storage (mobile)

**Password Requirements:**
- Minimum 8 characters
- Must contain uppercase, lowercase, number, and special character
- bcrypt hashing with salt rounds = 12

**Multi-Factor Authentication (Future):**
- TOTP-based 2FA
- SMS backup codes
- Recovery codes

### 6.2 API Security

**Rate Limiting:**
```typescript
// Per user rate limits
const rateLimits = {
  authentication: '10 requests/15min',
  api_general: '1000 requests/hour',
  platform_connection: '5 requests/minute',
  manual_sync: '10 requests/hour'
};
```

**Request Validation:**
- Input sanitization
- Schema validation (Joi/Zod)
- SQL injection prevention (parameterized queries)
- XSS prevention

### 6.3 Data Encryption

**At Rest:**
- API keys: AES-256-GCM encryption
- Session cookies: AES-256-GCM encryption
- Passwords: bcrypt (one-way hashing)

**In Transit:**
- HTTPS/TLS 1.3 for all API communication
- Certificate pinning for mobile apps

**Encryption Service:**
```typescript
import crypto from 'crypto';

const ENCRYPTION_KEY = process.env.ENCRYPTION_KEY; // 32-byte key
const ALGORITHM = 'aes-256-gcm';

function encrypt(text: string): string {
  const iv = crypto.randomBytes(16);
  const cipher = crypto.createCipheriv(ALGORITHM, Buffer.from(ENCRYPTION_KEY, 'hex'), iv);

  let encrypted = cipher.update(text, 'utf8', 'hex');
  encrypted += cipher.final('hex');

  const authTag = cipher.getAuthTag();

  return iv.toString('hex') + ':' + authTag.toString('hex') + ':' + encrypted;
}

function decrypt(encryptedData: string): string {
  const parts = encryptedData.split(':');
  const iv = Buffer.from(parts[0], 'hex');
  const authTag = Buffer.from(parts[1], 'hex');
  const encrypted = parts[2];

  const decipher = crypto.createDecipheriv(ALGORITHM, Buffer.from(ENCRYPTION_KEY, 'hex'), iv);
  decipher.setAuthTag(authTag);

  let decrypted = decipher.update(encrypted, 'hex', 'utf8');
  decrypted += decipher.final('utf8');

  return decrypted;
}
```

### 6.4 Platform API Security

**Credential Storage:**
- Never log API keys or tokens
- Encrypted at rest in database
- Decrypted only in memory during API calls
- Cleared from memory immediately after use

**API Key Rotation:**
- Support for updating API keys without disconnecting
- Automatic detection of invalid/expired keys
- User notification for manual key updates

---

## 7. Technology Stack

### 7.1 Backend

**Core:**
- **Runtime:** Node.js 18+ (LTS)
- **Language:** TypeScript 5+
- **Framework:** Express.js 4.18+

**Database:**
- **Primary:** PostgreSQL 15+
- **Caching:** Redis 7+
- **ORM/Query Builder:** Prisma or TypeORM (TBD)

**Job Processing:**
- **Queue:** Bull (with Redis backend)
- **Scheduler:** node-cron (for recurring jobs)

**Web Scraping:**
- **Browser Automation:** Puppeteer 21+
- **Proxy Support:** Optional rotating proxies

**Security:**
- **Authentication:** jsonwebtoken
- **Password Hashing:** bcrypt
- **Encryption:** crypto (Node.js native)
- **Validation:** Joi or Zod

**HTTP Client:**
- **API Requests:** axios with interceptors

**Utilities:**
- **Logging:** Winston or Pino
- **Monitoring:** Prometheus + Grafana (future)
- **Error Tracking:** Sentry (future)

### 7.2 Frontend

**Web Application:**
- **Framework:** React 18+
- **Language:** TypeScript
- **State Management:** Zustand or Redux Toolkit
- **Routing:** React Router 6+
- **UI Components:** Material-UI or shadcn/ui
- **Charts:** Recharts or Chart.js
- **Date Handling:** date-fns
- **HTTP Client:** axios
- **Build Tool:** Vite

**Mobile Application:**
- **Framework:** React Native 0.72+
- **Navigation:** React Navigation
- **State Management:** Zustand
- **UI Components:** React Native Paper
- **Charts:** react-native-chart-kit

### 7.3 DevOps

**Containerization:**
- **Docker** for all services
- **Docker Compose** for local development

**CI/CD:**
- GitHub Actions (TBD)
- Automated testing and deployment

**Hosting:**
- **Backend:** AWS EC2 / GCP Compute Engine / DigitalOcean
- **Database:** AWS RDS PostgreSQL / Managed PostgreSQL
- **Redis:** AWS ElastiCache / Redis Cloud
- **Storage:** AWS S3 (for logs/screenshots)

**Monitoring:**
- **APM:** New Relic or Datadog (future)
- **Logs:** CloudWatch or Loki
- **Uptime:** UptimeRobot

---

## 8. Deployment Architecture

### 8.1 Production Architecture

```
                              ┌─────────────────┐
                              │   Cloudflare    │
                              │   CDN + WAF     │
                              └────────┬────────┘
                                       │
                              ┌────────▼────────┐
                              │  Load Balancer  │
                              │   (NGINX)       │
                              └────────┬────────┘
                                       │
                ┌──────────────────────┼──────────────────────┐
                │                      │                      │
         ┌──────▼──────┐      ┌───────▼──────┐      ┌───────▼──────┐
         │   API       │      │    API       │      │    API       │
         │   Server 1  │      │    Server 2  │      │    Server 3  │
         │   (Express) │      │   (Express)  │      │   (Express)  │
         └──────┬──────┘      └───────┬──────┘      └───────┬──────┘
                │                     │                      │
                └──────────────────────┼──────────────────────┘
                                       │
                ┌──────────────────────┼──────────────────────┐
                │                      │                      │
         ┌──────▼──────┐      ┌───────▼──────┐      ┌───────▼──────┐
         │  PostgreSQL │      │    Redis     │      │   Job Queue  │
         │  (Primary)  │      │   (Cache +   │      │   Workers    │
         │             │      │    Queue)    │      │   (Bull)     │
         └─────────────┘      └──────────────┘      └──────────────┘
                │
         ┌──────▼──────┐
         │ PostgreSQL  │
         │  (Replica)  │
         │  (Read-only)│
         └─────────────┘
```

### 8.2 Scalability Considerations

**Horizontal Scaling:**
- Stateless API servers (can scale to N instances)
- Session data in Redis (shared across instances)
- Bull queue workers (can scale independently)

**Database Scaling:**
- Read replicas for analytics queries
- Connection pooling (pg-pool)
- Partitioning earnings table by date (future)

**Caching Strategy:**
- Redis for:
  - User sessions
  - Frequently accessed aggregations
  - Rate limiting counters
  - Job queue state
- CDN for static assets

**Background Job Scaling:**
- Separate worker processes for job processing
- Can scale workers independently from API servers
- Queue-based distribution ensures even load

---

## Appendices

### A. Sample Platform Integration Configurations

See sections 4.2 and 4.3 for detailed examples.

### B. Database Indexes Strategy

All indexes are documented in section 2.1 alongside table definitions.

### C. API Documentation

Full API documentation will be generated using OpenAPI/Swagger specification.

### D. Error Codes & Messages

```typescript
const ErrorCodes = {
  // Authentication
  AUTH_INVALID_CREDENTIALS: 'Invalid email or password',
  AUTH_TOKEN_EXPIRED: 'Your session has expired',
  AUTH_TOKEN_INVALID: 'Invalid authentication token',

  // Platform Connection
  PLATFORM_CONNECTION_FAILED: 'Failed to connect to platform',
  PLATFORM_INVALID_CREDENTIALS: 'Invalid platform credentials',
  PLATFORM_SESSION_EXPIRED: 'Platform session has expired',
  PLATFORM_NOT_SUPPORTED: 'Platform is not supported',

  // Sync
  SYNC_IN_PROGRESS: 'Sync already in progress',
  SYNC_FAILED: 'Failed to sync earnings data',

  // Validation
  VALIDATION_ERROR: 'Validation error',

  // Rate Limiting
  RATE_LIMIT_EXCEEDED: 'Too many requests, please try again later'
};
```

### E. Future Enhancements

1. **Advanced Analytics:**
   - Predictive earnings forecasting
   - Anomaly detection
   - Comparative analytics across platforms

2. **Notifications:**
   - Email/SMS alerts for milestones
   - Daily/weekly earnings reports
   - Session expiration warnings

3. **Tax Features:**
   - Tax document generation (1099, etc.)
   - Tax withholding tracking
   - Quarterly tax estimates

4. **Multi-User Support:**
   - Team accounts for agencies
   - Client management for managers

5. **API Access:**
   - Public API for third-party integrations
   - Webhooks for real-time updates

6. **Mobile Features:**
   - Push notifications
   - Biometric authentication
   - Offline mode

---

## Document Version

**Version:** 1.0
**Date:** 2025-12-18
**Status:** Draft for Review
**Next Review:** TBD after stakeholder feedback
