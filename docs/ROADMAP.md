# Backend engineering through e-commerce

## Objective and project choice

Build engineering judgment: understand how requests consume resources, enforce business invariants, investigate failure, and explain measured trade-offs. A working feature is the beginning; evidence that it behaves correctly under concurrency and failure is the learning outcome.

Recommendation: a single-store commerce backend, optionally a bookstore, with a flash-sale scenario and later AI customer support. This gives a coherent reason to study read-heavy catalogs, private orders, inventory races, payment retries, asynchronous delivery, and overload. Avoid marketplace payouts, multiple sellers, delivery routing, tax engines, and a polished frontend in the initial scope.

Alternatives:

| Domain | Especially good for | Limitation for this learning goal |
| --- | --- | --- |
| E-commerce | Broad coverage of reads, transactions, security, queues, and payments | Scope must be controlled |
| Ticket booking | Contention, reservations, expiry, flash crowds | Narrower product scope; very good concurrency specialization |
| Multi-tenant SaaS | Tenant isolation, permissions, audit trails, billing | Less natural inventory/concurrency learning |
| Chat platform | Connections, ordering, fan-out, presence | Less emphasis on relational transactions |

No project or stack guarantees mastery. The differentiator is the experiments and explanations you produce.

## Proposed technology choices

These recommendations fit existing Node/Express knowledge; they are not universal rankings.

| Concern | Start with | Why for this project | Alternative and when |
| --- | --- | --- | --- |
| Runtime/language | Supported Node.js LTS + strict TypeScript | Build on existing skills; types make contracts easier to maintain | Java/Go later if role requirements or measured CPU needs justify another language |
| HTTP framework | Express | Already familiar; focus learning time on backend behavior | Fastify for its schema-oriented approach; NestJS for stronger framework conventions |
| Database | PostgreSQL | Relationships, constraints, transactions, query plans | MySQL is also suitable; MongoDB when document access patterns justify its model |
| Data access | node-postgres (pg), parameterized SQL, versioned SQL migrations | Makes joins, transactions, and query costs visible | Drizzle for a typed SQL-oriented workflow; Prisma for higher-level ORM productivity |
| Input/contracts | Zod + OpenAPI | Validate untrusted runtime input and document API behavior | JSON Schema/Ajv; TypeScript alone cannot validate incoming JSON |
| Identity | Opaque server-side sessions, initially stored in PostgreSQL | Revocation/logout and browser security remain explicit | Redis session storage later; OIDC provider for production identity; JWT when client/service requirements justify it |
| Tests | Vitest + Supertest + real test PostgreSQL | Service/API checks plus actual transaction behavior | Jest; infrastructure-backed tests remain necessary either way |
| Caching | Redis, after a baseline | Shared cache, TTLs, atomic counters | Process memory only for deliberately disposable per-instance data; HTTP/CDN caching for public content |
| Background jobs | BullMQ + dedicated Redis deployment for durable jobs | Fits Node; retries, scheduling, and separate workers | RabbitMQ/SQS for different routing/managed operations requirements |
| Logging/metrics | Pino early; metrics and OpenTelemetry incrementally | Correlate requests and distinguish application/database/provider time | Other structured logging and metrics stacks are fine |
| Load testing | k6 | Repeatable arrival/concurrency workloads and latency thresholds | autocannon for quick HTTP endpoint tests |
| Infrastructure | Docker Compose locally; one cloud host initially | Reproducible dependencies and manageable operations | Managed containers/database for reduced operational burden |
| AI support | Provider adapter and narrow server-enforced tools | Learn streaming, cost, latency, retrieval, and access boundaries | Start with FAQ retrieval without an LLM; choose a model/provider against an evaluation set |

Choose concrete supported versions at implementation time. Introduce Kafka only if independent consumers and durable replay requirements warrant it. Do not add Kubernetes, sharding, or microservices just to list them on a resume.

## Architecture

Start with one API process and PostgreSQL. Organize code by business module: identity, catalog, inventory, orders, payments, notifications, support. Inside modules, keep request validation/transport, business logic, and database access clear without creating empty abstraction layers.

