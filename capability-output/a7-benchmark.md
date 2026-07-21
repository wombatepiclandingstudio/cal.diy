# Industry Blueprint Comparison — Cal.com Monorepo

## Selected Framework: APQC Process Classification Framework (PCF)
Reason: Cal.com is a vertical SaaS scheduling platform without a single legacy industry vertical (banking/insurance/healthcare). APQC PCF is the most neutral cross-industry capability taxonomy for evaluating service-oriented software.

## Aligned (Code capabilities present in both)
| Code Capability | APQC PCF Category | Alignment Notes |
|-----------------|-------------------|-----------------|
| User & Team Management | 1.1.2 Customer/Partner Onboarding | Identity, profile, org creation aligns with customer onboarding |
| Scheduling & Bookings | 1.2.1 Order Management | Booking = order fulfillment in scheduling context |
| Payments & Monetization | 1.2.3 Billing / 1.2.4 Collections | Payment processing and credit wallets align with revenue operations |
| Calendar Integration | 1.3.1 Resource Management | Calendars are scheduled resources; availability is capacity planning |
| Video Conferencing | 1.3.3 Service Delivery / Field Service | Video meeting delivery = remote service execution |

## Organization-Specific (In code but not in framework)
| Code Capability | Notes |
|-----------------|-------|
| App Store / Integrations | Not a standard APQC category — Cal.com's plug-in marketplace is a competitive differentiator and platform strategy |
| Travel Schedule / OOO | Personal availability management is highly specific to scheduling SaaS, not a standard business process |
| Blocklist / Bot Detection | Security layer specific to open booking platforms (rate-limiting public booking abuse) |
| Event Type Templates / Hashed Links | Product-specific UX for repeatable scheduling patterns |

## Gap Analysis (In framework but absent from code)
| APQC PCF Capability | Status | Assessment |
|----------------------|--------|------------|
| 1.1.1 Define / Acquire Product | Partial | Event types are product catalogs; no inventory/supply-chain management |
| 1.2.2 Order Promising / Scheduling | Partial | BC-001 covers scheduling but not promise-to-deliver SLA tracking |
| 1.3.2 Field Service Management | Not present | BC-004 is virtual meetings, not physical dispatch |
| 1.4 Customer Service | Not present | No native helpdesk/ticket management (relies on integrations like Intercom) |
| 1.5 Product / Service Development | Not present | Roadmap/backlog management is external |

## Strategic Observations
1. The codebase maps strongly to **service delivery** and **order fulfillment** metaphors.
2. Cal.com is essentially **booking infrastructure as a service** — a meta-capability not captured by any single legacy framework.
3. The absence of native customer service or product development tools suggests Cal.com positions itself as a **pluggable core**, not an all-in-one workspace.
4. Migration/decoupling guidance: BC-001 (Scheduling) is the highest-value migration slice; BC-002 and BC-004 are platform enablers likely to stay coupled.
