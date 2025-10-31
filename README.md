# Appointment Reminder System

A **public internet SaaS application** for businesses to manage appointments and automatically send SMS reminders to customers via SMSAPI.

**Repository**: [github.com/AiPulseInc/appointment-reminder](https://github.com/AiPulseInc/appointment-reminder)

**Current Status**: 📋 Planning Phase Complete → Ready for Development

**⚠️ IMPORTANT**: This is a public internet-facing application requiring production-grade security from day one.

---

## Overview

The Appointment Reminder System helps businesses (doctors' offices, service providers, personal use) manage customer appointments and send automated SMS reminders through SMSAPI (smsapi.pl).

### Key Features (MVP)

- ✅ User authentication (register, login, password reset)
- ✅ Customer management (CRUD with search and pagination)
- ✅ Appointment scheduling and management
- ✅ **Multiple SMS reminders per appointment** (1 week, 3 days, 1 day, 3 hours before)
- ✅ Automated reminder sending via SMSAPI OAuth2
- ✅ Dashboard with today's/upcoming appointments overview
- ✅ Configurable reminder templates and intervals
- ✅ Delivery status tracking (pending/sent/failed)
- ✅ Settings for SMSAPI configuration and sender names

---

## Tech Stack

### Backend
- **Runtime**: Node.js v18+
- **Framework**: Express.js
- **Database**: PostgreSQL (Railway in production)
- **ORM**: Prisma
- **Authentication**: JWT with **HttpOnly cookies** (NOT localStorage)
- **Job Queue**: Bull + Redis
- **SMS Service**: SMSAPI (smsapi.pl) with OAuth2
- **Validation**: Joi
- **HTTP Client**: Axios
- **Security**: Helmet.js, express-rate-limit, bcryptjs, cookie-parser, CORS

### Frontend
- **Framework**: React with Vite
- **Routing**: React Router
- **Styling**: Tailwind CSS
- **Forms**: React Hook Form
- **HTTP Client**: Axios (with `withCredentials: true`)
- **Date Handling**: date-fns
- **Notifications**: React Hot Toast
- **Security**: HttpOnly cookies, protected routes, auto-logout

### Deployment & Infrastructure
- **Backend Hosting**: Railway.app (PostgreSQL + Redis + Node.js)
- **Frontend Hosting**: Vercel (React + Vite with CDN)
- **SSL/TLS**: Automatic via Railway and Vercel
- **Monitoring**: Railway logs, optional Sentry for errors
- **Version Control**: Git + GitHub

---

## Architecture Decision

After comprehensive evaluation, we chose:
- ✅ **Traditional Backend API** (Node.js + Express + PostgreSQL)
- ❌ ~~n8n Workflow Automation~~

**Rationale**: Better scalability, full control over business logic, industry-standard practices, easier testing/maintenance, better for healthcare compliance (HIPAA in future), more developer hiring options.

See [architecture-decision.md](./architecture-decision.md) for detailed comparison.

---

## Documentation

### 🔐 Security & Deployment (READ FIRST)

- **[deployment-architecture.md](./deployment-architecture.md)** - **Railway deployment guide, security configuration, monitoring**
- **[authentication-security.md](./authentication-security.md)** - **HttpOnly cookie implementation with complete code examples**

### 📋 Planning Documents

- **[mvp-functions.md](./mvp-functions.md)** - Complete MVP feature list and database schema
- **[user-stories.md](./user-stories.md)** - 23 user stories across 6 epics with acceptance criteria
- **[development-plan.md](./development-plan.md)** - 8-week development roadmap with detailed tasks
- **[architecture-decision.md](./architecture-decision.md)** - Architecture comparison and decision rationale
- **[future-features.md](./future-features.md)** - Post-MVP roadmap and feature ideas

### 📱 API Documentation

- **[smsapi-api.md](./smsapi-api.md)** - Complete SMSAPI API documentation
- **[SMSAPI.postman_collection.json](./SMSAPI.postman_collection.json)** - Postman collection for SMSAPI endpoints

### 📝 Session Tracking

- **[SESSION_LOG.md](./SESSION_LOG.md)** - Session history and progress tracking
- **[NEXT_SESSION.md](./NEXT_SESSION.md)** - Immediate next steps and Phase 0 guide

### 🤖 Project Context

- **[CLAUDE.md](./CLAUDE.md)** - Project overview and guidance for Claude Code

### 📈 Project Tracking

- **[PROGRESS.md](./PROGRESS.md)** - Detailed checklist for tracking development progress against the plan.
- **[GEMINI.md](./GEMINI.md)** - AI-readable project context and conventions for the Gemini agent.

---

## Project Structure (Planned)

```
appointment-reminder/
├── backend/              # Express API server (to be created)
│   ├── src/
│   │   ├── config/      # Configuration files
│   │   ├── controllers/ # Route controllers
│   │   ├── middleware/  # Auth, error handling
│   │   ├── models/      # Prisma models
│   │   ├── routes/      # API routes
│   │   ├── services/    # Business logic (SMSAPI, reminders)
│   │   ├── utils/       # Helper functions
│   │   ├── jobs/        # Bull queue processors
│   │   └── index.js     # Entry point
│   ├── prisma/
│   │   └── schema.prisma
│   ├── .env.example
│   └── package.json
│
├── frontend/            # React application (to be created)
│   ├── src/
│   │   ├── components/  # Reusable components
│   │   ├── pages/       # Page components
│   │   ├── context/     # React Context (auth, etc.)
│   │   ├── hooks/       # Custom hooks
│   │   ├── services/    # API calls
│   │   ├── utils/       # Helper functions
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env.example
│   └── package.json
│
├── docs/                # Planning documentation (current location)
│   ├── mvp-functions.md
│   ├── user-stories.md
│   ├── development-plan.md
│   ├── architecture-decision.md
│   ├── future-features.md
│   ├── smsapi-api.md
│   ├── SESSION_LOG.md
│   └── NEXT_SESSION.md
│
├── CLAUDE.md           # Project guidance
├── README.md           # This file
├── .gitignore
└── SMSAPI.postman_collection.json
```

---

## Database Schema

### Core Models

1. **Users** - Business owners with authentication and SMSAPI OAuth2 tokens
2. **Customers** - End users who receive appointment reminders
3. **Appointments** - Scheduled appointments with date/time
4. **Reminders** - SMS reminder records (multiple per appointment)
5. **ReminderSettings** - Organization-wide reminder configuration

See [mvp-functions.md](./mvp-functions.md) for complete schema details.

---

## Development Timeline

**Estimated**: 8 weeks part-time (15-20 hours/week) OR 3-4 weeks full-time

### Phases

- **Phase 0** (Week 1): Project setup and initialization
- **Phase 1** (Week 2-3): Backend API foundation
- **Phase 2** (Week 4): Reminder system and SMSAPI integration
- **Phase 3** (Week 5): Frontend authentication and layout
- **Phase 4** (Week 6): Customer and appointment UI
- **Phase 5** (Week 7): Dashboard and settings
- **Phase 6** (Week 8): Testing, polish, and deployment

See [development-plan.md](./development-plan.md) for detailed breakdown.

---

## Getting Started

### Prerequisites

- Node.js v18 or higher
- PostgreSQL 15+ (local, Docker, or cloud)
- Redis (for Bull queue)
- SMSAPI account at [smsapi.pl](https://smsapi.pl)
- OAuth2 application created in SMSAPI panel

### Next Steps

🚀 **You are here**: Planning complete, ready to start Phase 0

**Immediate actions**:
1. Review [NEXT_SESSION.md](./NEXT_SESSION.md) for detailed Phase 0 guide
2. Initialize Git repository
3. Create project folder structure
4. Initialize backend and frontend projects
5. Set up PostgreSQL and Redis
6. Configure environment variables

See [NEXT_SESSION.md](./NEXT_SESSION.md) for step-by-step instructions.

---

## SMSAPI Integration

This project uses **SMSAPI** (smsapi.pl) for SMS delivery.

### Key Requirements

- OAuth 2.0 authentication (access token + refresh token)
- Verified sender names in SMSAPI panel
- Token refresh mechanism (before expiry)
- Delivery status tracking via callbacks
- Support for Polish and international phone numbers

### Resources

- **API Documentation**: See [smsapi-api.md](./smsapi-api.md)
- **Postman Collection**: [SMSAPI.postman_collection.json](./SMSAPI.postman_collection.json)
- **Official Docs**: [https://www.smsapi.pl/docs/](https://www.smsapi.pl/docs/)

---

## Reminder System Design

### Multiple Reminders Per Appointment

Each appointment generates **4 separate reminder records**:
- 📅 **1 week before** (168 hours)
- 📅 **3 days before** (72 hours)
- 📅 **1 day before** (24 hours)
- 📅 **3 hours before**

### Processing Flow

1. **Appointment Created** → Generate 4 reminder records with calculated send times
2. **Cron Job** (every 5 minutes) → Find reminders due to be sent
3. **Queue Jobs** → Add each reminder to Bull queue
4. **Job Processor** → Check/refresh SMSAPI token → Send SMS → Update status
5. **Delivery Tracking** → Receive SMSAPI callbacks → Update delivery status

---

## Environment Variables

### Backend (.env)

```env
# Server
PORT=3000
NODE_ENV=development

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/appointment_reminder

# JWT
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=7d

# Redis
REDIS_URL=redis://localhost:6379

# SMSAPI OAuth2
SMSAPI_CLIENT_ID=your_client_id
SMSAPI_CLIENT_SECRET=your_client_secret
SMSAPI_REDIRECT_URI=http://localhost:3000/api/auth/smsapi/callback
SMSAPI_API_URL=https://api.smsapi.pl
```

### Frontend (.env.local)

```env
VITE_API_URL=http://localhost:3000/api
```

See `.env.example` files in backend/ and frontend/ (to be created in Phase 0).

---

## Features Out of Scope for MVP

The following features are **not included in MVP** but planned for future releases:

- Email notifications
- Calendar integration (Google, Outlook)
- Recurring appointments
- Multi-user organizations with roles
- Two-way SMS communication
- Payment processing
- Mobile apps
- Advanced analytics

See [future-features.md](./future-features.md) for post-MVP roadmap.

---

## Security Considerations

**⚠️ CRITICAL**: As a public internet SaaS application, security is MANDATORY from day one.

### Authentication & Session Management
- ✅ **HttpOnly cookies** for JWT (NEVER localStorage - XSS vulnerability)
- ✅ **Secure flag** on cookies (HTTPS only)
- ✅ **SameSite=Strict** flag (CSRF protection)
- ✅ **bcrypt** for password hashing (12 rounds minimum)
- ✅ **JWT expiration** (24 hours recommended)

### API Security
- ✅ **Rate limiting** on auth endpoints (5 attempts per 15 minutes)
- ✅ **Helmet.js** for security headers
- ✅ **CORS** with specific origin (not wildcard *)
- ✅ **Input validation** on all endpoints
- ✅ **Error handling** without leaking sensitive info

### Infrastructure Security
- ✅ **Environment variables** for all secrets (never commit .env)
- ✅ **Encrypt SMSAPI OAuth2 tokens** in database
- ✅ **HTTPS everywhere** (automatic via Railway/Vercel)
- ✅ **Database not publicly accessible** (Railway private network)

**See [authentication-security.md](./authentication-security.md) for complete implementation guide.**

---

## Contributing

This is currently a planning/development project. Once MVP is complete, contribution guidelines will be added.

---

## License

To be determined

---

## Project Status

| Phase | Status | Progress |
|-------|--------|----------|
| Planning | ✅ Complete | 100% |
| Phase 0: Setup | ⏳ Next | 0% |
| Phase 1: Backend | ⏸️ Pending | 0% |
| Phase 2: Reminders | ⏸️ Pending | 0% |
| Phase 3: Frontend Auth | ⏸️ Pending | 0% |
| Phase 4: UI Components | ⏸️ Pending | 0% |
| Phase 5: Dashboard | ⏸️ Pending | 0% |
| Phase 6: Testing | ⏸️ Pending | 0% |

---

## Support & Resources

- **Planning Documentation**: See `/docs/` folder
- **SMSAPI Documentation**: [smsapi-api.md](./smsapi-api.md)
- **Development Plan**: [development-plan.md](./development-plan.md)
- **Next Steps**: [NEXT_SESSION.md](./NEXT_SESSION.md)

---

## Quick Links

**🔐 Security & Deployment (Start Here)**:
- 🚀 [Railway Deployment Guide](./deployment-architecture.md)
- 🔒 [Authentication Security](./authentication-security.md)

**📋 Planning & Development**:
- 📋 [MVP Features List](./mvp-functions.md)
- 📖 [User Stories](./user-stories.md)
- 🗓️ [Development Plan](./development-plan.md)
- 🏗️ [Architecture Decision](./architecture-decision.md)
- 🚀 [Future Features](./future-features.md)

**📱 API & Testing**:
- 📱 [SMSAPI Documentation](./smsapi-api.md)
- 🧪 [Postman Collection](./SMSAPI.postman_collection.json)

**📝 Session Tracking**:
- ⏭️ [Next Session Guide](./NEXT_SESSION.md)
- 📝 [Session Log](./SESSION_LOG.md)

---

**Last Updated**: October 31, 2025
**Current Phase**: Planning Complete ✅
**Next Milestone**: Phase 0 - Project Setup

Ready to build! 🚀
