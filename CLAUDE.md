# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an **Appointment Reminder System** - a **public internet SaaS application** for businesses (doctors' offices, personal use, service businesses) to manage appointments and automatically send SMS reminders to customers via SMSAPI (smsapi.pl).

**⚠️ CRITICAL: This is a PUBLIC internet-facing application, NOT a local-only system.**
- Deployed to cloud infrastructure (Railway + Vercel)
- Accessible from public internet without VPN
- Requires production-grade security measures
- Multi-tenant capable (multiple organizations)

**Current Status**: Planning phase complete - ready for Phase 0 (Project Setup). The codebase structure has not been implemented yet. Only planning documentation exists.

**Session Documentation**: See SESSION_LOG.md for session history and NEXT_SESSION.md for immediate next steps.

## Architecture

### Chosen Architecture
**Traditional Backend API** (Node.js/Express + PostgreSQL) deployed to **Railway.app** - see `architecture-decision.md` for detailed comparison with n8n alternative and `deployment-architecture.md` for complete deployment specifications.

### Deployment Architecture

**Production Hosting**:
- **Backend**: Railway.app (Node.js + PostgreSQL + Redis)
- **Frontend**: Vercel (React + Vite)
- **CDN**: Cloudflare (optional, for additional DDoS protection)
- **SSL/TLS**: Automatic via Railway and Vercel

**Development/Testing**:
- Local development: `localhost:3000` (backend), `localhost:5173` (frontend)
- Railway testing environment before production deployment

### Planned Tech Stack

**Backend**:
- Node.js (v18+) + Express.js
- PostgreSQL database with Prisma ORM
- JWT authentication with **HttpOnly cookies** (NOT localStorage)
- Bull queue (Redis) for background job processing
- SMSAPI (smsapi.pl) for SMS delivery via OAuth2
- Axios for HTTP requests to SMSAPI
- **Security**: Helmet.js, express-rate-limit, bcryptjs, cookie-parser, CORS

**Frontend**:
- React + Vite
- React Router for navigation
- Tailwind CSS for styling
- Axios for API calls (with `withCredentials: true`)
- React Hook Form for form handling
- **Security**: HttpOnly cookies, protected routes, auto-logout on token expiry

**Infrastructure**:
- Railway: Backend API, PostgreSQL, Redis
- Vercel: Frontend hosting with CDN
- Railway CLI for deployment management

**Project Structure** (to be created):
```
appointment-reminder/
├── backend/          # Express API server (Railway)
├── frontend/         # React application (Vercel)
└── docs/            # Planning and architecture docs
```

### Core Database Models

As planned in `mvp-functions.md`:
- **Users**: Organizations/businesses with authentication
- **Customers**: End users receiving appointment reminders
- **Appointments**: Scheduled appointments with date/time
- **Reminders**: SMS reminder records with delivery status (multiple per appointment: 1 week, 3 days, 1 day, 3 hours before)
- **ReminderSettings**: Organization-wide default reminder schedule and message templates

### API Structure (Planned)

**Authentication**:
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/forgot-password`
- `POST /api/auth/reset-password`

**Customers**:
- `GET /api/customers` (with pagination and search)
- `POST /api/customers`
- `GET /api/customers/:id`
- `PUT /api/customers/:id`
- `DELETE /api/customers/:id`

**Appointments**:
- `GET /api/appointments` (with date range and status filters)
- `POST /api/appointments`
- `GET /api/appointments/:id`
- `PUT /api/appointments/:id`
- `PATCH /api/appointments/:id/status`
- `DELETE /api/appointments/:id`

**Reminders**:
- `GET /api/reminders`
- `GET /api/appointments/:id/reminders`
- `POST /api/reminders/:id/resend`

**Settings**:
- `GET /api/settings`
- `PUT /api/settings`

### Background Jobs

The reminder system uses Bull queue with Redis:
1. When appointment is created, multiple reminder records are generated (1 week, 3 days, 1 day, 3 hours before)
2. **Cron job** runs every 5 minutes to find reminders due to be sent
3. Jobs are queued for each reminder to be sent
4. Job processor sends SMS via Twilio and updates reminder status
5. Each appointment can have multiple reminders at different intervals

## Development Workflow

### Phase 0: Project Setup (Current Phase)
When beginning implementation:
1. Create `backend/` and `frontend/` directories
2. Initialize Node.js project in backend with Express, Prisma, etc.
3. Initialize React + Vite project in frontend
4. Set up PostgreSQL database (local for development, Railway for production)
5. Set up Redis (local for development, Railway for production)
6. Create `.env.example` files with required variables:
   - Backend: `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `FRONTEND_URL`, `SMSAPI_CLIENT_ID`, `SMSAPI_CLIENT_SECRET`, `SMSAPI_REDIRECT_URI`, `PORT`, `NODE_ENV`
   - Frontend: `VITE_API_URL`

### Git Workflow
- Feature branches for each task
- Conventional commits: `feat:`, `fix:`, `docs:`, etc.
- Merge to main when feature is complete

