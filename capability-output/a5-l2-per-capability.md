# L2 Sub-Capabilities per L1

## BC-001: Scheduling & Bookings (3 L2s)

### BC-001-01: Event Type Configuration
**Description:** Event creators define availability, duration, pricing, location, and booking rules for scheduling pages.

**Key Operations:**
- Create/edit event types (CRDT-backed collaborative editing)
- Set availability rules per event type
- Configure booking questions and form fields
- Set pricing, seats, and recurring event parameters
- Generate booking links

**Code Location:**
- `packages/features/eventtypes/`
- `packages/features/form-builder/`
- `packages/features/form/`
- `packages/features/hashedLink/`

**Key Entities:**
- OWNS: EventType, EventTypeCustomInput, BookingField
- MANAGES: EventTypeWorkflow, EventTypeHideCalendar

**External Dependencies:**
- Cal.com App Store integrations (location, video)
- Stripe/PayPal (payment collection)

**Cross-Capability Dependencies:**
- → BC-002 Calendar Integration (pulls host availability)
- → BC-003 Payments & Monetization (paid booking flows)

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
- `packages/features/bookings/lib/EventManager.ts`
- `packages/features/bookingReference/`
- `packages/features/booking-audit/`
- `packages/features/noShow/`
- `packages/features/handleMarkNoShow.ts`

**Key Entities:**
- OWNS: Booking, Attendee, BookingReference
- MANAGES: BookingAuditLog, NoShowLog

**External Dependencies:**
- Calendar providers (write-back scheduling confirmation)
- Video providers (auto-create meetings)
- Notification channels (booking confirmations)

**Cross-Capability Dependencies:**
- ← BC-002 Calendar Integration (checks availability)
- ← BC-004 Video Conferencing (provisions meeting)
- ← BC-005 Communication & Events (triggers notifications/webhooks)

---

### BC-001-03: Slots & Availability Selection
**Description:** Real-time computation of available time slots for attendees based on host schedules, buffers, and round-robin routing.

**Key Operations:**
- Compute available slots for a date range
- Reserve slots during booking flow
- Handle timezone conversion per user
- Enforce booking windows and minimum notice

**Code Location:**
- `packages/features/slots/`
- `packages/features/selectedSlots/`
- `packages/features/availability/`
- `packages/features/schedules/`
- `packages/features/busyTimes/`

**Key Entities:**
- OWNS: Slot, Availability, Schedule
- MANAGES: BusyTime, SelectedSlotsOverride

**Cross-Capability Dependencies:**
- ← BC-002 Calendar Integration (fetches busy blocks)
- → BC-001-01 Event Type Configuration (applies event-type rules)

---

## BC-002: Calendar Integration (3 L2s)

### BC-002-01: Calendar Provider Connectivity
**Description:** OAuth/credential-based connections to external calendar services for bidirectional sync.

**Key Operations:**
- OAuth flow for Google, Outlook, Apple, CalDAV, Exchange
- Credential storage and refresh
- Cal.com as calendar server (`.ics` subscription feeds)

**Code Location:**
- `packages/app-store/googlecalendar/`
- `packages/app-store/office365calendar/`
- `packages/app-store/applecalendar/`
- `packages/app-store/caldavcalendar/`
- `packages/features/selectedCalendar/`
- `packages/features/credentials/`

**Key Entities:**
- OWNS: Calendar, CalendarCredential
- MANAGES: SelectedCalendar

**External Dependencies:**
- Google Calendar API, Microsoft Graph, Apple Calendar (CalDAV), generic CalDAV servers

**Cross-Capability Dependencies:**
- → BC-001 Scheduling & Bookings (feeds busy times and writes appointments)
- → BC-005 User & Team Management (binds credentials to user identity)

---

### BC-002-02: Availability Aggregation
**Description:** Merges busy blocks from multiple calendars into a unified availability view per user/team.

**Key Operations:**
- Fetch busy times from connected calendars
- Merge with internal schedules
- Propagate availability to slot computation

**Code Location:**
- `packages/features/busyTimes/`
- `packages/features/schedules/`
- `packages/features/availability/lib/`

**Key Entities:**
- OWNS: BusyTime, Schedule
- USES: Calendar

**Cross-Capability Dependencies:**
- ← BC-002-01 Calendar Provider Connectivity (raw calendar events)
- → BC-001-03 Slots & Availability Selection (unified availability view)

---

### BC-002-03: Calendar Subscription & Sync
**Description:** Generates `.ics` feeds and syncs booking changes back to external calendars.

**Key Operations:**
- Generate iCal feed for user's bookings
- Push new bookings to external calendar
- Update/cancel bookings on external calendar
- Calendar subscription page

**Code Location:**
- `packages/features/calendar-subscription/`
- `packages/features/calendars/lib/CalendarEventBuilder.ts`

**Key Entities:**
- OWNS: CalendarSubscription
- MANAGES: CalendarEvent

**Cross-Capability Dependencies:**
- ← BC-001 Scheduling & Bookings (booking changes)
- → BC-002-01 Calendar Provider Connectivity (write-back)

---

## BC-003: Payments & Monetization (2 L2s)

### BC-003-01: Payment Processing
**Description:** Collects, processes, and reconciles payments for paid bookings through payment providers.

**Key Operations:**
- Create payment intents at booking creation
- Handle Stripe/PayPal webhooks
- Link payments to bookings and attendees
- Support mock/test payments for sandbox environments

