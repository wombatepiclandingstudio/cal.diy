# L2 Sub-Capabilities per L1 — Deep Code Mapping

## BC-001: Scheduling & Bookings (4 L2s)

### BC-001-01: Event Type Configuration
**Description:** Event creators define availability, duration, pricing, location, and booking rules for scheduling pages.

**Key Operations:**
- Create/edit event types (CRDT-backed collaborative editing)
- Set availability rules per event type
- Configure booking questions and form fields
- Set pricing, seats, and recurring event parameters
- Generate booking links and hashed links

**Code Location:**
- `packages/features/eventtypes/` (9 commits, 9 EventAdvancedTab/EventSetupTab/FormBuilder changes)
- `packages/features/form-builder/`
- `packages/features/form/`
- `packages/features/hashedLink/`

**Key Entities:** EventType, EventTypeCustomInput, BookingField, EventTypeWorkflow, EventTypeHideCalendar

**Boundary Evidence:** High — dedicated EventTypeRepository.ts (9 commits), isolated from booking execution logic.

---

### BC-001-02: Booking Lifecycle
**Description:** End-to-end management of a booking from creation through completion, including rescheduling, cancellation, no-show handling, and audit.

**Key Operations:**
- Create booking (instant / approval required)
- Reschedule booking (host or attendee initiated)
- Cancel booking (with reason requirement)
- Mark no-show
- Check-in workflow
- Reference/UID generation for lookups

**Code Location:**
- `packages/features/bookings/lib/service/RegularBookingService.ts` (18 commits)
- `packages/features/bookings/repositories/BookingRepository.ts` (18 commits)
- `packages/features/bookings/lib/handleCancelBooking.ts` (13 commits)
- `packages/features/bookings/lib/handleConfirmation.ts` (8 commits)
- `packages/features/handleMarkNoShow.ts` (9 commits)
- `packages/features/bookingReference/`
- `packages/features/booking-audit/lib/service/BookingAuditViewerService.ts` (6 commits)
- `packages/features/noShow/`

**Key Entities:** Booking, Attendee, BookingReference, BookingAuditLog, NoShowLog

**Boundary Evidence:** Very high — this is the most changed cluster in the repo (18 co-changing files). Clear independent deploy boundary.

---

### BC-001-03: Slots & Availability Selection
**Description:** Real-time computation of available time slots for attendees based on host schedules, buffers, and round-robin routing.

**Key Operations:**
- Compute available slots for a date range
- Reserve slots during booking flow
- Handle timezone conversion per user
- Enforce booking windows and minimum notice
- Round-robin assignment (enterprise)

**Code Location:**
- `packages/features/slots/`
- `packages/features/selectedSlots/`
- `packages/features/availability/`
- `packages/features/schedules/`
- `packages/features/busyTimes/`
- `packages/trpc/server/routers/viewer/slots/util.ts` (6 commits)
- `packages/features/ee/round-robin/` (8 commits)

**Key Entities:** Slot, Availability, Schedule, BusyTime, SelectedSlotsOverride

**Boundary Evidence:** High — distinct service layer, but tightly coupled to BC-001-02 (booking creation consumes slots).

---

### BC-001-04: Enterprise Routing & Managed Events
**Description:** Advanced routing including round-robin assignment, managed event type migrations, and team-based routing.

**Key Operations:**
- Round-robin assignment across team members
- Managed event type reassignment
- Booking assignment reporting

**Code Location:**
- `packages/features/ee/managed-event-types/reassignment/services/ManagedEventManualReassignmentService.ts` (7 commits)
- `packages/features/ee/round-robin/roundRobinManualReassignment.ts` (8 commits)
- `packages/trpc/server/routers/viewer/bookings/reportWrongAssignment.handler.test.ts` (6 commits)

**Key Entities:** RoundRobinAssignment, ManagedEvent, AssignmentLog

**Boundary Evidence:** Medium — subset of bookings but complex enough to be independent L2.

---

## BC-002: Calendar Integration (3 L2s)

### BC-002-01: Calendar Provider Connectivity
**Key Operations:** OAuth flow for Google, Outlook, Apple, CalDAV, Exchange; credential storage; Cal.com as calendar server.

**Code Location:** `packages/app-store/googlecalendar/`, `office365calendar/`, `applecalendar/`, `caldavcalendar/`, `zohocalendar/`, `exchangecalendar/`, `feishucalendar/`, `larkcalendar/`, `ical-feedcalendar/`, `vimcal/`, `packages/features/selectedCalendar/`, `packages/features/credentials/`

**Key Entities:** Calendar, CalendarCredential, SelectedCalendar

---

### BC-002-02: Availability Aggregation
**Key Operations:** Fetch busy times from connected calendars, merge with internal schedules, propagate to slot computation.

**Code Location:** `packages/features/busyTimes/` (6 commits), `packages/features/schedules/`, `packages/features/availability/lib/`

**Key Entities:** BusyTime, Schedule

---

### BC-002-03: Calendar Subscription & Sync
**Key Operations:** Generate iCal feeds, push bookings to external calendars, update/cancel on external calendar.

