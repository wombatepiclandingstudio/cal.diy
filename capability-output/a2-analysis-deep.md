# Candidate Analysis — Deep Code Review

## Confirmed as L1 Capabilities
| # | Candidate | Confidence | Rationale |
|---|-----------|-----------|-----------|
| BC-001 | Scheduling & Bookings | HIGH | 18 co-changing files confirmed; packages/features/bookings core cluster; tRPC routers viewer/bookings, viewer/slots, viewer/eventTypes; frontend booking/reschedule/slots pages. Core differentiator of product. |
| BC-002 | Calendar Integration | HIGH | 8 Calendar.d.ts changes; 11 calendar app-store directories; OAuth-backed Calendar model; busyTimes, schedules, selectedCalendar packages. Heavy cross-package coupling. |
| BC-003 | Payments & Monetization | HIGH | 7 payment service commits; stripepayment/paypal packages; payment.services.generated.ts; Credits wallet; /upgrade page. Revenue boundary is clear. |
| BC-004 | Video Conferencing | HIGH | 14 video adapters; calVideoSettings; 7 daily-video commits; recorded-daily-video API; video-call-guest experience. Distinct external provider cluster. |
| BC-005 | User & Team Management | HIGH | 12 UserRepository commits; teams, membership, profile, auth, onboarding packages; OAuth/2FA models; signup/settings pages. Identity is gating capability. |
| BC-006 | Workflow Automation & Notifications | MEDIUM→HIGH | 6 EmailWorkflowService commits; webhooks/notifications packages; Notification model in schema; 6 base email template changes. mechanism=webhooks, but business meaning is event-driven automation. CONFIRM as L1. |

## Splits
| Original | Into | Reason |
|----------|------|--------|
| CRM Integration | CRM Sync, CRM Messaging | HubSpot/Salesforce/HubSpot are sync (data-push), Linear/Pipedrive are workflow (task mgmt). Different external contracts. Investigate further. |
| Video Conferencing | In-Meeting Experience, Meeting Provisioning | Meeting provisioning is booking sub-op; in-meeting is standalone experience split to keep BC-004 manageable in size. |

## Merges
| Candidates | Merged Into | Reason |
|-----------|-------------|--------|
| Form Builder & Routing Forms | Scheduling & Bookings | Booking fields and routing forms are event-type configurations — not standalone product. Code co-changes with event-types. |
| Enterprise / Managed Event Types | Scheduling & Bookings | Managed events, round-robin, reassignment, proration are enterprise SKUs of bookings, not separate domains. |
| Availability & Routing | Scheduling & Bookings | busyTimes, selectedSlots, schedules are ingestion layer for slot computation in bookings. |
| AI Voice integrations | Communication Extension | 6 AI voice vendors plus dialpad/fonio-ai suggest an emerging capability; merge into Communications L2 if confirmed, else DE-SCOPE as experimental. |
| Analytics integrations | Platform Telemetry | ga4/matomo/plausible/posthog/twipla/gtm/umami are app-store integrations, not native analytics. Platform-level instrumentation. |

## De-scoped (Not Business Capabilities)
| Candidate | Reason |
|-----------|--------|
| Admin & Oversight | Operational tooling, internal delivery channel. 10+ admin tRPC handlers but for platform ops, not customer-facing capability. |
| Translation & i18n | Cross-cutting infrastructure. i18n.json and i18n.lock are asset files, not logic. |
| OpenAPI / API Reference docs | docs/api-reference/v2/openapi.json is auto-generated from NestJS controllers. Not a capability. |
| Playwright e2e tests | Verification harness, not capability. |
| Settings Shell / Navigation | UI layout component. Changes co-occur with many modules because it wraps them. |
| App Store / Distribution | 111 adapters suggest platform strategy, but the *capability* is the set of integrations, not the marketplace itself. Each adapter is evaluated above. |

## Flagged for Investigation
| Candidate | Open Question |
|-----------|--------------|
| Platform / White-label | packages/platform/ presence + BookerPlatformWrapper.tsx suggest white-label offering. Is this a customer-facing product suite (e.g., "API for embedding Cal.com") or internal extensibility? Decide BC-007 vs. DE-SCOPE. |
| AI Voice / AI Communications | 6+ AI integrations (elevenlabs, fonio-ai, retell-ai, synthflow, greetmate-ai, monobot). Emerging capability or experimental adapters? Needs business review. |
| Routing Forms | 7 Forms.tsx commits; routing-forms package. Is this an assistant/chatbot or advanced booking pathing? If distinct from event-type form builder, split from BC-001. |