**Code Location:**
- `packages/app-store/stripepayment/`
- `packages/app-store/paypal/`
- `packages/features/stripepayment/` (if present)
- `mock-payment-app/`

**Key Entities:**
- OWNS: Payment, PaymentIntent, Refund
- MANAGES: AttachPayment

**External Dependencies:**
- Stripe, PayPal

**Cross-Capability Dependencies:**
- ← BC-001 Scheduling & Bookings (payment-triggered by booking creation)
- → BC-001 Scheduling & Bookings (refund on cancellation)

---

### BC-003-02: Credits & Wallet
**Description:** Internal credit system allowing organizations to pre-purchase credits and allocate to members for bookings.

**Key Operations:**
- Purchase credit packs
- Allocate credits to team members
- Deduct credits on paid booking
- Credit balance reporting

**Code Location:**
- `packages/features/credits/`

**Key Entities:**
- OWNS: CreditBalance, CreditTransaction
- MANAGES: CreditTopUp

**Cross-Capability Dependencies:**
- → BC-001 Scheduling & Bookings (consumed during booking)
- → BC-005 User & Team Management (scoped to teams/orgs)

---

## BC-004: Video Conferencing (2 L2s)

### BC-004-01: Video Provider Abstraction
**Description:** Unified interface across 15+ video providers; auto-creates and manages meeting links per booking.

**Key Operations:**
- Create video meeting for booking
- Update/delete video meeting on reschedule/cancel
- Retrieve recording URLs post-call
- Handle provider-specific auth and feature flags

**Code Location:**
- `packages/features/get-cal-video-reference.ts`
- `packages/features/calVideoSettings/`
- `packages/app-store/dailyvideo/`
- `packages/app-store/zoomvideo/`
- `packages/app-store/webex/`
- `video.adapters.generated.ts`

**Key Entities:**
- OWNS: CalVideoReference, VideoMeeting
- MANAGES: VideoProviderConfig

**External Dependencies:**
- Daily.co, Zoom, Whereby, Jitsi, Tandem, 10+ other providers

**Cross-Capability Dependencies:**
- ← BC-001 Scheduling & Bookings (meeting lifecycles tied to bookings)
- ← BC-005 User & Team Management (provider config per user)

---

### BC-004-02: In-Meeting Experience
**Description:** Browser-based video call experience for guests; no-download WebRTC or embedded iframe.

**Key Operations:**
- Join video call as guest
- Mute/unmute camera and microphone
- Screen share, chat, raise hand
- Waiting room / lobby

**Code Location:**
- `packages/features/video-call-guest/`
- `packages/features/conferencing/`

**Key Entities:**
- OWNS: VideoCallSession
- MANAGES: GuestCallState

**Cross-Capability Dependencies:**
- → BC-004-01 Video Provider Abstraction (provider-specific SDK adapters)
- ← BC-001 Scheduling & Bookings (attendee enters from booking confirmation)

---

## BC-005: User & Team Management (3 L2s)

### BC-005-01: Authentication & Identity
**Description:** User signup, login, passwordless auth, OAuth, SSO, and credential management.

**Key Operations:**
- Email/password registration and login
- OAuth (Google, GitHub, Apple, SAML)
- Passwordless magic links
- API key / personal access token management
- Bot detection and rate limiting

**Code Location:**
- `packages/features/auth/`
- `packages/features/oauth/`
- `packages/features/api-keys-legacy/`
- `packages/features/bot-detection/`

**Key Entities:**
- OWNS: User, Credential, OAuthClient, ApiKey
- MANAGES: AuthenticationSession

**Cross-Capability Dependencies:**
- ← BC-005-04 Team Hierarchy (teams/org for SAML)
- → All capabilities (gate all authenticated actions)

---

### BC-005-02: Profile & Preferences
**Description:** Public profile, timezone, language, notification preferences, travel schedule.

**Key Operations:**
- Edit public profile
- Set default timezone and language
- Configure travel schedule (availability when traveling)
- Out-of-office settings

**Code Location:**
- `packages/features/profile/`
- `packages/features/travelSchedule/`
- `packages/features/ooo/`
- `packages/features/timezone/`
- `packages/features/translation/`

**Key Entities:**
- OWNS: UserProfile, TravelSchedule, OutOfOfficeEntry
- MANAGES: UserPreference

**Cross-Capability Dependencies:**
- → BC-001 Scheduling & Bookings (influences slot calculation)
- → BC-002 Calendar Integration (default calendar selection)

---

### BC-005-03: Team & Organization Management
**Description:** Team creation, membership, roles, invitations, member attributes, and org-level branding.

**Key Operations:**
- Create/update team or organization
- Invite/remove members
- Assign roles (owner, admin, member)
- Manage member attributes for routing/display
- Publish org-wide branding and event defaults

**Code Location:**
- `packages/features/teams/`
- `packages/features/membership/`

**Key Entities:**
- OWNS: Team, Organization, Membership, Invitation
- MANAGES: TeamAttribute

**Cross-Capability Dependencies:**
- → BC-001 Scheduling & Bookings (team round-robin, collective events)
- → BC-003 Payments & Monetization (team-level billing/credit allocation)
- → BC-004 Video Conferencing (team video provider defaults)

---

## Summary
- 5 L1 capabilities
- 13 L2 sub-capabilities
- Total: 18 executable business operations
- Avg 2.6 L2 per L1 (within 2–5 target range)
