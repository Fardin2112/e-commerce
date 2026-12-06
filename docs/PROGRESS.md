# Project progress

Updated: 2026-10-16 (Asia/Calcutta)

## Confirmed user goals
- Move beyond one year of full-stack CRUD experience into backend engineering and system design.
- Understand why systems behave as they do, especially security, load failures, caching, large datasets, and AI support.
- Receive an ordered roadmap with technology choices, reasons, and alternatives.
- Preserve project context across chats without repeating the original request.
- Test backend load without paying for servers; use a local-first learning setup.

## Current state
- Planning only; no application code or dependencies installed.
- Created AGENTS.md for working instructions and docs/ROADMAP.md for the proposed learning plan.
- No tests or benchmarks have run; no infrastructure or cloud services have been created.
- Added docs/FIRST-TASK.md with proposed product defaults, initial catalog schema, API contract, and the first SQL exercise. This is a design draft, not implemented functionality.

## Proposed direction
- Single-store e-commerce backend, initially a modular monolith.
- Node.js + TypeScript + Express + PostgreSQL; SQL-first learning.
- Redis, BullMQ, scaling, and AI support introduced in later milestones.
- These are recommendations; the user has not yet confirmed detailed product rules or tooling choices.

## Next small step
Use docs/FIRST-TASK.md for the first learning session: review the proposed defaults, draft the categories/products CREATE TABLE statements and listing SELECT, and explain the constraints. Then implement one database-backed listing endpoint. Milestone 0 remains in progress until the design is discussed; do not scaffold every roadmap phase at once.

## Open choices
- Learning cadence and weekly available time.
- Single store/bookstore recommendation versus another preferred product domain.
- SQL-first node-postgres recommendation versus an ORM preference.
- Payment provider when that milestone becomes relevant. Paid hosting is deferred; load testing should use existing local hardware.

## Milestones
- [ ] 0. Requirements and invariants
- [ ] 1. Catalog vertical slice and baseline observability
- [ ] 2. Identity and access control
- [ ] 3. Inventory, orders, and payment failure handling
- [ ] 4. Query performance and large datasets
- [ ] 5. Redis caching and shared rate limits
- [ ] 6. Reliable background processing
- [ ] 7. Overload diagnosis and horizontal scaling
- [ ] 8. AI support with enforced access boundaries
- [ ] 9. Deployment, recovery, and operational verification
