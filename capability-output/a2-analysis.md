# Candidate Analysis

## Confirmed as L1 Capabilities
| # | Candidate | Confidence | Rationale |
|---|-----------|-----------|-----------|
| BC-001 | Scheduling & Bookings | HIGH | 50+ packages, dedicated event-types domain, frontend booking/reschedule pages, core product differentiator |
| BC-002 | Calendar Integration | HIGH | 10+ dedicated packages, 4+ app-store calendar adapters, slots/availability sub-domain, heavy coupling with bookings |
| BC-003 | Payments & Monetization | HIGH | Stripe/PayPal adapters, credits system, payment services, subscription flows, clear revenue boundary |
| BC-004 | Video Conferencing | HIGH | 15+ video adapters, calVideoSettings, dedicated guest experience, external dependency cluster |
| BC-005 | User & Team Management | HIGH | users/teams/membership/profile packages, auth cluster, organization tables, identity boundary |

## Splits
| Original | Into | Reason |
|----------|------|--------|
| Form Builder & Booking Fields | Booking Configuration, Public Forms | Form builder serves two distinct audiences: event creators configuring booking fields, and standalone form builders |
| CRM & Sales Automation | CRM Integration Layer, Pipeline Automation | HubSpot/Salesforce/Linear share adapter pattern; Linear is task management, not CRM — split needed |

## Merges
| Candidates | Merged Into | Reason |
|-----------|-------------|--------|
| Email & Notifications, Webhooks | Communication & Events | Notifications package handles email/in-app/webhooks; webhooks is delivery mechanism, not separate domain |
| Availability & Routing | Scheduling & Bookings | Availability is an input to bookings; selectedSlots/slots are booking sub-operations |
| Auth & Security | User & Team Management | OAuth/API-keys/bot-detection are access control facets of identity management |

## De-scoped (Not Business Capabilities)
| Candidate | Reason |
|-----------|--------|
| Admin & Platform Oversight | Operational tooling, delivery channel for internal users |
| Translation & i18n | Cross-cutting concern, infrastructure-level localization |
| Analytics & Tracking | If present, belongs under platform telemetry, not a customer-facing capability |

## Flagged for Investigation
| Candidate | Open Question |
|-----------|--------------|
| App Store / Integrations | Is this a capability or an extensibility platform? 150+ adapters suggest platform feature, not business capability per se. Need to verify if it generates revenue/differentiation or is purely distribution. |
| Scheduling / OOO | 5 packages, unclear if standalone capability or part of user availability management |
