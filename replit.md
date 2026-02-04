# ZeroRide - Electric Vehicle Rental Platform

## Overview

ZeroRide is an electric scooter rental platform targeting urban India, specifically Maharashtra cities (Pune, Aurangabad, Mumbai, Nagpur). The application allows users to browse available electric vehicles, make weekly rentals at ₹2100/week, and manage their bookings through a modern web interface.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter (lightweight alternative to React Router)
- **State Management**: TanStack React Query for server state
- **UI Components**: shadcn/ui with Radix UI primitives
- **Styling**: Tailwind CSS with custom theme configuration
- **Build Tool**: Vite with hot module replacement

The frontend follows a page-based architecture with shared components:
- Pages: Home, Fleet, VehicleDetails, Profile, MyBookings, ReturnPolicy, TermsConditions, Admin, Login, Register
- Layout components: Navbar with responsive mobile menu
- Feature components: VehicleCard, BookingModal, Hero, LocationTracker
- Custom hooks for data fetching (useVehicles, useBookings, useAuth, useStats)

### Backend Architecture
- **Runtime**: Node.js with Express
- **Language**: TypeScript with ESM modules
- **API Structure**: RESTful endpoints under `/api/*`
- **Build**: esbuild for production bundling with selective dependency bundling

The server uses a layered architecture:
- Routes layer (server/routes.ts): API endpoint definitions
- Storage layer (server/storage.ts): Database operations abstraction
- Database layer (server/db.ts): Drizzle ORM connection

### Data Storage
- **Database**: PostgreSQL
- **ORM**: Drizzle ORM with Zod schema validation
- **Schema Location**: shared/schema.ts for type sharing between client and server
- **Migrations**: Drizzle Kit for schema migrations

Core tables:
- `users`: User accounts with email, mobile, password (bcrypt hashed)
- `sessions`: Session storage for authentication
- `vehicles`: Electric scooter inventory
- `bookings`: Rental reservations with payment tracking

### Authentication
- **Type**: Mobile + Password authentication with OTP verification for registration
- **Password Hashing**: bcrypt with 10 salt rounds
- **Session Storage**: PostgreSQL-backed sessions via connect-pg-simple
- **Location**: server/routes.ts (auth endpoints)

