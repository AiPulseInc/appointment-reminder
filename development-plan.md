# Development Plan - Appointment Reminder System MVP

## Recommended Technology Stack

**⚠️ CRITICAL: This is a PUBLIC internet SaaS application - security is mandatory.**

### Backend
- **Runtime**: Node.js (v18+)
- **Framework**: Express.js
- **Database**: PostgreSQL (Railway in production)
- **ORM**: Prisma
- **Authentication**: JWT with **HttpOnly cookies** (NEVER localStorage)
- **Job Queue**: Bull (Redis-based) for reminder scheduling
- **SMS Service**: SMSAPI (smsapi.pl) with OAuth2
- **Validation**: Joi or Zod
- **HTTP Client**: Axios (for SMSAPI integration)
- **Security**: Helmet.js, express-rate-limit, bcryptjs, cookie-parser, CORS

### Frontend
- **Framework**: React with Vite
- **Routing**: React Router
- **State Management**: React Context API or Zustand
- **HTTP Client**: Axios (with `withCredentials: true`)
- **UI Components**: Tailwind CSS + Headless UI or shadcn/ui
- **Forms**: React Hook Form
- **Date/Time**: date-fns or Day.js
- **Security**: HttpOnly cookies, protected routes, auto-logout

### Deployment & Infrastructure
- **Backend Hosting**: Railway.app (PostgreSQL + Redis + Node.js)
- **Frontend Hosting**: Vercel (React + Vite with CDN)
- **SSL/TLS**: Automatic via Railway and Vercel
- **CDN**: Cloudflare (optional, for additional DDoS protection)
- **Environment Variables**: Railway encrypted secrets, Vercel encrypted variables
- **Monitoring**: Railway logs + (optional) Sentry for error tracking

### DevOps & Tools
- **Version Control**: Git
- **Environment Variables**: dotenv (local), Railway/Vercel (production)
- **API Testing**: Postman or Thunder Client
- **Database Migrations**: Prisma Migrate
- **Deployment**: Railway CLI, Vercel CLI

---

## Development Phases

### Phase 0: Project Setup (Week 1)
**Goal**: Set up development environment and project structure

**⚠️ IMPORTANT: Read `authentication-security.md` and `deployment-architecture.md` before starting.**

#### Tasks:
1. Initialize Git repository
2. Set up project folder structure
   ```
   appointment-reminder/
   ├── backend/          # Express API (Railway)
   ├── frontend/         # React app (Vercel)
   └── docs/            # Planning docs
   ```
3. Initialize Node.js backend project
   - Create package.json
   - Install core dependencies (express, prisma, axios, bull, joi)
   - **Install security dependencies**: helmet, cookie-parser, express-rate-limit, bcryptjs, cors
   - Set up ESLint and Prettier (optional)
4. Initialize React frontend project
   - Create Vite + React app
   - Install dependencies (react-router, axios, tailwind, react-hook-form, date-fns)
5. Set up PostgreSQL database
   - **Local development**: Install PostgreSQL locally or use Docker
   - **Production**: Will use Railway (auto-provisioned)
   - Create development database
6. Set up Redis
   - **Local development**: Install Redis locally or use Docker
   - **Production**: Will use Railway (auto-provisioned)
7. Create `.env.example` files for both frontend and backend
   - **Backend .env variables**:
     - `DATABASE_URL` - PostgreSQL connection string
     - `REDIS_URL` - Redis connection for Bull queue
     - `JWT_SECRET` - Secret for JWT token signing (256-bit in production)
     - `JWT_EXPIRES_IN` - Token expiration (24h recommended)
     - `FRONTEND_URL` - Frontend URL for CORS configuration
     - `SMSAPI_CLIENT_ID` - OAuth2 client ID from SMSAPI
     - `SMSAPI_CLIENT_SECRET` - OAuth2 client secret from SMSAPI
     - `SMSAPI_REDIRECT_URI` - OAuth2 redirect URI
     - `PORT` - Server port (default 3000)
     - `NODE_ENV` - Environment (development/production)
     - `RATE_LIMIT_WINDOW_MS` - Rate limit window (900000 = 15 minutes)
     - `RATE_LIMIT_MAX_REQUESTS` - Max requests per window (5 for auth)
   - **Frontend .env variables**:
     - `VITE_API_URL` - Backend API URL
