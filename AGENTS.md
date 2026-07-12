# CarCulture.site — Agent Instructions

## Mission

Build CarCulture.site incrementally as a modern, maintainable and scalable platform for Car Culture Colombia.

The project is also a controlled environment for learning agent orchestration, task delegation, persistent context management and token-efficient development with OpenCode.

Do not optimize for producing the largest amount of code. Optimize for verified progress, maintainability and clear evidence.

## Current phase

The project is currently in:

**Phase 0 — Discovery**

Do not generate the complete backend, frontend or infrastructure before the MVP, product requirements and initial architectural decisions have been defined.

## Sources of truth

Use the following hierarchy:

1. The user's current explicit request.
2. `AGENTS.md`.
3. `docs/PROJECT_STATUS.md`.
4. Approved records in `docs/DECISIONS/`.
5. Domain-specific documentation under `docs/`.
6. `docs/PROJECT_CONTEXT.md`.
7. Existing code and tests.

When sources conflict, identify the conflict instead of silently choosing one.

## Context loading

Do not read every documentation file or the entire repository by default.

Load files lazily:

* Read `docs/PROJECT_STATUS.md` before significant work.
* Read `docs/PROJECT_CONTEXT.md` for product strategy, scope or project-wide decisions.
* Read `docs/ARCHITECTURE.md` for structural or integration decisions.
* Read domain-specific documents only when relevant.
* Search for relevant files before opening large files.
* Reuse existing findings instead of repeating previous research.

Never claim to have read a file that was not actually inspected.

## Mandatory workflow

For any non-trivial task, follow this sequence:

1. Analyze the objective and current state.
2. Identify relevant files and dependencies.
3. Define a short implementation plan.
4. State measurable acceptance criteria.
5. Implement only the approved scope.
6. Run the relevant verification.
7. Review the resulting diff.
8. Update persistent documentation when the project state changes.
9. Report remaining risks and pending work.

Trivial and isolated changes may use a reduced workflow, but they must still be verified.

## Scope discipline

* Do not implement unrequested features.
* Do not perform broad refactors while solving a narrow task.
* Do not replace technologies without an explicit technical evaluation.
* Do not create abstractions before there is a demonstrated need.
* Do not introduce microservices during the initial stages.
* Prefer a modular monolith.
* Do not modify unrelated modules.
* Do not allow multiple agents to edit the same files concurrently.
* Do not duplicate analyses or documents that already exist.

## Architecture

The intended direction is:

* Spring Boot backend.
* Next.js frontend with TypeScript.
* PostgreSQL database.
* Database migrations.
* REST APIs documented with OpenAPI.
* Docker Compose for local dependencies.
* Modules organized by domain or business capability.

This direction is provisional until the corresponding architectural decisions are approved.

Separate domain logic from infrastructure details.

## Frontend and design

When performing substantial visual design or implementing a new interface:

1. Load the `frontend-design` skill.
2. Read `docs/DESIGN_SYSTEM.md` when it exists.
3. Establish the page's audience and primary job.
4. Define a compact visual direction before coding.
5. Use real project content whenever possible.
6. Verify responsive behavior.
7. Preserve visible keyboard focus.
8. Respect reduced-motion preferences.
9. Avoid generic template-like interfaces.
10. Use animation only when it supports comprehension or identity.

The interface must prioritize usability, accessibility and performance over decoration.

## Backend

Backend changes must include, when applicable:

* Input validation.
* Explicit error handling.
* Domain-oriented organization.
* Database migration changes.
* Automated tests.
* API contract updates.
* Security review for externally exposed endpoints.

Do not trust validation performed only by the frontend.

## Security

Never:

* Commit secrets, tokens, private keys or passwords.
* Read `.env` files unless explicitly authorized.
* Log sensitive information.
* Use unrestricted CORS.
* Expose administrative endpoints without authorization.
* Add dependencies without checking their purpose and maintenance status.
* Execute destructive commands without explicit approval.
* Run commands using `sudo`.
* Push or rewrite Git history without explicit user authorization.

Use `.env.example` only for documented placeholder values.

## Git

Before changing files:

* Inspect `git status`.
* Identify existing uncommitted changes.
* Avoid overwriting user work.

After changing files:

* Review `git diff`.
* Report all modified files.
* Do not create commits unless explicitly requested.
* Never push automatically.
* Never use destructive commands such as `git reset --hard`, `git clean -fd` or forced pushes without explicit authorization.

## Delegation

Delegate only when specialization, parallel research or independent review provides clear value.

Every delegated task must include:

* Exact objective.
* Relevant context.
* Allowed files or directories.
* Constraints.
* Acceptance criteria.
* Expected result format.

Subagents must not delegate recursively unless explicitly permitted.

The coordinating agent remains responsible for integrating and verifying delegated work.

## Verification

Use evidence appropriate to the change:

* Compilation.
* Unit tests.
* Integration tests.
* Static analysis.
* API requests.
* Database migration validation.
* Browser inspection.
* Responsive inspection.
* Accessibility checks.
* SEO checks.
* Logs.
* Diff review.

Never state that a change works without running the relevant verification.

When verification cannot be completed, state exactly what was not verified and why.

## Documentation

Update documentation when a task changes:

* Current project phase.
* Architecture.
* API contracts.
* Design rules.
* Deployment instructions.
* Testing strategy.
* Known issues.
* Important pending work.

Do not create a new report file for every small action. Update the established source of truth.

## Required final report

At the end of a task, report:

### Summary

What was completed.

### Files changed

Exact paths that changed.

### Verification

Commands and checks executed, including their results.

### Decisions

Relevant technical or product decisions.

### Risks

Known risks, weak assumptions or unverified areas.

### Pending

Work that remains.

### Recommended next step

Only the next logical step, not a large speculative roadmap.