**Password Requirements**:
- Minimum 8 characters
- At least 1 uppercase letter
- At least 1 lowercase letter
- At least 1 number
- At least 1 special character (!@#$%^&*(),.?":{}|<>)

**Auth Flow**:
1. **Registration**: Mobile OTP verification → Set password → Account created
2. **Login**: Mobile + Password (no OTP needed)
3. **Forgot Password**: Mobile OTP verification → Set new password

Auth endpoints:
- POST /api/auth/send-otp - Send OTP to mobile number via Fast2SMS
- POST /api/auth/verify-otp - Verify OTP (for registration/password reset)
- POST /api/auth/complete-registration - Create account with verified mobile + password
- POST /api/auth/login - Login with mobile + password
- POST /api/auth/reset-password - Reset password after OTP verification
- POST /api/auth/logout - Logout current session
- GET /api/auth/me - Get current authenticated user

Sessions persist for 7 days with secure, HTTP-only cookies.

### API Design
- Shared route definitions in `shared/routes.ts` using Zod schemas
- Type-safe request/response validation
- Consistent error schema structure (validation, notFound, unauthorized, internal)

## External Dependencies

### Database
- PostgreSQL via DATABASE_URL environment variable
- Drizzle ORM for query building and migrations

### Authentication
- Custom email/mobile + password authentication
- Required env vars: SESSION_SECRET
- Password hashing: bcryptjs

### Payment Integration (Prepared)
- Razorpay fields in booking schema (razorpayOrderId, razorpayPaymentId)
- Payment status tracking (pending, paid, failed)

### Frontend Libraries
- recharts for admin dashboard analytics
- date-fns for date manipulation
- react-day-picker for calendar component
- lucide-react for icons
- framer-motion listed in requirements for animations

### UI Framework
- shadcn/ui component library (new-york style)
- Radix UI primitives for accessible components
- Tailwind CSS with custom color theme (eco green/professional blue)

## Pending Integrations (User Deferred)

The following integrations need API keys from the user when ready:

### Google Maps API
- **Purpose**: Delivery location selection map in BookingModal and Admin dashboard
- **Where to add**: Set environment variable `VITE_GOOGLE_MAPS_API_KEY`
- **Files affected**: `client/src/components/bookings/BookingModal.tsx`, `client/src/pages/Admin.tsx`
- **How to get**: https://console.cloud.google.com/google/maps-apis/overview

### Razorpay Payment Gateway
- **Purpose**: Process payments for vehicle rentals
- **Where to add**: Set secrets `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET`
- **Current state**: Using simulated payment flow (pay button marks booking as paid)
- **How to get**: https://dashboard.razorpay.com/app/keys

### Twilio SMS (Optional)
- **Purpose**: Mobile OTP login
- **Where to add**: Set secrets `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER`
- **Current state**: Using email/mobile + password instead
- **How to get**: https://console.twilio.com

## Object Storage

Replit App Storage integration for file uploads:
- **Bucket**: Uses DEFAULT_OBJECT_STORAGE_BUCKET_ID environment variable
- **Upload flow**: Two-step presigned URL flow
  1. POST /api/uploads/request-url - Get presigned URL with file metadata
  2. Client uploads directly to presigned URL
- **Serving files**: GET /objects/:bucket/:objectId

Files stored:
- User KYC photos (profile, Aadhaar front/back, driving license)
- Vehicle images

## KYC Verification System

### User Flow
1. User registers with email, mobile, and password
2. User submits KYC with:
   - Personal info: First name, last name, age, mobile
   - Documents: Aadhaar (12 digits), PAN
   - Photos: Profile photo, Aadhaar front/back, driving license
3. Admin reviews at /admin (restricted to krishna@vedikaagrotech.in)
4. Admin views uploaded documents and approves/rejects KYC
5. Only approved KYC users can book vehicles

### KYC Photo Fields
- `profilePhoto`: User's profile photo
- `aadhaarFrontPhoto`: Front side of Aadhaar card
- `aadhaarBackPhoto`: Back side of Aadhaar card
- `drivingLicensePhoto`: User's driving license

### KYC Status Values
- `pending`: Default, no submission yet
- `submitted`: User submitted, awaiting review
- `approved`: Admin approved, can book
- `rejected`: Admin rejected, can resubmit

### Admin Access
- Restricted to email: `krishna@vedikaagrotech.in`
- Dashboard includes: Bookings management, Customer list, KYC approvals, fleet management, analytics charts, fleet map

### Admin Dashboard Features
1. **Bookings Tab** (default): All bookings with QR codes, customer details, vehicle info, amounts, payment status
2. **Customers Tab**: Registered customers with email, phone, KYC status, join date
3. **KYC Approvals**: Approve/reject KYC submissions with document preview
4. **Fleet Management**: Add/edit/delete vehicles with photo uploads
5. **Analytics**: Revenue and bookings charts by city
6. **Live Tracking**: Real-time GPS tracking of active rentals via customer phone location
7. **Fleet Map**: Live fleet tracking using MapMyIndia

## Customer GPS Tracking

### How It Works
- Customers with active rentals can enable location sharing from their Profile page
- Location updates are sent every 60 seconds when enabled
- Admin can view all active rentals with customer locations in the "Live Tracking" tab

### Technical Implementation
- **Database Fields**: `customerLat`, `customerLng`, `customerLocationUpdatedAt` in bookings table
- **API Endpoints**:
  - POST `/api/bookings/:id/location` - Customer updates their location (owner-only, active bookings only)
  - GET `/api/admin/tracking` - Admin gets all active rentals with location data
- **Components**:
  - `LocationTracker` - Customer-facing component for enabling/disabling location sharing
  - `LiveTrackingTab` - Admin dashboard tab showing map and list of tracked vehicles

### Security
- Location updates require authentication and booking ownership verification
- Only active bookings can have location tracking enabled
- Admin tracking endpoint restricted to admin email only
- Location data auto-refreshes every 30 seconds on admin dashboard

## Fleet Management

Admin can manage vehicles through the Fleet Management tab in /admin:

### Vehicle Operations (Admin Only)
- **Add Vehicle**: Create new vehicle with photo upload
- **Edit Vehicle**: Update vehicle details and photo
- **Delete Vehicle**: Remove vehicle from fleet
- **Manage Numbers**: Add/edit/delete vehicle registration numbers per model

### Vehicle Fields
- make: Bajaj, Ather, TVS
- model: Chetak, Rizta, iQube
- range: e.g., "113-155km"
- pricePerWeek: Default ₹2100
- city: Pune, Mumbai, Nagpur, Aurangabad
- status: available, rented, maintenance
- imageUrl: Vehicle photo (uploaded via object storage)
- features: Array of feature strings

### Vehicle Number Management
Admin can add multiple registration numbers per vehicle model and assign specific vehicles to bookings:

**Vehicle Numbers Table** (`vehicle_numbers`):
- id: Auto-increment ID
- vehicleId: Reference to vehicle model
- registrationNumber: e.g., MH12AB1234
- status: available, assigned, maintenance
- assignedBookingId: Current booking if assigned

**Features**:
- Add multiple registration numbers per vehicle model
- Track status of each vehicle (available/assigned/maintenance)
- Assign specific vehicle to booking when processing delivery
- View assigned vehicle in booking details
- Cannot delete/modify assigned vehicles until unassigned

**API Endpoints**:
- GET /api/vehicle-numbers - List all vehicle numbers (optional ?vehicleId filter)
- POST /api/vehicle-numbers - Create new vehicle number
- PATCH /api/vehicle-numbers/:id - Update vehicle number (not if assigned)
- DELETE /api/vehicle-numbers/:id - Delete vehicle number (not if assigned)
- GET /api/vehicles/:id/available-numbers - Get available numbers for vehicle
- POST /api/bookings/:id/assign-vehicle - Assign vehicle number to booking
- POST /api/vehicle-numbers/:id/unassign - Unassign vehicle number

## Booking System

### Booking Numbers
- Sequential format: ZR000001, ZR000002, ZR000003, etc.
- Auto-generated when booking is created
- Displayed to customer after payment confirmation
- Used as QR code for pickup verification

### Booking Flow
1. User selects vehicle and rental duration (1-4 weeks)
2. User picks start date from calendar (end date auto-calculated)
3. System creates pending booking with booking number
4. User completes UPI payment
5. User confirms payment in app
6. Booking status changes to "confirmed"
7. Booking number displayed for reference

### Rental Duration Options
- 1 Week: ₹2100 + ₹2000 deposit = ₹4100
- 2 Weeks: ₹4200 + ₹2000 deposit = ₹6200
- 3 Weeks: ₹6300 + ₹2000 deposit = ₹8300
- 4 Weeks: ₹8400 + ₹2000 deposit = ₹10400

Security deposit (₹2000) is refundable upon vehicle return.

### Payment Integration
- **UPI Payment**: Manual UPI transfer to zeroride@upi
- **Payment Method**: Stored as "upi", "card", "netbanking"
- **Transaction ID**: Optional UPI transaction reference
- **Status**: pending → paid (on confirmation)

### Booking Fields
- bookingNumber: ZR format sequential number
- userId: Reference to authenticated user
- vehicleId: Reference to selected vehicle
- startDate/endDate: Rental period
- totalAmount: Calculated based on weeks
- paymentStatus: pending, paid, failed
- paymentMethod: upi, card, netbanking
- bookingStatus: pending, confirmed, active, completed, cancelled
- deliveryStatus: pending, dispatched, delivered, returned (admin-controlled)
- upiTransactionId: UPI reference (optional)

### Admin Delivery Tracking
Admin can update delivery status via the Bookings tab:
- **Pending**: Default, awaiting dispatch
- **Pending for Dealer**: Waiting for dealer to provide scooter
- **Dispatched**: Vehicle sent to customer
- **Delivered to Customer**: Vehicle received by customer
- **Returned**: Vehicle returned after rental period

### Booking Date Selection
When customer selects a start date, the end date is automatically set to 7 days (1 week rental) for convenience.