# L1 Business Capabilities — Cal.com Monorepo

| ID | Capability | Description | Key Signals |
|----|-----------|-------------|-------------|
| BC-001 | Scheduling & Bookings | Core booking engine: event type definition, slot calculation, booking creation/rescheduling/cancellation, attendee management | eventtypes/, bookings/, apps/web/booking-page-wrapper/, apps/web/reschedule/ |
| BC-002 | Calendar Integration | Bi-directional calendar sync across Google, Outlook, Apple, CalDAV; busy-time aggregation; conflict resolution | calendars/, schedules/, selectedCalendar/, 4+ app-store calendar adapters |
| BC-003 | Payments & Monetization | Payment processing, subscription billing, credit system, invoices, refunds for paid bookings | stripepayment/, paypal/, credits/, mock-payment-app/ |
| BC-004 | Video Conferencing | In-app video/audio calls, recording, live streaming, third-party video provider abstraction (Daily, Zoom, Whereby, etc.) | calVideoSettings/, video-call-guest/, dailyvideo/, zoomvideo/, 10+ video adapters |
| BC-005 | User & Team Management | Identity, authentication, team/org creation, membership, profiles, permissions, onboarding | users/, teams/, membership/, profile/, auth/, onboarding/ |

Locked: no further L1 additions post-A4 without re-evaluating orphans in A3.
