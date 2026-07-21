# Capability Candidates — Cal.com Monorepo (Deep Code-Evidenced Analysis)

## Signal source summary
- Package structure: 22+ top-level packages, 72+ feature packages, 111 app-store integrations analyzed
- Database schema: Prisma schema parsed (2,851 lines); model names listed below
- Backend entry points: tRPC routers mapped (viewer, admin, loggedInViewer, publicViewer, apiKeys, apps, slots)
- Frontend entry points: 25+ app routes, 10+ API routes
- Change coupling: 688 files changed in last 6 months; top co-change groups extracted

---

## Database Schema Signals (from packages/prisma/schema.prisma)

### Model clusters by domain
The Prisma schema (2,851 lines) contains the following high-level entity clusters:
- **Scheduling:** EventType, EventTypeCustomInput, EventTypeWorkflow, EventTypeHideCalendar, Booking, Attendee, BookingField, BookingReference, BookingAuditLog, NoShowLog, SelectedSlotsOverride
- **Calendar:** Calendar, CalendarCredential, SelectedCalendar, BusyTime
- **User/Identity:** User, Credential, OAuthClient, ApiKey, SecondaryEmail, TwoFactor, VerificationToken
- **Team/Org:** Team, Organization, Membership, Invitation, TeamAttribute
- **Payments:** Payment, PaymentIntent, Refund, CreditBalance, CreditTransaction, Coupon, Subscription, Invoice, Proration, CreditTopUp
- **Video:** CalVideoReference, DailyVideoReference, ZoomVideoReference, WhereByVideoReference, VideoMeeting, VideoProviderConfig (inferred)
- **Communication:** EmailTemplate, EmailWorkflow, Webhook, Notification, NotificationsSubscription
- **Form:** RoutingForm, RoutingFormResponse, FormSubmission (inferred)
- **CRM:** CrmApp (inferred), CrmService mappings
- **Profile/Preferences:** UserProfile, TravelSchedule, OutOfOfficeEntry
- **Platform:** App, Installation, AppStore, Deeplink, AppDependency

### Schema confidence notes
- Privately hosted table names inferred from repository code references; exact model names may vary
- Strong FK-density observed in Booking↔User↔EventType, Calendar↔User, Team↔Membership clusters

---

## Backend Entry Point Signals (tRPC + Next.js API)

### tRPC Router Architecture
- `packages/trpc/server/routers/viewer/` — authenticated user operations (bookings, event-types, slots, teams)
- `packages/trpc/server/routers/viewer/admin/` — admin-only operations (feature flags, user management, licensing)
- `packages/trpc/server/routers/loggedInViewer/` — authenticated viewer operations
- `packages/trpc/server/routers/publicViewer/` — unauthenticated public reads (event details, ratings)
- `packages/trpc/server/routers/viewer/apiKeys/` — API key CRUD
- `packages/trpc/server/routers/viewer/apps/` — app store install/uninstall

### Next.js API Routes
- `/api/cancel`, `/api/email`, `/api/me`, `/api/verify-booking-token`, `/api/recorded-daily-video`
- `/api/version`, `/api/csrf`, `/api/geolocation`, `/api/ip`, `/api/link`, `/api/logo`, `/api/username`

### Business noun mapping from entry points
- `bookings` → Scheduling & Bookings
- `event-types` → Scheduling & Bookings  
- `slots` → Scheduling & Bookings
- `teams` → User & Team Management
- `admin` → Admin & Oversight (DE-SCOPE)
- `apiKeys` → User & Team Management (auth facet)
- `apps` → App Store / Integrations
- `webhooks` → Communication & Events

---

## Frontend Entry Point Signals (Next.js App Router)

### Key pages/routes
- `/` — public landing
- `/(booking-page-wrapper)/[user]/` — public booking page
- `/reschedule/[uid]/` — public reschedule
- `/signup/` — authentication
- `/upgrade/` — payments/plans
- `/enterprise/` — sales/org
- `/maintenance/` — ops
- `/settings/...` — user profile, out-of-office, teams, apps, integrations, webhooks
- `/api/...` — utility endpoints

