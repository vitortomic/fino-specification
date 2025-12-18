# Fino Earnings Aggregator - Architectural Specification

## Overview

This repository contains the complete architectural specification for **Fino**, a multi-platform earnings aggregation application designed for content creators. This specification was created as part of startup funding requirements and will serve as the blueprint for building out the full production application.

## What's Included

This specification package contains:

1. **[ARCHITECTURE.md](./ARCHITECTURE.md)** - Complete architectural specification (200+ pages)
   - System architecture diagrams
   - Database schema design
   - User flow documentation
   - Platform integration architecture
   - Scheduled jobs & synchronization
   - Security & authentication
   - Technology stack
   - Deployment architecture

2. **[DIAGRAMS.md](./DIAGRAMS.md)** - Visual Mermaid diagrams
   - System architecture diagram
   - User registration flow
   - API platform connection flow
   - Web scraping platform connection flow
   - Session expiration handling
   - Earnings sync job flow
   - Database ERD
   - Platform integration class diagram

3. **[database/schema.sql](./database/schema.sql)** - Production-ready database schema
   - Complete PostgreSQL schema
   - All tables, indexes, and constraints
   - Triggers and functions
   - Seed data for platforms
   - Utility functions and views

## Quick Links

### Core Concepts

- **Unified Earnings Table**: A single `earnings` table stores ALL transaction types from ALL platforms with a standardized schema
- **Dual Integration Strategy**: API-based where available (OnlyFans, YouTube), web scraping where not (Facebook, TikTok)
- **Automated Synchronization**: Scheduled jobs pull earnings data periodically
- **Session Management**: Automated maintenance of authenticated sessions for web scraping platforms

### Key User Flows

1. **Registration** → User creates account → Gets JWT token → Access to dashboard
2. **API Platform Connection** → User provides platform ID/API key → Immediate sync → Scheduled recurring syncs
3. **Web Scraping Platform Connection** → User logs in via browser → Session saved → Immediate scrape → Scheduled recurring scrapes + keep-alive jobs

### Database Design Highlights

**7 Core Tables:**
- `users` - User accounts
- `platforms` - Master list of supported platforms
- `user_platform_connections` - Links users to platforms (stores encrypted credentials/cookies)
- `earnings` - **THE CORE TABLE** - All transactions from all platforms
- `platform_integration_configs` - Platform-specific integration configuration
- `sync_jobs` - Tracks all synchronization jobs
- `audit_logs` - Comprehensive audit trail

**Key Features:**
- Encrypted storage of API keys and session cookies
- JSONB columns for flexible platform-specific data
- Comprehensive indexing for analytics performance
- Soft delete support
- Automatic timestamp updates

### Platform Integration Architecture

All platform integrations implement a common interface:

```typescript
interface IPlatformIntegration {
  platformCode: string;
  integrationType: 'api' | 'scraping';
  validateConnection(): Promise<boolean>;
  fetchEarnings(): Promise<StandardizedTransaction[]>;
  getRecommendedSyncFrequency(): number;
  checkConnectionHealth(): Promise<boolean>;
}
```

**API Integrations** extend `APIIntegration` base class:
- OnlyFans, YouTube, Patreon, Twitch

**Scraping Integrations** extend `ScrapingIntegration` base class:
- Facebook Creator Studio, TikTok Creator Fund, Instagram, Spotify for Artists

Each integration maps platform-specific data to a standardized transaction format.

## Transaction Type Taxonomy

We've defined a standard taxonomy for consistency across platforms:

**Revenue Types:**
- `subscription`, `tip`, `paid_message`, `paid_post`, `ad_revenue`, `merchandise`, `gift`, `super_chat`, `sponsorship`, `affiliate`, etc.

**Expense Types:**
- `platform_fee`, `chargeback`, `refund`, `tax_withholding`, `payout_fee`

**Payout Types:**
- `payout_pending`, `payout_completed`, `payout_failed`

## Technology Stack

### Backend
- **Runtime**: Node.js 18+ with TypeScript 5+
- **Framework**: Express.js
- **Database**: PostgreSQL 15+ (primary), Redis 7+ (cache/queue)
- **Job Queue**: Bull (Redis-backed)
- **Web Scraping**: Puppeteer
- **Authentication**: JWT with bcrypt

### Frontend
- **Web**: React 18+ with TypeScript, Vite build tool
- **Mobile**: React Native 0.72+
- **State Management**: Zustand
- **Charts**: Recharts / react-native-chart-kit

### DevOps
- **Containerization**: Docker + Docker Compose
- **Hosting**: AWS/GCP/DigitalOcean
- **Monitoring**: Prometheus + Grafana (planned)

## Scheduled Jobs Architecture

Three main job types:

1. **Earnings Sync Jobs** (`earnings-sync`)
   - Triggered: Scheduled (every 60 min default), Manual, Initial
   - Fetches earnings from platform (API or scraping)
   - Maps to standardized format
   - Upserts into earnings table
   - Handles pagination and retries

