---
name: financial-ledger-review
description: Mandatory when a change touches wallets, balances, ledger entries, fare calculation, top-ups, payment callbacks, settlements, or any money movement.
---

# Financial Integrity Review

Treat this skill as a high-risk review. Do not implement or approve a money-moving change without explicit human review.

1. Identify the exact source of truth. Ledger entries are authoritative; any wallet balance column is a projection/cache that must reconcile.
2. Verify balanced double-entry invariants per currency and scale. Never use floating point for money; use integer minor units and an explicit currency scale.
3. Require append-only ledger history. Corrections must use reversal/adjustment entries, not silent edits or deletes.
4. Check database transaction boundaries: wallet effect, ledger entries, payment state, and idempotency record must commit atomically where appropriate.
5. Check concurrency: concurrent top-ups/debits must not overspend or create duplicated journal entries. Review locks, isolation, unique constraints, and retry behavior.
6. Require idempotency keys and unique provider/event identifiers. Repeated device events or payment callbacks must return the original result or a duplicate status, never a second credit/debit.
7. Verify fare policy version and effective time are captured for the trip; fare values must not be retroactively changed by later policy edits.
8. Check reconciliation, auditability, reversals, negative-balance limits, and error/timeout paths.
9. Add tests for success, failure, timeout, duplicate delivery, concurrent requests, partial failure, and database rollback.
10. Report any untested financial invariant as a blocker. Do not connect real payment providers or real wallets as part of a demo implementation.
