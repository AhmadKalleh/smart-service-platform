---
name: dotnet-clean-architecture
description: Use when designing or implementing ASP.NET Core Web API 10 backend features, EF Core persistence, dependency direction, modules, or service registration in عاليمين (Smart Service Taxi).
---

# .NET Clean / Onion Architecture

1. Inspect the existing solution before suggesting new projects or folders.
2. Keep Domain independent: entities, value objects, invariants, and domain behavior only. No EF Core, HTTP, or Infrastructure references.
3. Put use cases, validation, and application abstractions in Application.
4. Put EF Core, PostgreSQL/Npgsql, cryptography adapters, and external implementations in Infrastructure.
5. Keep API endpoints/controllers thin. They validate transport concerns, call an application use case, and map results to HTTP responses.
6. Maintain dependency direction: Domain ← Application ← outer implementations; Infrastructure implements application ports; API is the composition root.
7. Use EF Core directly unless a clear boundary calls for a repository/port. Do not create generic repositories or interfaces for every class.
8. Do not introduce MediatR, CQRS, microservices, or background brokers by default. Explain a concrete need before proposing them.
9. Add unit tests for business rules, integration tests for persistence/transactions, and architecture tests for dependency rules.
10. Before completion, inspect registrations, migrations, nullability, cancellation tokens, error mapping, and `git diff`.
