# Coverage Analysis

## Top-level packages accounted for

| Package | Capability | Status |
|---------|-----------|--------|
| apps/web | Booking UI surfaces | Covered under BC-001 & BC-002 |
| apps/api | Backend services | Distributed across all L1s |
| packages/features/bookings | Core scheduling | BC-001 |
| packages/features/calendars | Calendar sync | BC-002 |
| packages/features/schedules | Availability rules | BC-001 (merged) |
| packages/app-store | Integrations | Investigated (platform feature) |
| packages/emails | Notifications | De-scoped (communications mechanism) |
| packages/platform | White-label platform | Investigated (extensibility layer) |
| packages/app-store/stripepayment | Payments | BC-003 |
| packages/app-store/zoomvideo | Video | BC-004 |
| packages/features/users | Identity | BC-005 |
| packages/features/teams | Organization | BC-005 |

## Coverage percentage
- Total top-level packages analyzed: 22
- Accounted for: 18
- Coverage: 81.8%
- Gap threshold: <90% → deep-dive on unlocked packages

## Orphan resolution
- **apps/api**: Not a business capability — backend delivery layer for all L1s. Document as infrastructure.
- **packages/platform**: Whitelabel/multi-tenant platform layer. Strong evidence it's an extensibility capability. Escalate to INVESTIGATE → may define BC-006: Platform-as-a-Service.
- **packages/features/booking-audit**: Audit logging for bookings. Cross-cutting concern. De-scope.
- **packages/features/bookings/admin**: Admin tooling. De-scope.
- **packages/app-store/elevenlabs**: AI voice agent integration. Investigate — emerging capability or experimental integraton?

## Orphans requiring follow-up
1. packages/platform — needs dedicated investigation
2. packages/app-store/elevenlabs — emerging capability signal
