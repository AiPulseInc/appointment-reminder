# Project: Appointment Reminder System

## Project Overview

This project is a **public internet SaaS application** designed to help businesses manage customer appointments and send automated SMS reminders. The core functionality revolves around a Node.js backend that handles appointment management, user authentication, and scheduling of reminders, which are then sent via the SMSAPI service. The frontend is a React application that provides the user interface for managing customers, appointments, and settings.

The project is currently in the planning phase, with extensive documentation outlining the architecture, features, and development roadmap.

**Key Technologies:**

*   **Backend:**
    *   Runtime: Node.js v18+
    *   Framework: Express.js
    *   Database: PostgreSQL
    *   ORM: Prisma
    *   Job Queue: Bull + Redis
    *   Authentication: JWT with HttpOnly cookies
    *   SMS Service: SMSAPI (smsapi.pl) with OAuth2
*   **Frontend:**
    *   Framework: React with Vite
    *   Styling: Tailwind CSS
    *   Routing: React Router
*   **Deployment:**
    *   Backend: Railway.app
    *   Frontend: Vercel

**Architecture:**

The system is designed as a traditional backend API that serves a single-page application (SPA) frontend. A key architectural component is the use of a background job queue (Bull/Redis) to handle the scheduling and sending of SMS reminders, ensuring that the main application remains responsive. Security is a major consideration, with a detailed plan for using HttpOnly cookies for authentication to mitigate XSS risks.

## Building and Running

**TODO:** The project is not yet implemented. The following are the planned steps to build and run the project locally.

### Prerequisites

*   Node.js v18+
*   PostgreSQL 15+
*   Redis
*   An SMSAPI account

### Backend Setup

1.  Navigate to the `backend` directory: `cd backend`
2.  Install dependencies: `npm install`
3.  Create a `.env` file from `.env.example` and fill in the required variables (database URL, Redis URL, JWT secret, SMSAPI credentials).
4.  Run database migrations: `npx prisma migrate dev`
5.  Start the development server: `npm run dev`

The backend server will run on the port specified in the `.env` file (default: 3000).

### Frontend Setup

1.  Navigate to the `frontend` directory: `cd frontend`
2.  Install dependencies: `npm install`
3.  Create a `.env.local` file from `.env.example` and set `VITE_API_URL` to the backend server's address.
4.  Start the development server: `npm run dev`

The frontend development server will run on the default Vite port (usually 5173).

## Development Conventions

### Security

*   **Authentication:** The project mandates the use of **HttpOnly cookies** for storing JWTs to prevent XSS attacks. `localStorage` is explicitly forbidden for token storage.
*   **API Security:** All API endpoints must be protected with authentication middleware. Rate limiting should be applied to sensitive endpoints like login. Helmet.js should be used for security headers.
*   **CORS:** CORS must be configured to only allow requests from the specific frontend domain, with credentials enabled.
*   **Data:** Sensitive data, such as SMSAPI tokens, should be encrypted in the database. All secrets must be stored in environment variables and never committed to version control.

### Code Style

*   The project has a planned structure with separate `backend` and `frontend` directories.
*   The backend will be organized into `controllers`, `services`, `middleware`, `routes`, and `models`.
*   The frontend will use a component-based architecture with pages, components, services, and context for state management.

### Testing

*   **MVP:** The initial development phase will rely on manual testing of API endpoints (using Postman or similar tools) and user flows in the browser.
*   **Post-MVP:** The plan is to introduce automated testing, including Jest for backend unit tests and React Testing Library for the frontend.

### Git Workflow

*   Use feature branches for all new development.
*   Commit messages should be clear and follow conventional commit standards (e.g., `feat:`, `fix:`, `docs:`).
*   Pull requests should be used to merge changes into the main branch.

## Progress Tracking

The `PROGRESS.md` file is used to track the project's progress against the `development-plan.md`. It is structured as a checklist, with each phase of the development plan broken down into tasks and a corresponding set of tests. All tests for a given phase must pass before development on the next phase begins.