8. Write initial README.md with setup instructions
9. **Optional**: Create Railway account and install Railway CLI (for production deployment)

**Deliverables**:
- Clean project structure
- Running development servers (backend + frontend)
- Database connection established
- Redis connection established
- All security dependencies installed

---

### Phase 1: Backend Foundation (Week 2-3)

#### 1.1 Database Schema & Models
**Tasks:**
- Design database schema
- Create Prisma schema file
- Define models:
  - User (id, email, passwordHash, organizationName, smsapiClientId, smsapiClientSecret, smsapiAccessToken, smsapiRefreshToken, smsapiTokenExpiresAt, createdAt, updatedAt)
  - Customer (id, userId, name, phoneNumber, email, createdAt, updatedAt)
  - Appointment (id, userId, customerId, appointmentDate, appointmentTime, description, status, createdAt, updatedAt)
  - Reminder (id, appointmentId, scheduledSendTime, sentAt, status, messageText, reminderType, smsapiMessageId, createdAt, updatedAt)
  - ReminderSettings (id, userId, reminderIntervals, defaultMessageTemplate, senderName, createdAt, updatedAt)
- Run migrations
- Seed database with test data

#### 1.2 Authentication System
**⚠️ CRITICAL: Read `authentication-security.md` before implementing this section.**

**Tasks:**
- Create User registration endpoint (POST /api/auth/register)
  - Hash password with bcrypt (12 rounds)
  - Generate JWT token
  - **Set HttpOnly cookie** (NOT localStorage)
  - Return user info (never return password hash)
- Create User login endpoint (POST /api/auth/login)
  - Verify credentials
  - Generate JWT token
  - **Set HttpOnly cookie with security flags** (httpOnly, secure, sameSite=strict)
  - Rate limiting: 5 attempts per 15 minutes
- Create User logout endpoint (POST /api/auth/logout)
  - Clear HttpOnly cookie (maxAge=0)
- Implement JWT token generation (using JWT_SECRET from env)
- Create authentication middleware
  - **Read token from cookies** (NOT Authorization header)
  - Verify JWT token
  - Attach user to request object
- Configure CORS with credentials support
  - Set `origin` to FRONTEND_URL (not wildcard *)
  - Set `credentials: true`
- Install and configure cookie-parser middleware
- Implement rate limiting on auth endpoints
- Add Helmet.js for security headers
- Add input validation (Joi or Zod)

**Test**:
- Use Postman/cURL to register, login (verify Set-Cookie header)
- Verify cookie is HttpOnly in browser DevTools
- Test protected routes send cookie automatically
- Test logout clears cookie
- Test rate limiting (6 failed logins should be blocked)

#### 1.3 Customer Management API
**Tasks:**
- Create CRUD endpoints:
  - POST /api/customers - Create customer
  - GET /api/customers - List customers (with pagination and search)
  - GET /api/customers/:id - Get single customer
  - PUT /api/customers/:id - Update customer
  - DELETE /api/customers/:id - Delete customer
- Add authentication middleware to all routes
- Add input validation
- Add phone number formatting utility

**Test**: Create, read, update, delete customers via API

#### 1.4 Appointment Management API
**Tasks:**
- Create CRUD endpoints:
  - POST /api/appointments - Create appointment
  - GET /api/appointments - List appointments (with filters: date range, status)
  - GET /api/appointments/:id - Get single appointment
  - PUT /api/appointments/:id - Update appointment
  - PATCH /api/appointments/:id/status - Update status (complete, cancel)
  - DELETE /api/appointments/:id - Delete appointment
