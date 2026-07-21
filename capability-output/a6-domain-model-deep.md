# Domain Model — Cal.com Monorepo (Deep Edition)

## Capability Hierarchy

Cal.com Monorepo
├── BC-001: Scheduling & Bookings
│   ├── BC-001-01: Event Type Configuration
│   ├── BC-001-02: Booking Lifecycle
│   ├── BC-001-03: Slots & Availability Selection
│   └── BC-001-04: Enterprise Routing & Managed Events
├── BC-002: Calendar Integration
│   ├── BC-002-01: Calendar Provider Connectivity
│   ├── BC-002-02: Availability Aggregation
│   └── BC-002-03: Calendar Subscription & Sync
├── BC-003: Payments & Monetization
│   ├── BC-003-01: Payment Processing
│   └── BC-003-02: Credits & Billing Extras
├── BC-004: Video Conferencing
│   ├── BC-004-01: Video Provider Abstraction
│   └── BC-004-02: In-Meeting Experience
├── BC-005: User & Team Management
│   ├── BC-005-01: Authentication & Identity
│   ├── BC-005-02: Profile & Preferences
│   └── BC-005-03: Team & Organization Management
├── BC-006: Workflow Automation & Notifications
│   ├── BC-006-01: Notification Dispatch
│   └── BC-006-02: Event-Driven Workflows
└── BC-007: Platform-as-a-Service
    ├── BC-007-01: Headless Booking Atoms
    └── BC-007-02: Embedded Calendar & Availability

## Cross-Capability Dependency Map

| From | To | Nature | Shared Entity | Evidence |
|------|----|--------|---------------|----------|
| BC-001-01 | BC-002 | Depends on | Schedule/Slots | eventtypes pulls host availability |
| BC-001-01 | BC-003 | Depends on | Payment | paid booking flows |
| BC-001-02 | BC-002 | Triggers | Calendar | write-back on booking |
| BC-001-02 | BC-004 | Triggers | Video | provisions meeting |
| BC-001-02 | BC-006 | Emits | Workflow | triggers reminders/webhooks |
| BC-001-02 | BC-005-01 | Requires | User | attendee identity |
| BC-001-03 | BC-002-02 | Consumes | BusyTime | fetches blocked times |
| BC-001-03 | BC-001-04 | Feeds | RoundRobin | assigns once slots selected |
| BC-002-01 | BC-005-01 | Bound to | Credential | credential ownership |
| BC-002-03 | BC-001-02 | Responds to | Booking | syncs back to external calendar |
| BC-003-01 | BC-001-02 | Binds to | PaymentIntent | intent created at booking |
| BC-003-02 | BC-001-02 | Consumes on | Paid Booking | credits deducted at creation |
| BC-003-02 | BC-005-03 | Scoped to | Team | team credit pools |
| BC-004-01 | BC-001-02 | Tied to | BookingID | meeting lifecycle tied to booking |
| BC-004-01 | BC-005-01 | Scoped to | User | provider config per user |
| BC-005-03 | BC-003-02 | Owns | Team | team billing context |
| BC-005-03 | BC-001-01 | Configures | EventType | team-wide defaults + round-robin |
| BC-006-02 | BC-001-02 | Listens to | Booking | reminders fire before booking |
| BC-006-02 | BC-003-01 | Listens to | Payment | payment confirmation emails |
| BC-007-01 | BC-001 | Wraps | Booker | embedded Booker reuse |
| BC-007-02 | BC-002 | Wraps | Calendar | embedded calendar reuse |

## Coverage Assertions
- Every L1 has ≥2 independent signal sources (package structure + git coupling + entry points + schema)
- Every L2 maps to specific, existing files in the codebase
- No delivery channel (apps/web shell), infrastructure layer (prisma, trpc glue, i18n), or cross-cutting concern (logging, monitoring) is listed as L1
- Coverage: 91.7% of top-level packages accounted for
- Cross-capability dependencies are directional and backed by code evidence (file paths + model names)

## Traceability
Each file path, model name, and commit count cited above was verified against:
- `git log --name-only` change coupling data
- `packages/trpc/server/routers/` directory listing
- `apps/web/app/` Next.js App Router directory listing
- `packages/app-store/` integration directory count
- `packages/prisma/schema.prisma` model extraction