Later architecture: clients -> reverse proxy/load balancer -> API instances -> PostgreSQL and Redis; separate workers consume jobs; external payment/email/AI providers sit behind bounded integrations.

The API and worker can share a repository and business modules while running as separate processes. Each API instance can use shared sessions; that does not require JWT. Transaction boundaries should follow business operations, even when several modules participate.

## Milestone 0: Define what correct means

Deliver a one-page product brief, endpoint sketch, schema diagram, and initial decision record before scaffolding everything.

Suggested initial rules: one store, one currency, customer/admin roles, one inventory location, fixed-price products, no seller payouts. Treat these as proposed defaults.

Write invariants:
- Stock cannot become negative.
- Customers can access only their own private order data.
- Order totals are computed on the server from authoritative prices.
- Retrying a checkout key does not create another order; the same key with a different payload is rejected.
- Payment/order transitions remain valid under duplicate and out-of-order callbacks.

Define target workloads as hypotheses: catalog read mix, checkout rate, dataset size, hot products, and burst shape. State latency/error objectives with hardware and workload attached. Registered users alone are not a capacity specification.

Exit: explain one browse-to-order flow and its failure cases without naming technologies as substitutes for behavior.

## Milestone 1: One complete catalog slice

Build category/product schema and migrations, seed data, a paginated product listing, product detail, validation, bounded page sizes, stable sorting, parameterized SQL, and centralized error responses. Use a deterministic secondary sort key such as ID.

Add request IDs, structured logs, request-duration measurements, database pooling, configuration validation, health endpoints, and graceful shutdown as the project takes shape. Keep catalog writes behind admin authorization once added; local seeds are enough before identity exists.

Suggested initial routes:
```
GET /api/v1/products?category=books&limit=20&sort=price_asc
GET /api/v1/products/:id
GET /api/v1/categories
GET /api/v1/categories/:slug
```

Exit: one request flows through validation -> service -> SQL -> bounded response; empty/invalid inputs have documented behavior. Run API integration checks against a real test database.

## Milestone 2: Identity and access control

Implement registration, password hashing, login/logout, session expiry and rotation, account access, customer/admin roles, ownership checks, reset tokens, and login abuse limits. Session secrets and reset tokens need appropriate storage and lifecycle handling.

Use HttpOnly cookies, Secure in HTTPS deployments, and an explicit SameSite policy. Define CORS and CSRF behavior around the actual frontend/API origin layout. CORS does not authorize a request. Authorization belongs on every protected server operation, including future AI tools.

Exit: integration tests prove unauthenticated access fails, customers cannot perform admin writes, customer A cannot read customer B's order, expired sessions fail, and logout invalidates the session. Implement the order ownership case when orders land in milestone 3.

## Milestone 3: Orders, inventory, and payments

Build carts or direct checkout, orders, order_items with price snapshots, integer minor currency units or appropriate exact decimals, inventory changes, and idempotency records. Add database constraints supporting the invariants.

Learn atomic conditional updates or row locks, transaction rollback, deadlocks and bounded retries. For multiple line items, use one transaction and a consistent lock ordering.

First experiment: send concurrent attempts against one remaining item. Prove one successful purchase and no negative stock. Then retry the same checkout key concurrently and prove one order.

Integrate a payment sandbox only after the local order flow is correct. Model pending/paid/failed/canceled states and, if needed, stock reservation expiry. Verify webhook signatures and deduplicate events. A database transaction cannot atomically cover an external payment provider; use provider idempotency plus reconciliation and deliberate compensation rules. Do not hold database locks while waiting on the provider.

Exit: tests cover last-item contention, rollback, duplicate requests, duplicate callbacks, and payment success followed by a lost response. Document remaining edge cases.

## Milestone 4: Large datasets and SQL performance

Generate at least 100,000 realistic products and a separate substantial order dataset. Include skew: popular categories/products, different customer order counts, and varied timestamps. Row count alone does not imply realistic load.

