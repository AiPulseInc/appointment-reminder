# MVP Functions - Appointment Reminder System

## Core Functions for Minimum Viable Product

### 1. User Authentication & Authorization
- User registration (business/organization signup)
- Login/logout functionality
- Password reset
- Basic role management (admin per organization)

### 2. Customer Management
- Add customer with contact details (name, phone number)
- View list of customers
- Edit customer information
- Delete customer
- Search customers by name or phone

### 3. Appointment Management
- Create new appointment (customer, date, time, description)
- View upcoming appointments (list/calendar view)
- Edit appointment details
- Cancel/delete appointment
- Mark appointment as completed

### 4. Reminder Settings
- Configure multiple reminder times per appointment (e.g., 1 week, 3 days, 1 day, 3 hours before)
- Set default reminder schedule (organization-wide)
- Enable/disable individual reminders per appointment
- Customize reminder message template
- View which reminders have been sent for each appointment

### 5. SMS Notification System
- Integrate SMSAPI (smsapi.pl) for SMS delivery via OAuth2
- Automated reminder sending based on scheduled time
- Queue system for pending reminders
- Basic delivery status tracking (sent/failed)
- Support for Polish and international phone numbers

### 6. Dashboard
- View today's appointments
- View upcoming appointments
- Quick statistics (total appointments, reminders sent today)
- Recent activity log

### 7. Basic Settings
- Organization profile (business name, phone number)
- SMSAPI configuration (OAuth2 client credentials, sender name)
- Timezone settings
- Default reminder schedule (which reminder times to use: 1 week, 3 days, 1 day, 3 hours)
- Reminder message template (with variable support: customer name, date, time, business name)

## Technical Requirements

### Backend
- RESTful API endpoints for all CRUD operations
- Authentication middleware (JWT tokens)
- Database models (Users, Customers, Appointments, Reminders, ReminderSettings)
- Background job scheduler for reminder processing
- SMSAPI integration service with OAuth2 token management

### Frontend
- Login/registration pages
- Dashboard with appointment overview
- Customer management interface
- Appointment creation/editing forms
- Settings page
- Responsive design (mobile-friendly)

### Database Schema (Simplified)
- **Users**: id, email, password_hash, organization_name, smsapi_client_id, smsapi_client_secret, smsapi_access_token, smsapi_refresh_token, smsapi_token_expires_at, created_at
- **Customers**: id, user_id, name, phone_number, email (optional), created_at
- **Appointments**: id, user_id, customer_id, appointment_date, appointment_time, description, status, created_at
- **Reminders**: id, appointment_id, scheduled_send_time, sent_at, status, message_text, reminder_type (1_week, 3_days, 1_day, 3_hours), smsapi_message_id
- **ReminderSettings**: id, user_id, reminder_intervals (JSON: hours before appointment), default_message_template, sender_name

**Note**:
- Each appointment can have multiple reminder records (one for each configured reminder time)
- SMSAPI OAuth2 tokens are stored per user for API authentication
- smsapi_message_id is used for delivery status tracking

## Out of Scope for MVP
- Email notifications
- Calendar integration (Google, Outlook)
- Recurring appointments
- Multi-user organizations with role permissions
- SMS two-way communication
- Payment processing
- Mobile apps
- Advanced analytics