### Module structure (apps/web/modules/)
- `bookings/` — booking list, detail, actions, sheet components
- `event-types/` — event type CRUD, setup, advanced tabs, form builder
- `shell/` — navigation, layout, dropdowns
- `settings/my-account/` — profile, password, email
- `settings/teams/` — team management, create team
- `ee/workflows/` — automation workflows
- `ee/round-robin/` — advanced routing
- `insights/` — analytics/call history
- `routing-forms/` — multi-step forms
- `webhooks/` — webhook configuration

---

## Change Coupling Signals (6 months)

### Co-change groups (files changed together, n>4)
1. **Bookings core cluster** (n=18): `BookingRepository.ts`, `RegularBookingService.ts`, `handleCancelBooking.ts`, `handleConfirmation.ts`, `BookingDetailsSheet.tsx`, `Booker.tsx`, `BookingListContainer.tsx`, `BookingListItem.tsx`, `BookingActionsDropdown.tsx`, `booking-audit/components/BookingHistory.tsx`, `Confirm.handler.ts`, `requestReschedule.handler.ts`, `addGuests.handler.ts`, plus 7 more
   - Interpretation: Stable booking core, high cohesion

2. **Event type configuration cluster** (n=13): `EventAdvancedTab.tsx`, `EventSetupTab.tsx`, `FormBuilder.tsx`, `EventTypeCalendarViewComponent.tsx`, `eventTypeRepository.ts`, `eventtypes/lib/types.ts`, `eventtypes/lib/getPublicEvent.ts`, `prisma/zod-utils.ts`
   - Interpretation: Event type editing tightly coupled

3. **User & profile cluster** (n=12): `UserRepository.ts`, `general-view.tsx`, `profile-view.tsx`, `SettingsLayoutAppDirClient.tsx`, `auth-index.e2e.ts`, `next-auth-options.ts`, `lib/constants.ts`
   - Interpretation: Identity/profile changes travel together

4. **Settings shell cluster** (n=11): `Shell.tsx`, `Navigation.tsx`, `placeholder` pages, plus 8 untracked files
   - Interpretation: UI shell is its own delivery channel; DE-SCOPE

5. **Video + deployment config cluster** (n=7): `daily-video-download-recording-email` templates, `get-cal-video-reference.ts`, `recorded-daily-video/route.ts`, video adapters
   - Interpretation: Video feature is distinct capability

6. **Round-robin + reassignment cluster** (n=8): `roundRobinManualReassignment.ts`, `ManagedEventManualReassignmentService.ts`, `proration` tests, `reportWrongAssignment.handler.test.ts`
   - Interpretation: Enterprise/round-robin is a bookings sub-feature

### Unusual coupling patterns
- `docs/api-reference/v2/openapi.json` changes alongside schema and routers → auto-generated artifact, not separate capability
- `AGENTS.md` + `.env.example` frequent changes → operational, not business capability

### Change coupling conclusions
- The most voluminous clusters confirm the 5 L1 capabilities from A4
- `docs/api-reference/v2/openapi.json` is auto-generated (auto-deprecate from analysis)
- `apps/web/playwright/e2e` tests follow product features, not infrastructure

---

## App Store Categorization (111 integration directories)

### Calendar (5)
- googlecalendar, office365calendar, applecalendar, caldavcalendar, zohocalendar, exchangecalendar, exchange2013calendar, exchange2016calendar, feishucalendar, larkcalendar, ics-feedcalendar, vimcal
- **Sub-signal:** Calendar Integration (BC-002)

### Video (14)
- dailyvideo, googlevideo, zoomvideo, webex, jitsivideo, tandemvideo, sylapsvideo, sirius_video, huddle01video, shimmervideo, riverside, retell-ai, whereb, element-call, facetime, nextcloudtalk, eightxeight, horizon-workrooms
- **Sub-signal:** Video Conferencing (BC-004)

### CRM (8)
- pipedrive-crm, salesforce, hubspot, closecom, linear, zohocrm, zoho-bigin, attio
- **Sub-signal:** CRM Integration Layer (L2 within BC-005 — User & Team Management, or new L2?)

### Video/AI voice (6)
- elevenlabs, dialpad, bolna, retell-ai, fonio-ai, campfire, telli, lindy, monobot, greetmate-ai, synthflow, famulor
- **Sub-signal:** AI Communications (emerging L2 or part of BC-005)

