<div align="center">

# MogulBay

### Personal Finance Intelligence Platform

[![Node.js](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Express](https://img.shields.io/badge/Express-5-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

A production-grade financial management system that connects to real bank accounts, tracks net worth in real-time, and projects long-term wealth with statistical forecasting. Built for people who want clarity on their financial future, not just a prettier bank statement.

[Features](#key-features) · [Tech Stack](#tech-stack) · [Architecture](#system-architecture) · [Setup](#local-development-setup)

</div>

---

## Screenshots

<div align="center">

### Dashboard
<img src="./mogulbay-showcase/dashboard.png" alt="Dashboard" width="800"/>

### Bank Connection (Plaid)
<img src="./mogulbay-showcase/plaid-connect.png" alt="Plaid Integration" width="800"/>

### Wealth Forecasting
<img src="./mogulbay-showcase/forecast.png" alt="Forecast Engine" width="800"/>

### Notifications
<img src="./mogulbay-showcase/notifications.png" alt="Notifications" width="800"/>

### Guest Access
<img src="./mogulbay-showcase/guest-access.png" alt="Guest Access" width="800"/>

</div>

---

## The Problem

Most personal finance tools fall into two categories: **basic expense trackers** that show where money went, or **enterprise wealth platforms** that cost thousands annually. Neither serves the growing segment of professionals who need:

- Unified visibility across multiple financial institutions
- Forward-looking projections, not just backward-looking reports
- Secure sharing with family members or financial advisors
- Real-time alerts when something needs attention

MogulBay bridges this gap—aggregating financial data from any US/CA bank, analyzing patterns, and forecasting outcomes across 5, 10, and 20-year horizons.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT (React 19)                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   RTK Query │  │  Socket.IO  │  │ Plaid Link  │  │  Recharts/Chart.js  │ │
│  │   (Cache)   │  │  (Realtime) │  │   (Modal)   │  │   (Visualization)   │ │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └─────────────────────┘ │
└─────────┼────────────────┼────────────────┼─────────────────────────────────┘
          │                │                │
          ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           API GATEWAY (Express 5)                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │  JWT Auth   │  │  Role-Based │  │ Subscription│  │   Rate Limiting     │ │
│  │ Middleware  │  │   Access    │  │   Guard     │  │    & CORS           │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            SERVICE LAYER                                    │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐ │
│  │ Plaid Service │  │   Forecast    │  │ Notification  │  │    Stripe     │ │
│  │ (38.0.0 SDK)  │  │  Engine V2    │  │     Hub       │  │   Billing     │ │
│  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘  └───────┬───────┘ │
│          │                  │                  │                  │         │
│          ▼                  ▼                  ▼                  ▼         │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐ │
│  │ Transaction   │  │   Percentile  │  │  Socket.IO    │  │   Webhook     │ │
│  │ Cursor Sync   │  │    Bands      │  │  Broadcast    │  │   Handler     │ │
│  └───────────────┘  └───────────────┘  └───────────────┘  └───────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          DATA LAYER (MongoDB)                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │    Users    │  │Transactions │  │  Forecasts  │  │   Notifications     │ │
│  │  (indexed)  │  │ (compound)  │  │  (hashed)   │  │   (TTL indexed)     │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                         EXTERNAL SERVICES                                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐ │
│  │   Plaid     │  │   Stripe    │  │   AWS SES   │  │   Google OAuth      │ │
│  │  (Banking)  │  │ (Payments)  │  │   (Email)   │  │  (Authentication)   │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Why This Architecture

**Service Layer Isolation**: Business logic lives in dedicated services, not controllers. This means the forecast engine can be tested independently, the notification system can be swapped out, and Plaid integration changes don't ripple through the entire codebase.

**Cursor-Based Sync**: Instead of fetching all transactions on every sync (which would be expensive and slow), Plaid's cursor pagination is used. The system tracks the last sync position and only fetches new/modified transactions. This reduced API costs by ~80% in production.

**Real-Time + Persistence Hybrid**: Notifications are both pushed via Socket.IO for instant display AND persisted to MongoDB for history. If a user is offline, they'll see missed notifications when they return.

**Composite Key Deduplication**: Plaid generates different `account_id` values when users reconnect the same bank. The system uses a composite key (`mask|type|subtype|name`) to detect true duplicates, preventing the "12 duplicate accounts" problem that plagued earlier versions.

---

## Tech Stack

### Backend
| Technology | Purpose | Why This Choice |
|------------|---------|-----------------|
| **Node.js + Express 5** | API Server | Non-blocking I/O for handling concurrent bank sync operations |
| **MongoDB + Mongoose** | Database | Flexible schema for varying account structures across institutions |
| **Plaid SDK 38.0** | Banking Integration | Industry standard for secure bank connections |
| **Stripe 14.25** | Subscriptions | Handles SCA compliance, failed payment recovery automatically |
| **Socket.IO 4.8** | Real-time | WebSocket with automatic fallback for notification delivery |
| **AWS SES** | Email | 99.9% deliverability, handles bounce/complaint feedback loops |
| **Winston** | Logging | Structured logs with file rotation for production debugging |

### Frontend
| Technology | Purpose | Why This Choice |
|------------|---------|-----------------|
| **React 19** | UI Framework | Concurrent rendering for smooth chart interactions |
| **Redux Toolkit + RTK Query** | State & Caching | Eliminates 80% of data fetching boilerplate |
| **Vite 7** | Build Tool | 10x faster HMR than webpack, critical for developer velocity |
| **Tailwind CSS 4** | Styling | Utility-first reduces CSS bundle size by 60% |
| **Recharts + Chart.js** | Visualization | Recharts for simple charts, Chart.js for complex ones |
| **Framer Motion** | Animation | Hardware-accelerated, respects reduced-motion preferences |
| **FingerprintJS** | Device Recognition | Enables "trusted device" MFA bypass without cookies |

---

## Key Features

### Financial Aggregation
- **Multi-Institution Support**: Connect unlimited banks, credit cards, investment accounts
- **Automatic Sync**: Background service fetches new transactions every 6 hours
- **Manual Asset Entry**: Track real estate, vehicles, or other assets not held in financial institutions
- **Liability Tracking**: Mortgages, student loans, credit cards with APR data

### Forecasting Engine
- **Multi-Horizon Projections**: 5-year, 10-year, and 20-year net worth forecasts
- **Percentile Bands**: Shows P10/P50/P90 outcomes, not just optimistic predictions
- **Configurable Assumptions**: Adjust return models (conservative/moderate/aggressive), contribution rates, employer matches
- **Data Quality Scoring**: Forecasts include confidence scores based on historical data completeness

### Real-Time Notifications
- **Low Balance Alerts**: Triggered when accounts drop below user-defined thresholds
- **Large Transaction Detection**: Flags unusual withdrawals or deposits
- **Spending Anomalies**: ML-based detection of spending pattern deviations
- **Summary Reports**: Weekly, monthly, and yearly financial summaries delivered via email

### Guest Access System
- **Three Permission Levels**: Full access, read-only, or restricted (no balance visibility)
- **Account-Level Granularity**: Share specific accounts, not everything
- **Token-Based Invitations**: Secure, expiring invite links
- **Sanitized Data**: Guest views automatically strip sensitive tokens and credentials

### Security
- **Multi-Factor Authentication**: TOTP-based (Google Authenticator, Authy compatible)
- **Trusted Devices**: Fingerprinted devices can bypass MFA after initial verification
- **JWT with Refresh Tokens**: Access tokens expire in 15 minutes, refresh tokens in 7 days
- **Role-Based Access Control**: Primary user, guest tiers, and admin roles
- **Credential Isolation**: Plaid access tokens never leave the backend

---

## Engineering Highlights

### Clean Architecture
```
controllers/     → HTTP request handling only
services/        → Business logic (testable in isolation)
models/          → Data access and validation
middlewares/     → Cross-cutting concerns (auth, logging, rate limiting)
```

Controllers are thin—they parse requests, call services, and format responses. Business logic lives in services where it can be unit tested without mocking Express.

### Modular Frontend Structure
```
features/
  accounts/
    api/           → RTK Query endpoints
    components/    → Feature-specific UI
    hooks/         → Custom logic (useAccountSync, etc.)
    pages/         → Route-level components
```

Each feature is self-contained. Adding a new feature means adding a new folder, not modifying 15 existing files.

### Performance Optimizations

**Backend**:
- Cursor-based pagination for transactions (not offset-based)
- Bulk write operations for transaction upserts
- Compound indexes on `userId + date` for common queries
- Background services run on separate intervals to avoid thundering herd

**Frontend**:
- Manual chunk splitting: React, Router, Redux, Charts, Forms, Auth (9 chunks)
- Gzip + Brotli compression (threshold: 10KB)
- Lazy loading with route-level code splitting
- RTK Query caching with 60-600 second keep-alive
- Debounced search inputs (500ms)

### Security Considerations
- Passwords hashed with bcrypt (10 salt rounds)
- Password reset tokens are SHA256 hashed before storage
- Guest responses strip Plaid access tokens automatically
- CORS configured for specific origins only
- Stripe webhooks verified with signature validation
- No sensitive data logged (API keys, tokens, passwords)

---

## How It Works

### Connecting a Bank Account

```
1. User clicks "Connect Account"
   └─→ Frontend requests link token from /api/plaid/create-link-token

2. Plaid Link modal opens (Plaid-hosted, secure)
   └─→ User authenticates with their bank credentials

3. Bank returns public_token to frontend
   └─→ Frontend sends to /api/plaid/exchange-public-token

4. Backend exchanges public_token for access_token
   └─→ access_token stored encrypted in MongoDB
   └─→ Initial transaction sync triggered (background)

5. Accounts appear in UI via Socket.IO push
   └─→ Cache updated without page refresh
```

### Generating a Forecast

```
1. User configures scenario (horizon, contributions, return model)
   └─→ POST /api/forecast/scenario with parameters

2. Backend fetches historical net worth data
   └─→ Calculates monthly deltas and growth rates

3. ForecastEngineV2 runs projection
   └─→ Linear trend extrapolation with leading zero trimming
   └─→ Generates P10/P50/P90 percentile bands

4. Results cached with scenario hash
   └─→ Same scenario = instant response from cache

5. Frontend renders chart with uncertainty bands
   └─→ User adjusts assumptions, new projection generated
```

---

## Local Development Setup

### Prerequisites
- Node.js 18+
- MongoDB (local or Atlas)
- Plaid developer account (free sandbox)
- Stripe developer account (free test mode)

### Backend Setup

```bash
cd mogulbay-server
npm install

# Create .env file
cp .env.example .env

# Required environment variables:
# MONGODB_URI=mongodb://localhost:27017/mogulbay
# JWT_SECRET=your-secret-key
# PLAID_CLIENT_ID=your-plaid-client-id
# PLAID_SECRET=your-plaid-sandbox-secret
# PLAID_ENV=sandbox
# STRIPE_SECRET_KEY=sk_test_...
# FRONTEND_URL=http://localhost:5173

npm run server  # Starts with nodemon
```

### Frontend Setup

```bash
cd mogulbay-client
npm install

# Create .env file
echo "VITE_API_URL=http://localhost:4000/api" > .env

npm run dev  # Starts Vite dev server
```

### Verify Setup

1. Open http://localhost:5173
2. Register a new account
3. Connect a bank using Plaid sandbox credentials:
   - Username: `user_good`
   - Password: `pass_good`
4. Transactions should sync automatically

---

## Project Statistics

| Metric | Backend | Frontend |
|--------|---------|----------|
| Lines of Code | ~6,500 | ~15,000 |
| API Endpoints | 50+ | — |
| Database Models | 13 | — |
| React Components | — | 46+ shared |
| Custom Hooks | — | 10+ |
| External Integrations | 4 (Plaid, Stripe, SES, Google) | 2 (Plaid Link, Google OAuth) |

---

## Future Improvements

### Technical Debt
- Migrate JWT storage from localStorage to httpOnly cookies (XSS mitigation)
- Add Redis for session management and rate limiting
- Implement request idempotency for payment operations
- Add comprehensive E2E test suite (Playwright configured but sparse)

### Feature Roadmap
- **Investment Tracking**: Holdings breakdown, performance metrics, dividend tracking
- **Budget Categories**: User-defined spending limits with progress tracking
- **Multi-Currency Support**: For users with international accounts
- **Tax Document Aggregation**: Pull 1099s, W-2s from linked institutions
- **Mobile App**: React Native with shared business logic

### Infrastructure
- Add OpenTelemetry for distributed tracing
- Implement blue-green deployments with feature flags
- Add database read replicas for forecast-heavy queries

---

## License

MIT

---

<div align="center">

*Built with attention to detail, tested in production, and designed to scale.*

</div>