- Add validation (no past dates, customer exists, etc.)
- Add timezone handling

**Test**: Manage appointments via API

**Deliverables**:
- Fully functional REST API
- API documentation (can be manual or Swagger)
- Postman collection for testing

---

### Phase 2: Reminder System (Week 4)

#### 2.1 SMSAPI Integration
**Tasks:**
- Create SMSAPI service wrapper with OAuth2 client
- Implement OAuth2 token management (get token, refresh token, store in database)
- Implement SMS sending function
- Add error handling and logging
- Create endpoint to test SMS sending (POST /api/test/sms)
- Store SMSAPI credentials in environment variables
- Implement sender name management

**Test**: Successfully send test SMS via SMSAPI

#### 2.2 Reminder Scheduling System
**Tasks:**
- Set up Redis (for Bull queue)
- Install and configure Bull
- Create reminder queue
- Create job processor for sending reminders
- Implement logic to calculate when reminders should be sent
- Create background job that:
  1. Finds appointments needing reminders
  2. Creates reminder records
  3. Adds jobs to queue
- Set up cron job to run every 5 minutes

**Test**: Create appointment, verify reminder is queued and sent

#### 2.3 Reminder Management
**Tasks:**
- Create endpoints:
  - GET /api/reminders - List reminders (with filters)
  - GET /api/appointments/:id/reminders - Get reminders for appointment
  - POST /api/reminders/:id/resend - Manually resend failed reminder
- Update reminder status after sending (sent/failed)
- Store SMSAPI message ID for delivery tracking
- Handle SMSAPI token refresh when expired

**Test**: View reminder status, resend failed reminders

**Deliverables**:
- Working reminder automation system
- SMS messages being sent at correct times

---

### Phase 3: Frontend Foundation (Week 5)

#### 3.1 Authentication UI
**⚠️ CRITICAL: DO NOT use localStorage for JWT tokens.**

**Tasks:**
- Create layout components (Header, Footer, Container)
- Create Login page
- Create Registration page
- Create Forgot Password page (optional for MVP)
- Implement form validation (React Hook Form)
- Connect to backend API
  - **Configure Axios with `withCredentials: true`** (sends cookies automatically)
  - **DO NOT store JWT in localStorage** - cookies handled automatically
- Create Auth Context Provider
  - Store user state (not token)
  - Provide login, logout, register functions
  - Check authentication via `/api/auth/me` endpoint
- Create protected route wrapper
  - Check if user is authenticated
  - Redirect to login if not authenticated
- Implement auto-logout on 401 responses
  - Add Axios response interceptor
  - Clear user state and redirect to login

**Test**:
- User can register (check cookie in DevTools)
- User can login (check Set-Cookie header in Network tab)
- User stays logged in on page refresh
- Logout clears cookie and redirects to login
- Protected routes require authentication

#### 3.2 Dashboard Layout
**Tasks:**
- Create dashboard layout (sidebar navigation)
- Create navigation menu (Dashboard, Appointments, Customers, Settings)
- Create logout functionality
- Add loading states
- Add error handling and toast notifications

**Test**: Navigate between pages, logout works

**Deliverables**:
- Complete authentication flow
- Basic app navigation

---

### Phase 4: Customer & Appointment UI (Week 6)

#### 4.1 Customer Management UI
**Tasks:**
- Create Customer List page
  - Display customers in table
  - Add search functionality
  - Add pagination
- Create Add Customer modal/form
- Create Edit Customer modal/form
- Add delete confirmation dialog
- Connect all to backend API
- Add loading and error states

**Test**: Complete customer CRUD operations through UI

#### 4.2 Appointment Management UI
**Tasks:**
- Create Appointment List page
  - Display appointments in table/calendar view
  - Add filters (date range, status)
  - Show customer name, date, time, status
- Create Add Appointment form
  - Customer selection dropdown
  - Date and time pickers
  - Description textarea
