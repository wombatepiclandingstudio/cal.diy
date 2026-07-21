# Industry Blueprint Comparison — Cal.com Monorepo (Deep Edition)

## Selected Framework: APQC Process Classification Framework (PCF) v7.2
Reason: Cal.com is a vertical SaaS scheduling platform without a single legacy industry vertical. APQC PCF is the most neutral cross-industry capability taxonomy for evaluating service-oriented software. The 7.2 version aligns closely with service fulfillment workflows.

## Aligned (Code capabilities present in both)
| Code Capability | APQC PCF Category | Alignment Strength | Evidence |
|-----------------|-------------------|-------------------|----------|
| User & Team Management | 1.1.2 Customer/Partner Onboarding | Strong | User, Membership, Onboarding packages + OAuth/2FA |
| Scheduling & Bookings | 1.2.6 Order Fulfillment / Appointment Scheduling | Very Strong | 18 co-changing booking files, dedicated service layer |
| Payments & Monetization | 1.3.2 Billing / 1.3.4 Collections | Strong | Stripe/PayPal + CreditWallet + Invoice model |
| Calendar Integration | 1.2.3 Resource Scheduling | Strong | CalendarProvider OAuth + busy-time aggregation + ics sync |
| Video Conferencing | 1.3.7 Service Delivery (Remote) | Moderate | Video provider abstraction + in-meeting experience |
| Workflow Automation | 1.4.1 Event Management / Notification | Moderate | EmailWorkflowService + Webhook + Notification models |

## Organization-Specific (In code but not in APQC)
| Code Capability | Notes |
|-----------------|-------|
| Platform-as-a-Service (BC-007) | Embeddable booking atoms are Cal.com-specific moat; no APQC equivalent |
| Enterprise Round-Robin (BC-001-04) | Managed event reassignment is SaaS-specific advanced routing |
| Travel Schedule / OOO | Personal availability management is unique to scheduling SaaS |
| Hashed Links / Deep Links | UX innovation for repeatable scheduling markets |
| Blocklist / Bot Detection | Security layer specific to public booking platforms (open rate abuse) |
| 111-App Integration Store | Vertical SaaS marketplace strategy not captured by legacy frameworks |

## Gap Analysis (APQC capabilities absent from code)
| APQC PCF Capability | Status | Assessment |
|---------------------|--------|------------|
| 1.1.1 Define Product / Service Catalog | Partial | Event types act as catalog; no inventory/stock management |
| 1.2.1 Order Entry / Intake | Partial | Booking creation = order intake, but not a generic intake framework |
| 1.2.4 Order Promising / Commitment | Partial | Slot reservation is a form of promise; no SLA guarantee layer |
| 1.4.2 Customer Service | Not present | No native helpdesk/ticketing (relies on Intercom integration) |
| 1.5. Product Development | Not present | Roadmap/backlog management is external (Linear integration) |
| 1.6. Human Capital Management | Not present | No HR/payroll (delegated to HRIS) |

## Strategic Implications for Modernization
1. **Highest-value migration slice:** BC-001 (Scheduling & Bookings) is the core revenue engine and highest-change cluster. Isolating it from the monorepo provides maximum value.
2. **Tightly coupled platform enablers:** BC-002 (Calendar) and BC-004 (Video) are enablers deeply coupled to BC-001 via BookingID and UserID. Decouple via event contracts, not databases.
3. **Emerging capability:** BC-006 (Workflow Automation) and BC-007 (Platform-as-a-Service) are strategic differentiators; invest here for defensibility.
4. **Vertical-specific layer to preserve:** App Store (111 integrations) is the moat. Extract as L0 platform layer, not as business capability.
