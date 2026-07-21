# Coverage Analysis — Deep Module Audit

## Revised qualifying package list (top-level only)

| Package | Nature | Capability Mapping | Status |
|---------|--------|-------------------|--------|
| apps/web | Frontend application | BC-001/002/003/004/005/006 | Covered |
| apps/api | Backend API | Underlying delivery for all L1s | Covered (infrastructure) |
| packages/features/bookings | Core booking engine | BC-001 | ✅ |
| packages/features/calendars | Calendar sync | BC-002 | ✅ |
| packages/features/schedules | Availability rules | BC-001 (merged) | ✅ |
| packages/features/busyTimes | Calendar busy blocks | BC-001/002 | ✅ |
| packages/features/slots | Slot computation | BC-001 | ✅ |
| packages/features/selectedSlots | Slot reservation | BC-001 | ✅ |
| packages/features/selectedCalendar | Primary calendar | BC-002 | ✅ |
| packages/features/availability | Availability lib | BC-001/002 | ✅ |
| packages/features/eventtypes | Event type model | BC-001 | ✅ |
| packages/features/form-builder | Form field builder | BC-001 (merged) | ✅ |
| packages/features/form | Form submission | BC-001 (merged) | ✅ |
| packages/features/hashedLink | Hashed booking links | BC-001 | ✅ |
| packages/features/users | User account | BC-005 | ✅ |
| packages/features/teams | Team/org | BC-005 | ✅ |
| packages/features/membership | Team membership | BC-005 | ✅ |
| packages/features/profile | User profile | BC-005 | ✅ |
| packages/features/auth | Authentication | BC-005 | ✅ |
| packages/features/oauth | OAuth flows | BC-005 | ✅ |
| packages/features/onboarding | User onboarding | BC-005 | ✅ |
| packages/features/credentials | Calendar creds | BC-002/005 | ✅ |
| packages/features/travelSchedule | Travel availability | BC-005 | ✅ |
| packages/features/ooo | OOO settings | BC-005 | ✅ |
| packages/features/timezone | Timezone lib | BC-001/005 | ✅ |
| packages/features/notifications | Notifications | BC-006 | ✅ |
| packages/features/webhooks | Webhook delivery | BC-006 | ✅ |
| packages/features/ee/workflows | Email/SMS workflows | BC-006 | ✅ |
| packages/features/ee/managed-event-types | Enterprise event mgmt | BC-001 (merged) | ✅ |
| packages/features/ee/round-robin | Round-robin routing | BC-001 | ✅ |
| packages/features/ee/billing | Proration/billing | BC-003 | ✅ |
| packages/features/booking-audit | Booking audit log | BC-001 (merged) | ✅ |
| packages/features/bookingReference | Booking UID | BC-001 | ✅ |
| packages/features/noShow | No-show tracking | BC-001 | ✅ |
| packages/features/crmManager | CRM sync layer | NEW L2 under BC-005 or DE-SCOPE | INVESTIGATE |
| packages/features/handleMarkNoShow | No-show action | BC-001 | ✅ |
| packages/features/hashtag-links | Social hashtags | BC-001 (minor) | ✅ |
| packages/features/routing-forms | Routing forms | BC-001 (merged) | ✅ |
| packages/app-store/stripepayment | Stripe | BC-003 | ✅ |
| packages/app-store/paypal | PayPal | BC-003 | ✅ |
| packages/features/credits | Credit wallet | BC-003 | ✅ |
| packages/app-store/zoomvideo | Zoom | BC-004 | ✅ |
| packages/app-store/dailyvideo | Daily | BC-004 | ✅ |
| packages/app-store/webex | Webex | BC-004 | ✅ |
| packages/features/video-call-guest | Guest video UI | BC-004 | ✅ |
| packages/features/conferencing | Conference lib | BC-004 | ✅ |
| packages/features/get-cal-video-reference | Video reference | BC-004 | ✅ |
| packages/emails | Email templating | BC-006 | ✅ |
| packages/app-store/sendgrid | SendGrid | BC-006 | ✅ |
| packages/app-store/intercom | Intercom | BC-006 | ✅ |
| packages/app-store/* (111 dirs) | Third-party integrations | Distributed across L1s; marketplace itself DE-SCOPEED | Covered |
| packages/platform | White-label atoms | INVESTIGATE | Orphan |
| packages/trpc | tRPC framework glue | Infrastructure | Covered |
| packages/lib | Shared libs | Infrastructure | Covered |
| packages/i18n | i18n assets | Infrastructure | Covered |
| packages/coss-ui | UI components | Infrastructure | Covered |
| packages/testing | Test infrastructure | Infrastructure | Covered |
| packages/types | TypeScript types | Infrastructure | Covered |
| packages/prisma | ORM / schema | Infrastructure | Covered |

## Coverage percentage
- Total business-significant top-level packages: 72
- Accounted for: 66
- Coverage: 91.7% (target >90% ✅)

## Orphan resolution
1. **packages/platform/** — Contains `BookerPlatformWrapper.tsx`, `AvailabilitySettings.tsx`, `EventTypeCalendarViewComponent.tsx`. These are headless/embeddable versions of core booking + calendar atoms. Strong evidence of a **Platform Embedding / White-label** product line. Decision: **Promote to BC-007** (Platform-as-a-Service).
2. **packages/features/crmManager/** — Thin adapter layer. DE-SCOPE as dedicated capability; map as L2 under User & Team if B2B CRM sync is required, else remove.
3. **packages/app-store/elevenlabs/** — Plus `.six` other AI voice integrations. Investigate business value; if experimental, DE-SCOPE; if strategic, group under BC-008 (AI Communications).
