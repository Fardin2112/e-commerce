# First task: design the catalog

Status: proposed working defaults for the first learning session; no application is implemented.

## Product brief

Build a single-store backend. Visitors browse products by category. Customers will later sign in and place orders; admins will manage the catalog. Start with one currency (INR), one inventory location, no product variants, and one category per product. These defaults keep the first schema small and can be revisited deliberately.

The first deliverable is a database-backed product listing. Authentication, checkout, caching, and AI support belong to subsequent milestones.

## Business invariants for the eventual system

1. Stock never becomes negative.
2. Customers can access only their own private orders.
3. Checkout totals are calculated from authoritative server-side prices.
4. Retrying the same checkout idempotency key does not create another order; different payloads using that key are rejected.
5. Duplicate or out-of-order payment events cannot cause invalid order transitions.

## First schema exercise

Draft SQL for these two tables before implementing the HTTP route:

| Table | Fields |
| --- | --- |
| categories | id, name, slug, created_at |
| products | id, category_id, name, slug, price_minor, created_at |

Relationship: categories.id -> products.category_id (one category to many products).

Proposed rules: required fields are NOT NULL; IDs are primary keys; slugs are unique within each table; category_id is a foreign key; price_minor is a nonnegative integer representing paise. Reject deleting a category with products. Inventory is a later schema addition.

Write down your reasoning for the ID type, foreign key, uniqueness constraints, price representation, and delete behavior. Decide which indexes are needed for correctness now and which performance indexes should be investigated later. Do not assume foreign keys automatically create an index on the referencing column.

## First API contract

GET /api/v1/products?category=books&limit=20&offset=0

- category is an optional category slug; omitting it lists all products.
- limit defaults to 20 and must be an integer from 1 through 100.
- offset defaults to 0 and must be a nonnegative integer within an explicitly chosen implementation bound.
- Order by created_at descending, then id descending for deterministic ordering.
- Return 200 with data and page metadata (limit, offset, hasMore); empty results return data: [].
- Determine hasMore by fetching at most limit + 1 rows and omitting the extra row from data.
- Invalid pagination returns 400 with a stable error body.
- An unknown category filter returns 200 with an empty collection.
- Filtering and pagination execute in PostgreSQL, not over all rows in JavaScript.
- Offset pagination is a deliberate initial baseline; compare deep offsets with cursor pagination in the performance milestone.

## First coding sequence

1. Draft and discuss the schema SQL and one listing query.
2. Check available Node.js, npm, and PostgreSQL tooling; use local PostgreSQL, optionally through Docker if available.
3. Create a minimal TypeScript/Express project and configuration; keep app creation separate from listening so API tests can import the app.
4. Add the initial migration and a small deterministic seed dataset.
5. Implement only the listing endpoint with parameterized SQL, validation, bounded pagination, centralized errors, and request logging.
6. Verify it against real PostgreSQL: valid filtering, invalid parameters, empty results, bounded pages, and stable ordering including equal timestamps.

## Completion evidence

Show the schema, the SQL query, example success/error responses, and the verification results. Explain where each validation/constraint is enforced and why. Performance claims wait for actual measurements.

## Your immediate exercise

Write the two CREATE TABLE statements and a SELECT query for the listing. Add short explanations answering:
- Why does products need category_id instead of copying a category name into every row?
- Why store INR amounts in paise rather than binary floating point?
- Why does pagination need an ORDER BY with a unique tie-breaker?

Bring your draft for review; imperfect SQL is useful material for the first learning session.