- Create Edit Appointment form
- Add status update buttons (Complete, Cancel)
- Add delete confirmation
- Connect all to backend API

**Test**: Complete appointment CRUD operations through UI

**Deliverables**:
- Fully functional customer and appointment management

---

### Phase 5: Dashboard & Settings (Week 7)

#### 5.1 Dashboard Overview
**Tasks:**
- Create dashboard widgets:
  - Today's appointments widget
  - Tomorrow's appointments widget
  - This week's statistics (total appointments, reminders sent)
  - Recent activity feed
- Create quick action button (+ New Appointment)
- Fetch data from backend API
- Add auto-refresh every 60 seconds

**Test**: Dashboard displays correct data

#### 5.2 Settings Pages
**Tasks:**
- Create Settings layout (tabs: Profile, SMSAPI, Reminders)
- Create Organization Profile tab
  - Edit business name
  - Edit phone number
  - Select timezone
- Create SMSAPI Configuration tab
  - Input for OAuth2 Client ID
  - Input for OAuth2 Client Secret
  - OAuth2 authorization flow
  - Sender name configuration
  - Test connection button (send test SMS)
- Create Reminder Settings tab
  - Configure multiple reminder intervals (1 week, 3 days, 1 day, 3 hours)
  - Edit reminder message template
  - Message preview with variable substitution
- Connect all to backend API
- Create backend endpoints for settings (GET/PUT /api/settings)

**Test**: Save and update all settings, complete OAuth2 flow

**Deliverables**:
- Complete MVP functionality
- All user stories implemented

---

### Phase 6: Testing & Polish (Week 8)

#### 6.1 Testing
**Tasks:**
- Manual testing of all user flows
- Test reminder system with real appointments
- Cross-browser testing (Chrome, Firefox, Safari)
- Mobile responsive testing
- Fix any bugs found
- Add form validation error messages
- Improve loading states and feedback

#### 6.2 Documentation
**Tasks:**
- Write deployment guide
- Document environment variables needed
- Create user guide (how to use the system)
- Add code comments where needed
- Update README with:
  - Features list
  - Setup instructions
  - Screenshots

#### 6.3 Deployment to Railway & Vercel
**⚠️ IMPORTANT: Read `deployment-architecture.md` for complete deployment guide.**

**Railway Backend Deployment:**
- Create Railway account (already have one)
- Install Railway CLI: `npm install -g @railway/cli`
- Create new Railway project
- Add PostgreSQL database (auto-provisioned)
- Add Redis (auto-provisioned)
- Configure environment variables:
  - JWT_SECRET (generate strong 256-bit secret)
  - FRONTEND_URL (Vercel URL)
  - SMSAPI credentials
  - All other production variables
- Deploy backend: `railway up`
- Run database migrations: `railway run npx prisma migrate deploy`
- Verify health check endpoint accessible
- Configure custom domain (optional)

**Vercel Frontend Deployment:**
- Create Vercel account
- Install Vercel CLI: `npm install -g vercel`
- Link project: `vercel link`
- Configure environment variables:
  - VITE_API_URL (Railway backend URL)
- Deploy: `vercel --prod`
- Verify frontend accessible
- Configure custom domain (optional)

**Post-Deployment:**
- Update CORS in backend with Vercel URL
- Test full authentication flow (register, login, logout)
- Test creating appointments and reminders
- Verify SMS sending works
- Monitor Railway logs for errors
- Set up error tracking (Sentry - optional)

**Deliverables**:
- Backend deployed on Railway with PostgreSQL + Redis
- Frontend deployed on Vercel with CDN
- All environment variables configured
- HTTPS enabled (automatic)
- Complete documentation
- Production-ready MVP

---

## Timeline Summary