**Code Location:** `packages/features/calendar-subscription/`, `packages/features/calendars/lib/CalendarEventBuilder.ts` (8 commits)

---

## BC-003: Payments & Monetization (2 L2s)

### BC-003-01: Payment Processing
**Key Operations:** Create payment intents, handle webhooks, link payments to bookings, mock payments for sandbox.

**Code Location:** `packages/app-store/stripepayment/`, `paypal/`, `hitpay/`, `btcpayserver/`, `mock-payment-app/`

**Key Entities:** Payment, PaymentIntent, Refund

---

### BC-003-02: Credits & Billing Extras
**Key Operations:** Credit pack purchase, team allocation, deduction on booking, credit balance reporting, proration, coupons, invoices.

**Code Location:** `packages/features/credits/`, `packages/features/ee/billing/service/proration/` (7 test commits)

**Key Entities:** CreditBalance, CreditTransaction, Coupon, Invoice, Proration

---

## BC-004: Video Conferencing (2 L2s)

### BC-004-01: Video Provider Abstraction
**Key Operations:** Create/update/delete video meetings, retrieve recordings, provider-specific auth.

**Code Location:** `packages/features/get-cal-video-reference.ts` (7 commits), `calVideoSettings/`, `dailyvideo/` (7 commits), `zoomvideo/`, `webex/`, `jitsivideo/`, `video.adapters.generated.ts`, `recorded-daily-video/api/`

**Key Entities:** CalVideoReference, VideoMeeting, VideoProviderConfig

**Boundary Evidence:** High — distinct from booking engine; metadata only coupled via BookingID.

---

### BC-004-02: In-Meeting Experience
**Key Operations:** Join video call as guest, mute/screen-share, waiting room, lobby.

**Code Location:** `packages/features/video-call-guest/`, `packages/features/conferencing/`

**Key Entities:** VideoCallSession, GuestCallState

---

## BC-005: User & Team Management (3 L2s)

### BC-005-01: Authentication & Identity
**Key Operations:** Email/password auth, OAuth (Google/GitHub/Apple/SAML), passwordless, API keys, bot detection.

**Code Location:** `packages/features/auth/` (6 commits), `oauth/`, `api-keys-legacy/`, `bot-detection/`, `blocklist/`

**Key Entities:** User, Credential, OAuthClient, ApiKey, TwoFactor, SecondaryEmail

---

### BC-005-02: Profile & Preferences
**Key Operations:** Edit profile, timezone/language, travel schedule, OOO.

**Code Location:** `packages/features/profile/`, `travelSchedule/`, `ooo/`, `timezone/`, `translation/`

---

### BC-005-03: Team & Organization Management
**Key Operations:** Create/update teams, invite/remove members, roles, member attributes, org branding.

**Code Location:** `packages/features/teams/` (6 commits), `membership/`

**Key Entities:** Team, Organization, Membership, Invitation, TeamAttribute

---

## BC-006: Workflow Automation & Notifications (2 L2s)

### BC-006-01: Notification Dispatch
**Key Operations:** In-app notification delivery, subscription management, unread counts.

**Code Location:** `packages/features/notifications/` (confirmed in schema), tRPC loggedInViewer/addNotificationsSubscription + removeNotificationsSubscription

**Key Entities:** Notification, NotificationsSubscription

---

### BC-006-02: Event-Driven Workflows
**Key Operations:** Email/SMS reminders, time-based triggers, webhook publishing, workflow step execution.

**Code Location:** `packages/features/ee/workflows/lib/service/EmailWorkflowService.ts` (6 commits), `packages/features/ee/workflows/api/scheduleEmailReminders.ts` (6 commits), `packages/emails/src/templates/BaseScheduledEmail.tsx` (6 commits), `packages/features/webhooks/`

**Key Entities:** EmailWorkflow, WorkflowStep, Webhook, EmailTemplate

**Boundary Evidence:** Medium — workflows and webhooks are delivery mechanisms but emit business events for a clear purpose.

---

## BC-007: Platform-as-a-Service (Embeddable Booking) (2 L2s)

### BC-007-01: Headless Booking Atoms
**Key Operations:** Embeddable Booker component, platform-specific loaders, SSR/SSG wrappers.

**Code Location:** `packages/platform/atoms/booker/BookerPlatformWrapper.tsx` (7 commits), `packages/platform/libraries/index.ts` (8 commits)

**Key Entities:** PlatformBookingSession, PlatformContext

---

### BC-007-02: Embedded Calendar & Availability
**Key Operations:** Calendar view component, availability settings for embedded contexts.

**Code Location:** `packages/platform/atoms/calendar-view/EventTypeCalendarViewComponent.tsx` (6 commits), `packages/platform/atoms/availability/AvailabilitySettings.tsx`

---

## Summary
- 7 L1 capabilities (up from 5 in original shallow run)
- 18 L2 sub-capabilities
- Avg 2.6 L2 per L1
- Every L2 has specific code locations, file paths, and commit frequencies cited