### Security Requirements (PUBLIC INTERNET APPLICATION)

**⚠️ CRITICAL SECURITY REQUIREMENTS:**

**Backend**:
- ✅ **HttpOnly cookies** for JWT (NEVER use localStorage)
- ✅ **Secure flag** on cookies (HTTPS only)
- ✅ **SameSite=Strict** for CSRF protection
- ✅ **bcrypt** for password hashing (12 rounds minimum)
- ✅ **Rate limiting** on authentication endpoints (5 attempts per 15 minutes)
- ✅ **Helmet.js** for security headers
- ✅ **CORS** configured with specific origin (NOT wildcard *)
- ✅ **Input validation** on all endpoints (Joi or Zod)
- ✅ **Environment variables** for all secrets
- ✅ **Never commit** `.env` files
- ✅ **Error handling** without leaking sensitive information
- ✅ **Cookie-parser** middleware installed

**Frontend**:
- ✅ **withCredentials: true** in Axios configuration
- ✅ **NO localStorage** for tokens
- ✅ **Protected routes** requiring authentication
- ✅ **Auto-logout** on 401 responses
- ✅ **HTTPS only** in production

**See `authentication-security.md` for complete implementation details.**

## Key Planning Documents

**Core Documentation**:
- `README.md` - Project overview and quick start guide
- `CLAUDE.md` - This file - project context for Claude Code
- `SESSION_LOG.md` - Complete session history and progress tracking
- `NEXT_SESSION.md` - Immediate next steps and Phase 0 implementation guide

**Architecture & Deployment**:
- `deployment-architecture.md` - **Railway deployment guide, security config, monitoring**
- `authentication-security.md` - **HttpOnly cookie implementation, complete auth system**
- `architecture-decision.md` - Architecture comparison (n8n vs traditional backend)

**Planning & Requirements**:
- `mvp-functions.md` - Complete list of MVP features and database schema
- `user-stories.md` - User stories organized into 6 epics with acceptance criteria
- `development-plan.md` - 8-week development roadmap with detailed tasks
- `future-features.md` - Post-MVP feature ideas and roadmap

**API Documentation**:
- `smsapi-api.md` - Complete SMSAPI API documentation
- `SMSAPI.postman_collection.json` - Postman collection for SMSAPI testing

**Note**: Once Phase 0 begins, planning docs will be moved to `docs/` folder.

## Development Timeline

Estimated 8 weeks part-time (15-20 hours/week) or 3-4 weeks full-time:
- Week 1: Project setup
- Week 2-3: Backend API (auth, customers, appointments)
- Week 4: Reminder system with Twilio integration
- Week 5: Frontend auth and navigation
- Week 6: Customer & appointment UI
- Week 7: Dashboard and settings
- Week 8: Testing, polish, deployment

## Important Notes

- **Target Users**: Doctors' offices, personal use, service businesses
- **MVP Focus**: Single-user organizations, SMS only (no email), multiple reminders per appointment
- **Out of Scope for MVP**: Recurring appointments, calendar integration, multi-user orgs, two-way SMS
- **SMSAPI Required**: User must have SMSAPI account (smsapi.pl) and OAuth2 application configured
- **OAuth2 Flow**: Implement token management (access token, refresh token, expiry handling)
- **Timezone Handling**: Critical for correct reminder scheduling
- **Sender Name**: SMSAPI requires verified sender names - must be configured in settings

## When Implementing Backend

- Use Prisma migrations for database schema changes
- Test each API endpoint with Postman/Thunder Client as you build
- Use the included SMSAPI.postman_collection.json for SMSAPI testing
- Implement authentication middleware early
- Add phone number formatting/validation utilities (Polish and international formats)
- **SMSAPI Integration**:
  - Implement OAuth2 client for token management
  - Store access_token, refresh_token, and token_expires_at in database
  - Automatically refresh tokens when expired (before sending SMS)
  - Store SMSAPI message ID for delivery tracking
  - Handle SMSAPI errors gracefully (rate limits, invalid sender, etc.)
- When creating appointment, generate multiple reminder records based on user's default settings
- Calculate scheduled_send_time for each reminder type (1 week = 168 hours, 3 days = 72 hours, 1 day = 24 hours, 3 hours = 3 hours before appointment)

## When Implementing Frontend

**⚠️ CRITICAL - Authentication:**
- **NEVER store JWT in localStorage** - use HttpOnly cookies instead
- Configure Axios with `withCredentials: true` to send cookies automatically
- Create protected route wrapper for auth (check authentication via API call)
- Implement auto-logout on 401 responses (token expired)
- No manual token handling - cookies are sent automatically with every request

**UI/UX Requirements:**
- Implement error handling with toast notifications
- Use date-fns or Day.js for date/time handling
- Make UI responsive (mobile-friendly)
- Add loading states for all async operations
- Show user-friendly error messages (no technical details)
- Add form validation with clear error messages

**See `authentication-security.md` for complete frontend implementation code.**