Study EXPLAIN (ANALYZE, BUFFERS), sequential/index scans, composite index order, selectivity, N+1 queries, joins, projections, and connection-pool wait time. Remember that EXPLAIN ANALYZE executes the query; use a safe test environment for mutations.

Compare shallow/deep offset pagination with keyset pagination. A cursor must preserve filters and deterministic sorting; it does not automatically provide a snapshot of a changing dataset. Avoid fetching all rows to filter in JavaScript. Avoid expensive total counts when the product does not need them.

Exit: record plans and timings before/after an index on the same dataset, plus its write/storage trade-off. For long reports/exports, introduce bounded streaming or asynchronous generation when required; do not solve them with huge API responses.

## Milestone 5: Caching and shared rate limits

Implement cache-aside for product details first: lookup cache -> on miss read PostgreSQL -> cache with TTL. Define cache keys, invalidation after committed writes, and a measurable freshness window. Learn stampede prevention and its cross-instance behavior. TTL alone is not a complete consistency design; explicitly test a read/write race that could repopulate stale data.

Keep checkout price and inventory validation authoritative in PostgreSQL. Add list caching only after understanding key cardinality and invalidation. Do not share personalized responses under public cache keys.

Experiment with cold cache, warm cache, hot-key expiry, updates, and Redis outage. Bound cache timeouts and database fallback load so a cache outage does not overwhelm PostgreSQL. Add atomic shared rate limits with explicit outage policies; cache failure and authentication/rate-limit failure may require different policies.

Exit: compare latency, DB query rate, hit ratio, errors, and memory under an identical workload with caching off/on. State when caching helped and when it did not.

## Milestone 6: Reliable asynchronous work

Persist order changes and an outbox event in the same PostgreSQL transaction. A relay publishes to BullMQ; make relay and worker retries safe. Avoid the failure gap between committing an order and separately enqueueing its notification.

Add email, notification history, preferences, retries with backoff/jitter, job timeouts, failed-job inspection, and safe replay. Separate cache eviction policy from durable queue requirements. Track queue age as well as length.

Treat processing as at-least-once. A worker can send an email and die before recording completion. Use provider idempotency where supported and document residual duplicate risk; a database flag alone cannot guarantee exactly-once external delivery.

Exit: kill the worker mid-job, restart it, simulate provider outages, and show orders remain correct and pending work recovers. Add SSE for one-way notifications; choose WebSockets if bidirectional interaction needs them.

## Milestone 7: Understand overload and scale

Budget constraint: no paid servers for load testing. Start with the API, PostgreSQL, optional Redis, and local k6 on existing hardware. Increase load gradually and monitor the load generator as well as the backend because they share CPU and memory. Use a second existing computer on the LAN for generation if available. Container resource limits can make bottlenecks reproducible but do not reproduce a particular cloud server. Use local fake payment/email/AI providers under heavy load to avoid charges and external side effects. Local experiments establish behavior on this hardware, not global production capacity. Paid deployment in milestone 9 is deferred unless the user changes this constraint.

Run controlled load against your own test environment. Increase arrival rate in stages; include steady, spike, and soak tests. Verify the load generator itself is not saturated. Measure achieved throughput, p50/p95/p99, errors, timeouts, CPU, memory, event-loop delay, pool wait time, query latency, and queue age.

Investigate separately: CPU-bound JavaScript, large JSON serialization, memory growth, exhausted DB connections, slow queries, lock contention, and slow external services. An async function does not make CPU work non-blocking. Queues absorb bursts only while capacity and acceptable delay permit; persistent overload creates an increasing backlog.

Introduce timeouts, bounded concurrency, payload limits, backpressure, and load shedding as justified. Isolate CPU-heavy tasks in workers when measured. Add a reverse proxy and two API instances with shared sessions, rate limits, and queues. Budget total DB connections across all instances.

Exit: explain the first measured bottleneck, show one targeted improvement, and show behavior when an instance dies. Do not assume doubling API instances doubles throughput.

## Milestone 8: AI support

