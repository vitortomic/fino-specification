# Fino Earnings Aggregator - Visual Diagrams

This document contains Mermaid diagrams that can be rendered in GitHub, GitLab, or any Markdown viewer that supports Mermaid.

## Table of Contents

1. [System Architecture Diagram](#system-architecture-diagram)
2. [User Registration Flow](#user-registration-flow)
3. [API Platform Connection Flow](#api-platform-connection-flow)
4. [Web Scraping Platform Connection Flow](#web-scraping-platform-connection-flow)
5. [Session Expiration Handling Flow](#session-expiration-handling-flow)
6. [Earnings Sync Job Flow](#earnings-sync-job-flow)
7. [Database Entity Relationship Diagram](#database-entity-relationship-diagram)
8. [Platform Integration Class Diagram](#platform-integration-class-diagram)

---

## System Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        WebApp[Web Application<br/>React]
        MobileApp[Mobile App<br/>React Native]
    end

    subgraph "API Gateway Layer"
        API[API Server<br/>Express.js]
        Auth[Authentication]
        RateLimit[Rate Limiting]
    end

    subgraph "Application Layer"
        UserSvc[User Management<br/>Service]
        PlatformSvc[Platform Integration<br/>Service]
        EarningsSvc[Earnings Aggregation<br/>Service]
        SessionSvc[Session Management<br/>Service]
        AnalyticsSvc[Analytics<br/>Service]
        NotifSvc[Notification<br/>Service]
    end

    subgraph "Integration Layer"
        IntegrationMgr[Platform Integration Manager]

        subgraph "API Integrations"
            OnlyFansAPI[OnlyFans API]
            YouTubeAPI[YouTube API]
            PatreonAPI[Patreon API]
        end

        subgraph "Web Scrapers"
            FacebookScraper[Facebook Scraper]
            TikTokScraper[TikTok Scraper]
            InstagramScraper[Instagram Scraper]
        end
    end

    subgraph "Background Jobs Layer"
        SyncScheduler[Earnings Sync<br/>Scheduler]
        KeepAliveScheduler[Session Keep-Alive<br/>Scheduler]
        ValidationJobs[Data Validation<br/>Jobs]
    end

    subgraph "Data Layer"
        PostgreSQL[(PostgreSQL<br/>Users, Earnings,<br/>Platforms)]
        Redis[(Redis<br/>Sessions, Queue,<br/>Cache)]
        FileStorage[(File Storage<br/>Logs, Screenshots)]
    end

    WebApp --> API
    MobileApp --> API

    API --> Auth
    API --> RateLimit

    API --> UserSvc
    API --> PlatformSvc
    API --> EarningsSvc
    API --> AnalyticsSvc

    PlatformSvc --> IntegrationMgr
    EarningsSvc --> IntegrationMgr
    SessionSvc --> IntegrationMgr

    IntegrationMgr --> OnlyFansAPI
    IntegrationMgr --> YouTubeAPI
    IntegrationMgr --> PatreonAPI
    IntegrationMgr --> FacebookScraper
    IntegrationMgr --> TikTokScraper
    IntegrationMgr --> InstagramScraper

    SyncScheduler --> IntegrationMgr
    KeepAliveScheduler --> SessionSvc

    UserSvc --> PostgreSQL
    PlatformSvc --> PostgreSQL
    EarningsSvc --> PostgreSQL
    SessionSvc --> PostgreSQL

    Auth --> Redis
    RateLimit --> Redis
    SyncScheduler --> Redis
    KeepAliveScheduler --> Redis

    ValidationJobs --> PostgreSQL

    style WebApp fill:#e1f5ff
    style MobileApp fill:#e1f5ff
    style API fill:#fff4e6
    style IntegrationMgr fill:#f3e5f5
    style PostgreSQL fill:#e8f5e9
    style Redis fill:#ffebee
```

---

## User Registration Flow

```mermaid
sequenceDiagram
    actor User
    participant WebUI as Web UI
    participant API as API Server
    participant AuthSvc as Auth Service
    participant DB as PostgreSQL

    User->>WebUI: Navigate to signup page
    WebUI->>User: Display registration form

    User->>WebUI: Submit form (email, username, password)
    WebUI->>API: POST /api/auth/register

    API->>AuthSvc: Validate registration data

    alt Validation fails
        AuthSvc->>API: Validation error
        API->>WebUI: 400 Bad Request
        WebUI->>User: Show error message
    else Validation succeeds
        AuthSvc->>DB: Check email/username uniqueness

        alt Email or username exists
            DB->>AuthSvc: Duplicate found
            AuthSvc->>API: Duplicate error
            API->>WebUI: 409 Conflict
            WebUI->>User: Show error message
        else No duplicate
            AuthSvc->>AuthSvc: Hash password (bcrypt)
            AuthSvc->>DB: INSERT INTO users
            DB->>AuthSvc: User created (ID: 123)

            AuthSvc->>AuthSvc: Generate JWT token
            AuthSvc->>API: User + token
            API->>WebUI: 201 Created + token

            WebUI->>WebUI: Store token in localStorage
            WebUI->>User: Redirect to dashboard
        end
    end
```

---

## API Platform Connection Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Web/Mobile UI
    participant API as API Server
    participant PlatformSvc as Platform Service
    participant Integration as Platform Integration
    participant ExternalAPI as External Platform API
    participant DB as PostgreSQL
    participant Queue as Job Queue

    User->>UI: Click "Connect Platform"
    UI->>User: Show platform list
    User->>UI: Select platform (e.g., OnlyFans)

    UI->>API: GET /api/platforms/onlyfans/config
    API->>PlatformSvc: Get platform config
    PlatformSvc->>DB: SELECT FROM platform_integration_configs
    DB->>PlatformSvc: Config (requires user_id, no OAuth)
    PlatformSvc->>API: Platform config
    API->>UI: Display form

    UI->>User: Show input form (Platform User ID)
    User->>UI: Enter user ID "12345"
    User->>UI: Click "Connect"

    UI->>API: POST /api/platforms/connect<br/>{platform: "onlyfans", user_id: "12345"}
    API->>PlatformSvc: Validate and connect

    PlatformSvc->>Integration: Get OnlyFans integration
    PlatformSvc->>Integration: validateConnection(credentials)
    Integration->>ExternalAPI: Test API call (GET /balance)

    alt Invalid credentials
        ExternalAPI->>Integration: 401 Unauthorized
        Integration->>PlatformSvc: Validation failed
        PlatformSvc->>API: Error
        API->>UI: 400 Bad Request
        UI->>User: Show error message
    else Valid credentials
        ExternalAPI->>Integration: 200 OK
        Integration->>PlatformSvc: Valid

        PlatformSvc->>DB: INSERT INTO user_platform_connections<br/>(encrypt credentials)
        DB->>PlatformSvc: Connection created (ID: 42)

        PlatformSvc->>Queue: Schedule immediate sync<br/>(job_type: "initial")
        Queue->>PlatformSvc: Job queued (ID: 123)

        PlatformSvc->>API: Success + job_id
        API->>UI: 200 OK {connection_id: 42, job_id: 123}

        UI->>User: Show "Syncing..." progress

        loop Poll sync status
            UI->>API: GET /api/sync-jobs/123
            API->>DB: SELECT FROM sync_jobs WHERE id=123
            DB->>API: Job status
            API->>UI: Status update

            alt Job completed
                UI->>User: Show "Successfully imported 247 transactions"
                UI->>UI: Redirect to dashboard
            else Job failed
                UI->>User: Show error message
            end
        end

        Queue->>PlatformSvc: Schedule recurring sync (every 60 min)
    end
```

---

## Web Scraping Platform Connection Flow

```mermaid
sequenceDiagram
    actor User
    participant UI as Web/Mobile UI
    participant API as API Server
    participant PlatformSvc as Platform Service
    participant BrowserMgr as Browser Manager
    participant Browser as Puppeteer Browser
    participant DB as PostgreSQL
    participant Queue as Job Queue

    User->>UI: Select platform (e.g., Facebook)
    UI->>API: GET /api/platforms/facebook/config
    API->>UI: Config (integration_type: "scraping")

    UI->>User: Show "We'll open a browser for you to login"
    User->>UI: Click "Start Login Process"

    UI->>API: POST /api/platforms/scraping/start-login<br/>{platform: "facebook"}
    API->>PlatformSvc: Initialize login

    PlatformSvc->>DB: INSERT INTO user_platform_connections<br/>(status: "pending_login")
    DB->>PlatformSvc: Connection created (ID: 43)

    PlatformSvc->>BrowserMgr: Launch visible browser
    BrowserMgr->>Browser: Launch Chromium (headless: false)
    Browser->>BrowserMgr: Browser ready (session: "sess_abc123")

    BrowserMgr->>Browser: Navigate to Facebook login
    Browser->>User: Display Facebook login page

    BrowserMgr->>API: Browser session ready
    API->>UI: {connection_id: 43, browser_session_id: "sess_abc123"}
    UI->>User: Show "Please login in the browser window"

    Note over User,Browser: User manually logs in to Facebook
    User->>Browser: Enter email/password
    User->>Browser: Complete 2FA (if needed)
    User->>Browser: Navigate to Creator Studio

    User->>UI: Click "I'm Logged In" in our app

    UI->>API: POST /api/platforms/scraping/complete-login<br/>{connection_id: 43, session_id: "sess_abc123"}
    API->>PlatformSvc: Complete login

    PlatformSvc->>BrowserMgr: Extract cookies
    BrowserMgr->>Browser: Get cookies()
    Browser->>BrowserMgr: Cookie data

    PlatformSvc->>BrowserMgr: Get current URL
    BrowserMgr->>Browser: page.url()
    Browser->>BrowserMgr: Dashboard URL

    BrowserMgr->>Browser: Close browser

    PlatformSvc->>PlatformSvc: Encrypt cookies
    PlatformSvc->>DB: UPDATE user_platform_connections<br/>SET cookies, dashboard_url, status="validating"

    Note over PlatformSvc,Browser: Validate session
    PlatformSvc->>BrowserMgr: Open headless browser
    BrowserMgr->>Browser: Launch (headless: true)
    PlatformSvc->>Browser: Load saved cookies
    PlatformSvc->>Browser: Navigate to dashboard

    alt Session invalid (redirected to login)
        Browser->>PlatformSvc: Detected login page
        PlatformSvc->>API: Session validation failed
        API->>UI: Error: Please try again
        UI->>User: Show error
    else Session valid
        Browser->>PlatformSvc: Dashboard loaded successfully
        BrowserMgr->>Browser: Close browser

        PlatformSvc->>DB: UPDATE status="active"

        PlatformSvc->>Queue: Schedule immediate scrape (job_type: "initial")
        Queue->>PlatformSvc: Job queued (ID: 124)

        PlatformSvc->>Queue: Schedule recurring scrape (every 60 min)
        PlatformSvc->>Queue: Schedule keep-alive (every 15 min)

        PlatformSvc->>API: Success
        API->>UI: {connection_id: 43, scrape_job_id: 124, status: "connected"}

        UI->>User: Show "Scraping earnings..." progress

        loop Monitor scrape
            UI->>API: GET /api/sync-jobs/124
            API->>UI: Job status
        end

        UI->>User: Show "Successfully imported 143 transactions"
        UI->>UI: Redirect to dashboard
    end
```

---

## Session Expiration Handling Flow

```mermaid
sequenceDiagram
    participant Scheduler as Keep-Alive Scheduler
    participant Worker as Job Worker
    participant BrowserMgr as Browser Manager
    participant Browser as Puppeteer Browser
    participant DB as PostgreSQL
    participant NotifSvc as Notification Service
    participant User

    Note over Scheduler: Every 15 minutes
    Scheduler->>Worker: Execute keep-alive job<br/>(connection_id: 43)

    Worker->>DB: SELECT FROM user_platform_connections<br/>WHERE id=43
    DB->>Worker: Connection data (with encrypted cookies)

    Worker->>BrowserMgr: Get browser for user
    BrowserMgr->>Browser: Launch headless browser

    Worker->>Worker: Decrypt cookies
    Worker->>Browser: Set cookies
    Worker->>Browser: Navigate to dashboard URL

    alt Redirected to login page
        Browser->>Worker: Current URL contains "login"
        Browser->>Worker: Detected password input field

        Worker->>Worker: Session expired detected!

        Worker->>DB: UPDATE user_platform_connections<br/>SET is_active=false, last_sync_error="Session expired"

        Worker->>Scheduler: Remove sync jobs for connection 43
        Worker->>Scheduler: Remove keep-alive jobs for connection 43

        Worker->>NotifSvc: Send notification
        NotifSvc->>NotifSvc: Create email
        NotifSvc->>User: Email: "Your Facebook session expired"
        NotifSvc->>DB: INSERT INTO notifications (in-app)

        Worker->>BrowserMgr: Close browser
        Worker->>Scheduler: Job complete (session expired)

    else Still logged in (on dashboard)
        Browser->>Worker: Dashboard page loaded

        Worker->>Browser: Get refreshed cookies
        Browser->>Worker: New cookie data

        Worker->>Worker: Encrypt cookies
        Worker->>DB: UPDATE user_platform_connections<br/>SET session_cookies=new_encrypted_cookies

        Worker->>BrowserMgr: Close browser
        Worker->>Scheduler: Job complete (session refreshed)
    end
```

---

## Earnings Sync Job Flow

```mermaid
flowchart TD
    Start([Sync Job Triggered]) --> GetConnection[Get Platform Connection from DB]

    GetConnection --> CheckActive{Is Connection Active?}
    CheckActive -->|No| EndError([End: Connection Inactive])
    CheckActive -->|Yes| GetIntegration[Get Integration Handler]

    GetIntegration --> CheckHealth{Connection Health Check}
    CheckHealth -->|Failed| MarkFailed[Mark Connection Failed]
    MarkFailed --> Notify[Notify User]
    Notify --> EndError

    CheckHealth -->|Passed| CreateJob[Create Sync Job Record<br/>status: 'running']

    CreateJob --> DetermineDateRange[Determine Date Range<br/>lastSyncAt to now]

    DetermineDateRange --> CheckType{Integration Type?}

    CheckType -->|API| FetchAPI[Call Platform API<br/>fetchEarnings]
    CheckType -->|Scraping| FetchScrape[Launch Browser<br/>Scrape Dashboard]

    FetchAPI --> MapData[Map to StandardizedTransaction]
    FetchScrape --> MapData

    MapData --> ProcessLoop{More Transactions?}

    ProcessLoop -->|Yes| CheckExists{Transaction Exists<br/>in DB?}

    CheckExists -->|No| InsertEarning[INSERT INTO earnings<br/>Convert currency to USD<br/>Store raw data]
    CheckExists -->|Yes| CheckChanged{Data Changed?}

    CheckChanged -->|Yes| UpdateEarning[UPDATE earnings]
    CheckChanged -->|No| SkipEarning[Skip - No changes]

    InsertEarning --> Increment[Increment inserted count]
    UpdateEarning --> Increment[Increment updated count]
    SkipEarning --> Increment[Increment skipped count]

    Increment --> ProcessLoop

    ProcessLoop -->|No| UpdateJob[Update Sync Job<br/>status: 'completed'<br/>records_inserted, execution_time]

    UpdateJob --> UpdateConnection[Update Connection<br/>last_sync_at: now<br/>last_sync_status: 'success']

    UpdateConnection --> ScheduleNext[Schedule Next Sync<br/>in sync_frequency_minutes]

    ScheduleNext --> EndSuccess([End: Success])

    style Start fill:#e1f5ff
    style EndSuccess fill:#c8e6c9
    style EndError fill:#ffcdd2
    style CreateJob fill:#fff9c4
    style InsertEarning fill:#f3e5f5
    style UpdateEarning fill:#f3e5f5
```

---

## Database Entity Relationship Diagram

```mermaid
erDiagram
    users ||--o{ user_platform_connections : "has"
    users ||--o{ earnings : "owns"
    users ||--o{ sync_jobs : "triggers"
    users ||--o{ audit_logs : "performs"

    platforms ||--o{ user_platform_connections : "connected via"
    platforms ||--|| platform_integration_configs : "configured by"
    platforms ||--o{ earnings : "source of"

    user_platform_connections ||--o{ earnings : "generates"
    user_platform_connections ||--o{ sync_jobs : "syncs via"

    users {
        int id PK
        string email UK
        string username UK
        string password_hash
        string first_name
        string last_name
        string timezone
        string currency_preference
        boolean is_active
        boolean email_verified
        timestamp created_at
        timestamp updated_at
        timestamp last_login_at
    }

    platforms {
        int id PK
        string platform_code UK
        string platform_name
        string integration_type
        boolean is_active
        boolean requires_oauth
        string base_url
        string documentation_url
        string icon_url
        timestamp created_at
        timestamp updated_at
    }

    user_platform_connections {
        int id PK
        int user_id FK
        int platform_id FK
        string platform_user_id
        text api_key
        text api_secret
        text oauth_token
        text oauth_refresh_token
        timestamp oauth_expires_at
        text session_cookies
        string login_url
        string dashboard_url
        jsonb scraping_config
        boolean is_active
        timestamp last_sync_at
        string last_sync_status
        text last_sync_error
        int sync_frequency_minutes
        timestamp created_at
        timestamp updated_at
    }

    earnings {
        int id PK
        int user_id FK
        int platform_connection_id FK
        int platform_id FK
        string external_transaction_id
        string transaction_type
        string transaction_category
        decimal amount
        string currency
        decimal amount_usd
        decimal platform_fee
        string platform_fee_currency
        decimal net_amount
        timestamp transaction_date
        timestamp posted_date
        timestamp payout_date
        text description
        jsonb payer_info
        jsonb content_info
        jsonb raw_data
        jsonb metadata
        string data_source
        timestamp scraped_at
        boolean is_verified
        boolean is_deleted
        timestamp created_at
        timestamp updated_at
    }

    platform_integration_configs {
        int id PK
        int platform_id FK
        string api_base_url
        jsonb api_endpoints
        string api_auth_method
        int api_rate_limit
        int api_rate_limit_window
        jsonb scraping_selectors
        int scraping_wait_time
        jsonb scraping_pagination_config
        jsonb field_mappings
        jsonb transaction_type_mappings
        int session_duration_hours
        int keepalive_interval_minutes
        timestamp created_at
        timestamp updated_at
    }

    sync_jobs {
        int id PK
        int user_id FK
        int platform_connection_id FK
        string job_type
        string status
        timestamp started_at
        timestamp completed_at
        int execution_time_ms
        int records_fetched
        int records_inserted
        int records_updated
        int records_skipped
        text error_message
        text error_stack
        int retry_count
        int max_retries
        jsonb job_config
        timestamp created_at
    }

    audit_logs {
        int id PK
        int user_id FK
        string action
        string entity_type
        int entity_id
        jsonb old_values
        jsonb new_values
        string ip_address
        text user_agent
        timestamp created_at
    }
```

---

## Platform Integration Class Diagram

```mermaid
classDiagram
    class IPlatformIntegration {
        <<interface>>
        +platformCode: string
        +integrationType: 'api' | 'scraping'
        +validateConnection(connection)* Promise~boolean~
        +fetchEarnings(connection, options)* Promise~StandardizedTransaction[]~
        +getRecommendedSyncFrequency()* number
        +checkConnectionHealth(connection)* Promise~boolean~
    }

    class APIIntegration {
        <<abstract>>
        #config: PlatformIntegrationConfig
        #httpClient: AxiosInstance
        #createHttpClient() AxiosInstance
        #makeAuthenticatedRequest(connection, endpoint, options) Promise~any~
        #mapToStandardTransaction(rawTransaction)* StandardizedTransaction
    }

    class ScrapingIntegration {
        <<abstract>>
        #config: PlatformIntegrationConfig
        #browserManager: BrowserSessionManager
        #scrape(connection, page) Promise~any[]~
        #mapToStandardTransaction(scrapedData)* StandardizedTransaction
        #isLoginPage(page) Promise~boolean~
        #filterByDateRange(transactions, options) StandardizedTransaction[]
    }

    class OnlyFansIntegration {
        +platformCode: "onlyfans"
        +validateConnection(connection) Promise~boolean~
        +fetchEarnings(connection, options) Promise~StandardizedTransaction[]~
        +getRecommendedSyncFrequency() number
        +checkConnectionHealth(connection) Promise~boolean~
        -mapTransactionType(ofType) string
        -mapTransactionCategory(ofType) string
    }

    class YouTubeIntegration {
        +platformCode: "youtube"
        +validateConnection(connection) Promise~boolean~
        +fetchEarnings(connection, options) Promise~StandardizedTransaction[]~
        +getRecommendedSyncFrequency() number
        +checkConnectionHealth(connection) Promise~boolean~
    }

    class FacebookScrapingIntegration {
        +platformCode: "facebook"
        +validateConnection(connection) Promise~boolean~
        +fetchEarnings(connection, options) Promise~StandardizedTransaction[]~
        +getRecommendedSyncFrequency() number
        +checkConnectionHealth(connection) Promise~boolean~
        -getDefaultSelectors() object
    }

    class TikTokScrapingIntegration {
        +platformCode: "tiktok"
        +validateConnection(connection) Promise~boolean~
        +fetchEarnings(connection, options) Promise~StandardizedTransaction[]~
        +getRecommendedSyncFrequency() number
        +checkConnectionHealth(connection) Promise~boolean~
        -getDefaultSelectors() object
    }

    class PlatformIntegrationRegistry {
        -integrations: Map~string, IPlatformIntegration~
        +register(integration) void
        +get(platformCode) IPlatformIntegration
        +getAllPlatforms() string[]
    }

    class StandardizedTransaction {
        +externalTransactionId: string | null
        +transactionType: string
        +transactionCategory: string
        +amount: number
        +currency: string
        +platformFee: number
        +netAmount: number
        +transactionDate: Date
        +description: string
        +payerInfo: object
        +contentInfo: object
        +rawData: any
        +metadata: object
    }

    IPlatformIntegration <|.. APIIntegration : implements
    IPlatformIntegration <|.. ScrapingIntegration : implements

    APIIntegration <|-- OnlyFansIntegration : extends
    APIIntegration <|-- YouTubeIntegration : extends

    ScrapingIntegration <|-- FacebookScrapingIntegration : extends
    ScrapingIntegration <|-- TikTokScrapingIntegration : extends

    PlatformIntegrationRegistry o-- IPlatformIntegration : contains

    IPlatformIntegration ..> StandardizedTransaction : returns
```

---

## Notes

All diagrams are written in Mermaid syntax and can be:

1. **Viewed on GitHub** - GitHub natively renders Mermaid diagrams in Markdown files
2. **Viewed on GitLab** - GitLab also supports Mermaid diagrams
3. **Edited in VS Code** - Install the "Markdown Preview Mermaid Support" extension
4. **Rendered online** - Use https://mermaid.live/ to view and edit
5. **Exported as images** - Use Mermaid CLI or online tools to export as PNG/SVG

To edit these diagrams:
1. Copy the diagram code
2. Paste into https://mermaid.live/
3. Make changes
4. Copy back to this file
