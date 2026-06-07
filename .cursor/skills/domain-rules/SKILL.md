---
name: domain-rules
description: DDD tactical patterns for the boilerplate sample domain and guidance for adding new aggregates. Use when implementing or changing code in Solution.Domain, domain unit tests, or pure domain logic.
---

# Domain Rules

Consult [`docs/TECHNICAL.md`](../../docs/TECHNICAL.md) §5.

## Principles

- Domain layer has **zero** framework references.
- Business invariants live on **aggregates**, not in handlers or endpoints.
- Use value objects for validated primitives (`Username`, `EmailAddress`, …).
- Use typed IDs (`UserId`) instead of raw `Guid` in public domain APIs.
- Raise **domain events** from aggregates; dispatch after successful persistence.

## Sample aggregate: `User`

- Factory: `User.Register(...)` validates input and raises `UserRegisteredEvent`.
- Persistence rehydration: `User.FromPersistence(...)` — no events on load.

## Adding a new aggregate

1. Create folder under `src/Domain/<Name>/`.
2. Extend `AggregateRoot<TId>` or `Entity<TId>` as appropriate.
3. Add value objects and typed ID record struct.
4. Add domain events for side effects other bounded contexts care about.
5. Add unit tests in `tests/Domain.UnitTests/`.

## DON'TS

- ❌ No EF attributes or navigation properties in Domain
- ❌ No MediatR, HTTP, or Redis in Domain
- ❌ No anemic models with public setters bypassing invariants