2. **Session Keep-Alive Jobs** (`session-keepalive`)
   - Triggered: Scheduled (every 15 min default)
   - Only for web scraping connections
   - Refreshes session cookies
   - Detects session expiration
   - Notifies user if re-authentication needed

3. **Data Validation Jobs**
   - Currency conversion updates
   - Duplicate detection
   - Data quality checks

## Security Considerations

- **Encryption**: AES-256-GCM for API keys and session cookies
- **Authentication**: JWT with 15-min access tokens, 30-day refresh tokens
- **Rate Limiting**: Per-user and per-endpoint limits
- **Input Validation**: Schema validation with Joi/Zod
- **HTTPS/TLS**: Required for all API communication
- **Audit Logging**: Comprehensive audit trail in database

## Getting Started (Future Implementation)

This is currently a specification document. To implement:

1. **Database Setup**
   ```bash
   createdb fino_earnings
   psql fino_earnings < database/schema.sql
   ```

2. **Backend Setup**
   ```bash
   npm install
   cp .env.example .env
   # Configure environment variables
   npm run dev
   ```

3. **Frontend Setup**
   ```bash
   cd client
   npm install
   npm run dev
   ```

## Platform Integration Checklist

When adding a new platform integration:

**For API Integrations:**
- [ ] Define API endpoints and authentication method
- [ ] Document rate limits
- [ ] Create integration class extending `APIIntegration`
- [ ] Implement `mapToStandardTransaction()` method
- [ ] Add field mappings to `platform_integration_configs`
- [ ] Add entry to `platforms` table
- [ ] Test with mock data
- [ ] Test with real API

**For Web Scraping Integrations:**
- [ ] Document login URL and dashboard URL
- [ ] Identify CSS selectors for earnings data
- [ ] Document pagination strategy
- [ ] Create integration class extending `ScrapingIntegration`
- [ ] Implement `mapToStandardTransaction()` method
- [ ] Add scraping config to `platform_integration_configs`
- [ ] Add entry to `platforms` table
- [ ] Test login flow
- [ ] Test scraping with real account
- [ ] Test session keep-alive
- [ ] Test session expiration detection

## Use Cases Covered

1. **User Registration & Authentication**
   - Email/password registration
   - JWT-based authentication
   - Email verification (planned)
   - 2FA (planned)

2. **Platform Connection**
   - API-based connection (provide user ID/API key)
   - Web scraping connection (manual login)
   - Connection validation
   - Disconnection

3. **Earnings Synchronization**
   - Initial sync (all historical data)
   - Scheduled recurring syncs
   - Manual sync on-demand
   - Incremental updates (only new transactions)
   - Duplicate detection

4. **Session Management**
   - Cookie extraction and storage
   - Session validation
   - Automatic session refresh
   - Expiration detection and notification

5. **Analytics & Reporting**
   - Total earnings across all platforms
   - Earnings by platform
   - Earnings by transaction type
   - Time-series analysis
   - Currency normalization (USD)

6. **Error Handling & Monitoring**
   - Retry logic for failed syncs
   - User notifications for errors
   - Comprehensive logging
   - Sync job status tracking

## Scalability Considerations

- **Horizontal scaling**: Stateless API servers
- **Database scaling**: Read replicas for analytics
- **Job queue scaling**: Independent worker processes
- **Caching**: Redis for sessions and aggregations
- **CDN**: Static asset delivery

## Future Enhancements

- Advanced analytics (forecasting, anomaly detection)
- Tax features (document generation, quarterly estimates)
- Multi-user support (team accounts, agencies)
- Public API for third-party integrations
- Webhooks for real-time updates
- Mobile features (push notifications, biometric auth)

## Document Metadata

- **Version**: 1.0
- **Date**: 2025-12-18
- **Status**: Draft for Review
- **Purpose**: Startup funding requirement & implementation blueprint
- **Next Steps**: Stakeholder review → Implementation planning

## Notes for Developers

- The current codebase is a proof-of-concept and should be rebuilt according to this spec
- The `earnings` table is the heart of the system - all other tables support it
- Each platform integration is independent - add new platforms without touching existing code
- The specification is designed to be implementation-agnostic where possible
- Security is paramount - never log credentials, always encrypt sensitive data
- Think in terms of standardization - normalize platform differences into our schema

## Contact & Contributions

This specification is designed to be comprehensive yet flexible. As you implement:
- Document any deviations from the spec with reasoning
- Update the spec if you discover better approaches
- Keep the diagrams in sync with implementation changes
- Maintain backward compatibility in the database schema

## License

[To be determined based on startup requirements]

---

**For detailed information, see:**
- [Full Architecture Document](./ARCHITECTURE.md)
- [Visual Diagrams](./DIAGRAMS.md)
- [Database Schema](./database/schema.sql)
