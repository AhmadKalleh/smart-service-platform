---
name: pr-review-and-release
description: Use before opening a Pull Request, reviewing a diff, preparing a release, or checking a change for merge readiness in the private GitHub repository.
---

# Pull Request and Release Review

1. Confirm the branch is based on current `main` and contains one coherent issue/scope.
2. Inspect the full diff for unrelated edits, generated files, secrets, credentials, local databases, real passenger data, and accidental binaries.
3. Verify Conventional Commit messages and the linked GitHub Issue/acceptance criteria.
4. Run backend restore/build/tests and frontend install/lint/typecheck/tests/build as applicable.
5. If migrations or API contracts changed, review backward compatibility, data safety, rollback considerations, and documentation updates.
6. If UI changed, require desktop/mobile visual QA and screenshots where the team process supports them.
7. For money/security/device changes, require the relevant specialist skill and human approval.
8. Check CI results, dependency updates, and minimum permissions. Do not expose secrets to untrusted pull-request workflows.
9. Prepare a concise PR summary: why, what changed, tests run, risks, screenshots, and related issue.
10. Do not merge, publish a release, deploy, or change external infrastructure unless the user explicitly authorizes that exact action.
