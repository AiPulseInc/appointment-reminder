# User Stories - Appointment Reminder System

## Epic 1: User Authentication

### US-1.1: Account Registration
**As a** business owner
**I want to** create an account for my organization
**So that** I can start managing appointments and sending reminders

**Acceptance Criteria:**
- User can register with email, password, and organization name
- Password must meet security requirements (min 8 characters)
- Email validation is performed
- User receives confirmation after successful registration
- Duplicate emails are rejected

### US-1.2: User Login
**As a** registered user
**I want to** log into my account
**So that** I can access my appointment management dashboard

**Acceptance Criteria:**
- User can log in with email and password
- Invalid credentials show clear error message
- Successful login redirects to dashboard
- Session persists across page refreshes

### US-1.3: Password Reset
**As a** user who forgot their password
**I want to** reset my password
**So that** I can regain access to my account

**Acceptance Criteria:**
- User can request password reset via email
- Reset link is sent to registered email
- Link expires after 24 hours
- User can set new password via reset link

---

## Epic 2: Customer Management

### US-2.1: Add Customer
**As a** business owner
**I want to** add customer contact information
**So that** I can schedule appointments for them

**Acceptance Criteria:**
- User can add customer with name and phone number
- Phone number validation ensures correct format
- Email field is optional
- System prevents duplicate phone numbers
- Success message confirms customer creation

### US-2.2: View Customer List
**As a** business owner
**I want to** see all my customers
**So that** I can quickly access their information

**Acceptance Criteria:**
- Customer list displays name and phone number
- List is paginated (20 per page)
- List is sorted alphabetically by name
- Total customer count is displayed

### US-2.3: Search Customers
**As a** business owner
**I want to** search for customers by name or phone
**So that** I can quickly find a specific customer

**Acceptance Criteria:**
- Search works for partial name matches
- Search works for partial phone number matches
- Results update as user types
- Clear indication when no results found

### US-2.4: Edit Customer
**As a** business owner
**I want to** update customer information
**So that** I can keep contact details current

**Acceptance Criteria:**
- User can edit customer name, phone, and email
- Changes are saved immediately
- Validation prevents invalid phone formats
- Success message confirms update

### US-2.5: Delete Customer
**As a** business owner
**I want to** remove customers I no longer serve
**So that** my customer list stays relevant

**Acceptance Criteria:**
- Confirmation prompt before deletion
- Customer and their appointments are deleted
- Cannot be undone (warning message)
- Success message after deletion

---

## Epic 3: Appointment Management

### US-3.1: Create Appointment
**As a** business owner
**I want to** schedule appointments for customers
**So that** they receive timely reminders

**Acceptance Criteria:**
- User selects customer from dropdown
- User selects date and time
- User can add appointment description/notes
- Cannot schedule appointments in the past
- Reminder is enabled by default
- Success message confirms creation

### US-3.2: View Upcoming Appointments
**As a** business owner
**I want to** see all upcoming appointments
**So that** I know my schedule

**Acceptance Criteria:**
- List shows appointments sorted by date/time
- Shows customer name, date, time, and status
- Today's appointments are highlighted
- Past appointments are not shown by default
- Can filter by date range

### US-3.3: Edit Appointment
**As a** business owner
**I want to** modify appointment details
**So that** I can accommodate schedule changes

**Acceptance Criteria:**
- User can change date, time, customer, and description
- Validation prevents past dates
- Reminder schedule updates automatically
- Success message confirms changes

### US-3.4: Cancel Appointment
**As a** business owner
**I want to** cancel appointments
**So that** customers don't receive unnecessary reminders

**Acceptance Criteria:**
- User can mark appointment as cancelled
- Cancelled appointments don't trigger reminders
- Cancelled appointments remain in history
- Status clearly shows "Cancelled"

### US-3.5: Mark Appointment Complete
**As a** business owner
**I want to** mark appointments as completed
**So that** I can track which appointments happened

**Acceptance Criteria:**
- User can mark appointment as completed
- Completed appointments don't trigger reminders
- Status clearly shows "Completed"
- Completed appointments appear in history

---

## Epic 4: Reminder System

### US-4.1: Configure Default Reminder Time
**As a** business owner
**I want to** set when reminders are sent by default
**So that** customers receive timely notifications

**Acceptance Criteria:**
- User can set hours before appointment (e.g., 24 hours)
- Setting applies to all new appointments
- Existing appointments are not affected
- Setting is saved and persists

### US-4.2: Customize Reminder Message
**As a** business owner
**I want to** customize the reminder message template
**So that** messages reflect my business communication style

**Acceptance Criteria:**
- User can edit message template in settings
- Template supports variables (customer name, date, time, business name)
- Preview shows example of final message
- Changes apply to future reminders only

### US-4.3: Automatic Reminder Sending
**As a** business owner
**I want** reminders to be sent automatically
**So that** I don't have to manually notify customers

**Acceptance Criteria:**
- System checks for due reminders every 5 minutes
- Reminders are sent at configured time before appointment
- Sent reminders are marked as "sent"
- Failed reminders are marked as "failed"
- System retries failed reminders (2 attempts)

### US-4.4: View Reminder Status
**As a** business owner
**I want to** see which reminders were sent successfully
**So that** I know customers were notified

**Acceptance Criteria:**
- Appointment view shows reminder status (pending/sent/failed)
- Shows timestamp of when reminder was sent
- Failed reminders show error reason
- Can manually resend failed reminders

---

## Epic 5: Dashboard & Overview

### US-5.1: Dashboard Overview
**As a** business owner
**I want to** see key information when I log in
**So that** I quickly understand my schedule

**Acceptance Criteria:**
- Shows today's appointments (upcoming)
- Shows tomorrow's appointments
- Displays count of total appointments this week
- Shows count of reminders sent today
- Quick action button to create new appointment

### US-5.2: Recent Activity Log
**As a** business owner
**I want to** see recent system activity
**So that** I can track what happened

**Acceptance Criteria:**
- Shows last 10 activities (appointments created, reminders sent, etc.)
- Each entry has timestamp
- Activities are in reverse chronological order
- Clear, human-readable descriptions

---

## Epic 6: Settings & Configuration

### US-6.1: Configure SMSAPI Integration
**As a** business owner
**I want to** connect my SMSAPI account
**So that** SMS reminders can be sent

**Acceptance Criteria:**
- User can enter SMSAPI OAuth2 Client ID
- User can enter SMSAPI OAuth2 Client Secret
- User completes OAuth2 authorization flow
- User can configure sender name
- Connection is tested and validated (send test SMS)
- Access and refresh tokens are stored securely
- Invalid credentials show error message
- Token refresh happens automatically when expired

### US-6.2: Organization Profile
**As a** business owner
**I want to** set my business information
**So that** it appears in reminder messages

**Acceptance Criteria:**
- User can set business name
- User can set business phone number
- User can set timezone
- Information is used in reminder templates
- Changes are saved immediately

### US-6.3: Account Settings
**As a** user
**I want to** manage my account settings
**So that** I can update my profile

**Acceptance Criteria:**
- User can change email address
- User can change password
- User can update organization name
- Email change requires verification
- Password change requires current password
