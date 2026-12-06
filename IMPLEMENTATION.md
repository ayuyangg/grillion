# Tonight's implementation plan

Build in this order. Each phase should leave the app runnable. If time is limited, finish phases 1–3 before expanding features. Do not interpret this as a request for a production deployment.

## Phase 1 — Foundation
- Inspect repository; scaffold only missing frontend/backend.
- Go health route, Vite proxy, frontend mode selector, shared types.
- Add README, gitignore, environment example.
Acceptance: both processes start locally and frontend can read health status.

## Phase 2 — Complete demo Resume Grill
- Implement in-memory session state and demo provider with resume-grounded questions where feasible; clearly label generic fallback questions.
- Build setup, interview, feedback, next-question and report views.
- Add error/loading/empty states, skip, delete, progress.
Acceptance: paste sample resume, complete five turns, view report and start over without an API key. Duplicate submissions do not advance twice.

## Phase 3 — Real AI provider
- Implement live provider using verified SDK/API contract; add structured output parsing, validation, timeout and limited retry handling.
- Generate grounded questions and adaptive follow-ups; enforce consent.
- Do not require key for tests; mock provider. Do not spend API credits without permission.
Acceptance: integration compiles and mocked tests pass; live smoke test only if configured and authorized. Errors are recoverable and clearly communicated.

## Phase 4 — DSA and Behavioral modes
- Add original curated bank of at least 15 DSA rapid-fire questions across common topics, each with a reference answer and complexity where relevant.
- Add behavioral question templates and rubric; share session UI and engine.
Acceptance: each mode completes a session; DSA questions fit selected topics; behavioral questions are relevant and do not fabricate resume claims.

## Phase 5 — Polish and verify
- Apply design brief, responsive layout, keyboard usability, consistent styles.
- Add Go unit/API tests and run frontend build/lint; fix actual failures.
- Manually exercise demo flows including skip, provider error (mock), duplicate, delete, reload and empty report.
- README: project overview, architecture, setup for Windows PowerShell and optional Unix, environment variables, limitations, real test results, next steps.
Acceptance: no placeholder core interactions, no leaked secrets, no invented benchmarks. A new developer can run the app using README alone.

## Definition of done
A usable local MVP with the complete interview loop and feedback, preferably all three modes. Demo requires no paid service. Live integration is configurable; disclose if not tested. Resume processing is opt-in and ephemeral. No database, AWS, or distributed claims until actually implemented.

## After tonight (not part of this build)
1. Add persistence and account isolation with PostgreSQL and secure auth.
2. Implement PDF upload/extraction, private storage and deletion policies.
3. Add mastery history and spaced repetition with evaluation calibration.
4. Measure latency; only then move slow evaluations to durable jobs (SQS), independent Go workers, idempotent commits and retries.
5. Containerize, add CI/CD, deploy to AWS with budgets and monitoring; load-test against controlled mocks, report measured throughput/latency and failure recovery.