| Phase | Duration | Key Deliverable |
|-------|----------|-----------------|
| Phase 0: Project Setup | Week 1 | Development environment ready |
| Phase 1: Backend Foundation | Week 2-3 | REST API complete |
| Phase 2: Reminder System | Week 4 | Automated SMS reminders working |
| Phase 3: Frontend Foundation | Week 5 | Auth and navigation complete |
| Phase 4: Customer & Appointment UI | Week 6 | Core UI complete |
| Phase 5: Dashboard & Settings | Week 7 | Full MVP functionality |
| Phase 6: Testing & Polish | Week 8 | Production deployment |

**Total Estimated Time**: 8 weeks (2 months) for a single developer working part-time (15-20 hours/week)
**Full-time Development**: 3-4 weeks

---

## Development Best Practices

### Code Organization
- Use consistent naming conventions
- Keep components small and focused
- Separate business logic from UI logic
- Use environment variables for all config
- Never commit sensitive data (.env in .gitignore)

### Git Workflow
- Create feature branches for each task
- Commit frequently with clear messages
- Use conventional commits (feat:, fix:, docs:, etc.)
- Merge to main only when feature is complete

### Testing Approach (MVP)
- Manual testing for MVP (automated tests post-MVP)
- Test each API endpoint as you build it
- Test each UI component as you build it
- Keep a testing checklist

### Security Considerations (PUBLIC INTERNET APPLICATION)

**⚠️ CRITICAL - These are MANDATORY, not optional:**

**Authentication & Session Management:**
- ✅ **HttpOnly cookies for JWT** (NEVER localStorage - XSS vulnerability)
- ✅ **Secure flag on cookies** (HTTPS only)
- ✅ **SameSite=Strict flag** (CSRF protection)
- ✅ **bcrypt for passwords** (12 rounds minimum)
- ✅ **JWT expiration** (24 hours recommended)
- ✅ **Cookie-parser middleware** installed and configured

**API Security:**
- ✅ **Rate limiting** on auth endpoints (5 attempts per 15 minutes)
- ✅ **Helmet.js** for security headers (CSP, HSTS, etc.)
- ✅ **CORS** with specific origin (FRONTEND_URL, not wildcard *)
- ✅ **Input validation** on all endpoints (Joi or Zod)
- ✅ **Error handling** without leaking sensitive info

**Data Security:**
- ✅ **Environment variables** for all secrets (never commit .env)
- ✅ **Encrypt SMSAPI OAuth2 tokens** in database
- ✅ **Strong JWT_SECRET** (256-bit minimum)
- ✅ **HTTPS everywhere** (Railway and Vercel provide automatic SSL)

**Frontend Security:**
- ✅ **withCredentials: true** in Axios (sends cookies)
- ✅ **No localStorage** for tokens
- ✅ **Protected routes** requiring authentication
- ✅ **Auto-logout on 401** responses
- ✅ **User-friendly error messages** (no technical details)

**Infrastructure Security:**
- ✅ **Railway encrypted secrets** for environment variables
- ✅ **Vercel encrypted variables** for frontend config
- ✅ **Database not publicly accessible** (Railway private network)
- ✅ **Monitor logs** for suspicious activity

**See `authentication-security.md` and `deployment-architecture.md` for complete implementation details.**

---

## Getting Started

### Immediate Next Steps:
1. Review this plan and adjust based on your timeline
2. Set up development environment (Node.js, PostgreSQL, Git)
3. Start with Phase 0: Project Setup
4. Create a Trello/GitHub Projects board to track tasks
5. Set a realistic timeline based on your availability

### Questions to Answer Before Starting:
- [ ] How many hours per week can you dedicate?
- [ ] Do you have SMSAPI account (or need to create one at smsapi.pl)?
- [ ] Have you created OAuth2 application in SMSAPI panel?
- [ ] Do you have Railway account? (Yes - confirmed)
- [ ] Do you understand this is a PUBLIC internet application requiring production-grade security? (Read `authentication-security.md`)
- [ ] Have you read the security requirements and understand HttpOnly cookies vs localStorage?
- [ ] Do you need help with any specific technology?
