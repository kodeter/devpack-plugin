---
name: api-design
description: This skill should be used when designing or changing an API, endpoint, schema, webhook, or CLI surface. Also use when the user asks to "design an API", "should this be REST or GraphQL", "model this resource", "version this endpoint", "define the error codes", or "make this contract".
---
# API Design

Design the contract before the implementation, so the code has something to satisfy and the clients know what to expect.

## 1. Name the consumer first

A contract exists for callers. Identify who calls this and what they need to accomplish. A design without a named caller is guesswork, and guessing here is expensive, because every change later is a breaking change.

## 2. Model the resource

- Fields with types, nullability, and defaults.
- Which field is the identity. The identity should not change over the lifetime of the resource.
- Invariants a caller must respect.
- Ownership and access boundaries. Who may read it, who may write it.

## 3. Define the operations

For each operation, state the trigger and the effect:

| Operation | Typical trigger | Notes |
|---|---|---|
| List | need many | pagination required |
| Create | entity does not exist | idempotency key recommended |
| Read | need one | by identity, not by query |
| Update | partial change | distinguish from replace |
| Delete | entity must go | soft delete or tombstone |
| Action | domain operation | name it after the business event |

Keep domain actions as first-class operations (`POST /orders/{id}/cancel`) rather than emulating them with a status field plus a generic update.

## 4. Specify failure explicitly

Every failure mode gets a machine-readable code. A prose message is not a contract.

| Status | Meaning | Client action |
|---|---|---|
| 400 | malformed or invalid input | fix the request |
| 401 | not authenticated | obtain or refresh credentials |
| 403 | authenticated, not allowed | do not retry |
| 404 | does not exist | stop, or check the identifier |
| 409 | conflicts with current state | re-read, then retry |
| 422 | well-formed but semantically invalid | fix the data |
| 429 | rate limited | back off |
| 5xx | server fault | retry with backoff |

Distinguish 401 from 403: one is "who are you", the other is "not you".

## 5. Version deliberately

Default to additive-only: new optional fields, new endpoints, new enum values. Clients must tolerate unknown fields and unknown enum members, and the server must not change the meaning of an existing field.

Break a contract only when additive change is impossible, and then:
- Version explicitly.
- State what breaks.
- Provide a migration path and a deprecation window.

## 6. Bound every collection

An unbounded list is a defect, not a feature.

- Pagination on every collection, with a default page size and a hard maximum.
- Filtering and sorting allowlisted, never passed through to a query builder unchecked.
- Rate limits on endpoints that can be expensive or abused.

## 7. Make retries safe

Any operation a client might retry needs an idempotency key, or an inherently idempotent contract. Retries happen on timeouts, on 5xx, and on flaky networks. Without this, a client that retries creates duplicates.

## 8. Describe it in the project's own format

OpenAPI schema, type definitions, a table in the docs, or a test that asserts the shape. A contract that exists only in a chat message is not a contract.

## 9. Check the change for breakage

When changing an existing interface:

- List every consumer you can find. Grep the codebase and check the clients.
- State which callers break and how.
- Prefer a new version or an additive change over a silent redefinition.

## Checklist before delivering

1. Named consumer, named operations, named failure modes.
2. Every collection bounded, every retry safe.
3. Identity stable, invariants written down.
4. Documented in the project's own format.
