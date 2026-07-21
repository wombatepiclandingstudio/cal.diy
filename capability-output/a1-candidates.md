# Capability Candidates — Cal.com Monorepo

## HIGH confidence (6 candidates)
1. **Scheduling & Bookings** — Evidence: packages/features/bookings, apps/web booking/page.tsx, apps/web/reschedule/, 50+ booking-related packages, eventtypes domain
2. **Calendar Integration** — Evidence: packages/features/calendars, packages/features/schedules, packages/features/busyTimes, googlecalendar/office365calendar/zohocalendar app-store adapters, ical support
3. **User & Team Management** — Evidence: packages/features/users, packages/features/membership, packages/features/teams, packages/features/profile, orgs tables inferred from membership
4. **Payments & Monetization** — Evidence: packages/app-store/stripepayment, packages/app-store/paypal, packages/features/credits, payment.services.generated.ts, 20+ payment-related directories
5. **Video Conferencing** — Evidence: packages/app-store/zoomvideo, packages/app-store/dailyvideo, packages/features/video-call-guest, calVideoSettings, video.adapters.generated.ts, conferencing/
6. **Email & Notifications** — Evidence: packages/emails, packages/features/notifications, packages/app-store/sendgrid, packages/app-store/intercom, webhooks/

## MEDIUM confidence (5 candidates)
1. **Availability & Routing** — Evidence: packages/features/availability, packages/features/selectedSlots, packages/features/slots, busyTimes — strong package signal but entry points overlap with bookings
2. **App Store / Integrations** — Evidence: packages/app-store/* (150+ integrations), _appRegistry.ts — huge footprint but spans many distinct third-party services
3. **Form Builder & Booking Fields** — Evidence: packages/features/form-builder, packages/features/form, event-type app cards — cohesive but may be subset of bookings
4. **CRM & Sales Automation** — Evidence: packages/features/crmManager, packages/app-store/pipedrive-crm/salesforce/hubspot/closecom — coherent set but thin compared to core
5. **Auth & Security** — Evidence: packages/features/auth, packages/features/oauth, packages/features/api-keys-legacy, bot-detection, blocklist — clear domain but infrastructure-adjacent

## LOW confidence (4 candidates)
1. **Analytics & Tracking** — Evidence: packages/app-store/ga4/matomo/plausible/posthog — app-store integrations, unclear if platform-native analytics capability
2. **Admin & Platform Oversight** — Evidence: packages/features/bookings/admin pathways, deployment/ — operational tooling, boundary unclear
3. **Translation & i18n** — Evidence: packages/features/translation, i18n.json/i18n.lock — cross-cutting concern vs dedicated feature
4. **Scheduling / OOO** — Evidence: packages/features/ooo, travelSchedule — small packages, unclear if standalone capability or part of user management

## Signal source summary
- Package structure: 22+ top-level packages analyzed, 15+ business-significant
- Database schema: skipped
- Backend entry points: tRPC routers, Next.js API routes, webhooks observed
- Frontend entry points: 25+ app routes in apps/web/app, booking/reschedule/embed pages
- Change coupling: skipped