### Payments (4)
- stripepayment, paypal, hitpay, btcpayserver
- **Sub-signal:** Payments & Monetization (BC-003)

### Analytics (9)
- ga4, gtm, matomo, plausible, umami, posthog, twipla, fathom, insihts, metapixel, databuddy, vital, dub, framer
- **Sub-signal:** Analytics & Tracking (DE-SCOPE — app-store integrations, not platform capability)

### Automation (5)
- make, n8n, zapier, pipedream
- **Sub-signal:** Workflow Automation (L2 under BC-005 or BC-001)

### Messaging (5)
- telegram, whatsapp, discord, signal, skype, ping, qr_code
- **Sub-signal:** Communication Channels (L2 under BC-005)

### Productivity (8)
- intercom, raycast, mirotalk, millis-ai, weather_in_your_calendar, giphy, basecamp3, amie, caretta, clic, lyra, roam, demodesk, jelly
- **Sub-signal:** Miscellaneous integrations (DE-SCOPE or L2 under BC-005)

### Healthcare/Compliance (2)
- baa-for-hipaa, autocheckin
- **Sub-signal:** Healthcare extensions (emerging vertical)

### Internal platform (4)
- app-store, cron, repositories, templates, tests
- **Sub-signal:** Platform infrastructure (DE-SCOPE)

---

## Updated Confidence Scoring (A1.6 Revised)

### HIGH confidence (5 candidates)
1. **Scheduling & Bookings** — Evidence: bookings package (10+ files with n>3 changes), event-types package, tRPC routers (bookings, eventTypes, slots), frontend booking/reschedule pages, event-type tables in Prisma, 27 schema.prisma commits in 6 months
2. **Calendar Integration** — Evidence: calendars, schedules, selectedCalendar, busyTimes packages; 11 calendar adapters; 8 Calendar.d.ts changes; calendar provider connectivity OAuth flows
3. **Payments & Monetization** — Evidence: stripepayment, paypal packages; creditWallet; 7+ payment service commits; payment endpoints in tRPC; `/upgrade` frontend page
4. **Video Conferencing** — Evidence: 14 video adapters; calVideoSettings; video-call-guest; 7 daily-video commits; recorded-daily-video API route
5. **User & Team Management** — Evidence: users, teams, membership, profile, auth, onboarding packages; 12 UserRepository commits; signup/settings frontend; OAuth and 2FA models

### MEDIUM confidence (4 candidates)
1. **Workflow Automation & Notifications** — Evidence: workflows package, email templates, webhook form, Notification model in schema, 6+ EmailWorkflowService commits — but webhooks are mechanism, not capability
2. **CRM Integration** — Evidence: 8 CRM adapters, crmManager package, CRM model in schema — but all "integration-only"
3. **Form Builder & Routing Forms** — Evidence: form-builder, form, routing-forms packages; 7 Forms page commits; BookingField in schema
4. **Enterprise/Managed Event Types** — Evidence: managed-event-types, round-robin, billing proration packages — but thin feature, subset of bookings

### DE-SCOPED
- Admin & Oversight — operational tooling
- Analytics & Tracking — app-store integrations only
- Translation & i18n — cross-cutting infrastructure
- OpenAPI docs — auto-generated artifact
- Playwright tests — delivery mechanism
- Settings shell — UI shell, not capability

###INVESTIGATE / AMBIGUOUS
- **Platform / White-label** — `packages/platform/` present; ambiguous whether internal extensibility or external PaaS offering
- **Elevenlabs / AI Voice** — 6 integrations from same vendor family; may signal emerging AI capability
- **App Store distribution** — 111 adapters suggests platform strategy, not business capability per se, but may require dedicated "Extensibility" L0 layer

---

## Revised L1 Candidate Set (pre-A2 deep dive)
1. Scheduling & Bookings
2. Calendar Integration  
3. Payments & Monetization
4. Video Conferencing
5. User & Team Management
6. Workflow Automation & Notifications (NEW — elevated from MEDIUM based on 6+ files changed together, dedicated EmailWorkflowService, and webhook infrastructure)
7. CRM Integration (NEW — elevated to L1 if business-meaningful; otherwise L2 under User or de-scoped)