Begin with policy/FAQ retrieval and an authenticated order-status tool. Persist conversations with ownership checks. Enforce authorization on the server even if the model supplies an order ID; model instructions are not an access-control boundary.

Use SSE/HTTP streaming initially if only answer streaming is needed. Add cancellation, provider timeouts, token/output budgets, per-user quotas, transcript retention rules, and human handoff. Restrict retrieved customer data to the authenticated scope. Treat retrieved content and model output as untrusted.

Keep refunds/cancellations out of the first version; later actions require normal business validation and explicit confirmation. Evaluate retrieval quality before adding vector infrastructure; consider pgvector only if semantic retrieval is useful.

Exit: an evaluation set covers correct answers, missing information, provider outage, prompt injection, and attempts to access another user's order. Measure response latency and cost per resolved question alongside correctness.

## Milestone 9: Deploy and recover

Introduce local Docker Compose early if useful; deploy a small private/staging vertical slice before the final milestone to catch configuration problems. Here, complete operational readiness: HTTPS, secret management, migration strategy, CI, deployment rollback, liveness/readiness checks, structured dashboards, alerts, and tested backup restoration.

On AWS, a small EC2 deployment is an operations-learning option; a managed PostgreSQL service trades cost for reduced database operations. Select services after setting a budget. Compose reproduces services but does not by itself provide host-level high availability.

Exit: conduct database/Redis/provider/worker/API failure drills in staging. Restore a backup into a fresh database, verify the data, and document recovery time and data-loss expectations. State limitations honestly before calling the project production-ready.

## How to interpret the URL question

`/api/v1/categorie=book` is a literal path; the equals sign does not create a query parameter. A query begins with `?`.

- `/api/v1/products?category=books`: a filtered product collection.
- `/api/v1/categories/books`: a category resource, by your API contract.
- `/api/v1/categories/books/products`: products belonging to that category.

The last route and filtered product route can run the same SQL. Path versus query does not inherently make a large dataset faster. Indexes, selectivity, sorting, pagination, response size, and cache behavior are the relevant performance decisions. Allowlist SQL sort identifiers; parameters protect values, not arbitrary SQL identifiers.

## Professional workflow and evidence

For each milestone:
1. State the user need, invariants, and acceptance criteria.
2. Sketch request/data flow and failure cases.
3. Record a short decision: context, choice, alternatives, consequences, revisit trigger.
4. Implement one vertical slice.
5. Verify correctness and security before measuring speed.
6. Run a controlled experiment, changing one factor at a time.
7. Explain the outcome and update progress.

Experiment records should include commit/version, hardware/resources, dataset/distribution, configuration, workload, duration, warm-up, repeated runs, p50/p95/p99, throughput, errors, resource metrics, and limitations. Separate hypotheses from results. Synthetic load shows behavior under that test, not proof of serving millions of real users.

Treat the earlier 10-12 week estimate as a possible first-pass plan, not a mastery deadline. Move forward when you can explain and verify the milestone. Revisit the schedule after a few sessions reveal available time and depth.

## Working with Codex

AGENTS.md carries stable project instructions. PROGRESS.md carries current state. This roadmap carries the proposed sequence. Future chats in this repository can use these files; unrelated chats may need them attached or referenced.

Useful prompts:
- "Continue from docs/PROGRESS.md. Teach me the next milestone and give me one implementation task."
- "Review my implementation for correctness, concurrency, security, and failure behavior. Explain the reasoning."
- "Implement this milestone with me, explaining each significant design choice."
- "Help design an experiment; do not invent performance results."
- "Interview me on the trade-offs in the feature we just built."

## Primary references

- Codex project instructions: https://learn.chatgpt.com/docs/agent-configuration/agents-md
- Node.js event loop and worker pool: https://nodejs.org/learn/asynchronous-work/dont-block-the-event-loop
- PostgreSQL indexes: https://www.postgresql.org/docs/current/indexes.html
- Redis cache-aside: https://redis.io/docs/latest/develop/use-cases/cache-aside/
