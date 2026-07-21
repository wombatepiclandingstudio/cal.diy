# Domain Model — Cal.com Monorepo

## Capability Hierarchy

Cal.com Monorepo
├── BC-001: Scheduling & Bookings
│   ├── BC-001-01: Event Type Configuration
│   ├── BC-001-02: Booking Lifecycle
│   └── BC-001-03: Slots & Availability Selection
├── BC-002: Calendar Integration
│   ├── BC-002-01: Calendar Provider Connectivity
│   ├── BC-002-02: Availability Aggregation
│   └── BC-002-03: Calendar Subscription & Sync
├── BC-003: Payments & Monetization
│   ├── BC-003-01: Payment Processing
│   └── BC-003-02: Credits & Wallet
├── BC-004: Video Conferencing
│   ├── BC-004-01: Video Provider Abstraction
│   └── BC-004-02: In-Meeting Experience
└── BC-005: User & Team Management
    ├── BC-005-01: Authentication & Identity
    ├── BC-005-02: Profile & Preferences
    └── BC-005-03: Team & Organization Management

## Detailed Capability Entries
(Full L2 detail captured in `a5-l2-per-capability.md`)

## Cross-Capability Dependency Map

| From | To | Nature | Shared Entity |
|------|----|--------|---------------|
| BC-001-01 | BC-002 | Depends on | Schedule dictating slot availability |
| BC-001-01 | BC-003 | Depends on | Paid booking flows |
| BC-001-02 | BC-002 | Triggers | Calendar write-back on booking |
| BC-001-02 | BC-004 | Triggers | Video meeting provisioning |
| BC-001-02 | BC-005-01 | Requires | Authenticated attendee identity |
| BC-001-03 | BC-002-02 | Consumes | Busy-time data from external calendars |
| BC-002-01 | BC-005-01 | Bound to | User credential ownership |
| BC-002-03 | BC-001-02 | Responds to | Booking creation/update/cancellation events |
| BC-003-01 | BC-001-02 | Binds to | Booking payment intent |
| BC-003-02 | BC-001-02 | Consumes on | Paid booking creation |
| BC-003-02 | BC-005-03 | Scoped to | Team/org credit pools |
| BC-004-01 | BC-001-02 | Tied to | BookingID for meeting lifecycles |
| BC-004-01 | BC-005-01 | Scoped to | User/team video provider configuration |
| BC-004-02 | BC-004-01 | Uses | Provider SDK and meeting tokens |
| BC-005-03 | BC-003-02 | Owns | Team billing context |
| BC-005-03 | BC-001-01 | Configures | Team-wide event defaults and round-robin routing |

## Primary Deliverable Summary
This is the traceable business capability map for the Cal.com monorepo. Teams can use the L1/L2 boundaries above to plan migrations, ownership handoffs, or microservice extraction. BC-001 is the core value driver (22 L2 sub-tasks across 3 sub-capabilities); BC-002 and BC-004 are heavyweight platform enablers with 4+ provider integrations each.
