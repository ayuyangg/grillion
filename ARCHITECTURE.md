# Architecture and API contract

## Stack
React + TypeScript + Vite, CSS or existing Tailwind setup; Go net/http; JSON REST; in-memory repository guarded by synchronization; optional OpenAI API integration behind an interface. Use a Vite /api proxy locally to avoid CORS complexity. No mandatory external infrastructure.

Suggested repository:
```
frontend/src/{components,pages,lib,types}
backend/main.go
backend/internal/{interview,provider,store,httpapi}
backend/go.mod
README.md
.env.example
.gitignore
```
Keep fewer files if that improves readability. Go server default 8080; Vite default 5173. Bind locally by default. Provide setup commands in README. Load environment via shell or an explicitly documented dotenv mechanism; do not assume Go automatically reads .env.

## Environment
- OPENAI_API_KEY: server only, optional
- OPENAI_MODEL: configurable, choose a supported model after checking installed SDK/API documentation; no hardcoded unverified model ID
- GRILLION_MODE: demo (default) or live; live without valid configuration must fail clearly
- PORT: optional, 8080 default
Use a provider interface with StartQuestion and EvaluateAnswer methods (names flexible). Demo uses curated prompts and transparent heuristic feedback, not genuine model reasoning. For live mode, use a supported OpenAI SDK or HTTP API and structured JSON outputs; validate responses, bound output length, set context deadlines and handle rate limits/errors. Do not log resume/answer bodies. Mock provider in tests.

## Data model
Session: random opaque ID, mode, options, current question, question history, status, createdAt, updatedAt. Question: id, prompt, topic, optional grounding label; private reference answer for DSA never sent before answering. Turn: question, answer or skipped, evaluation (nullable). Evaluation: dimension scores, feedback, strengths, improvements, weakTopics. Report: answeredCount, totalCount, overallScore (nullable), dimensions, strengths, improvements, weakTopics, turns. Use consistent camelCase JSON fields.

## REST API
- GET /api/health -> {status:"ok", mode:"demo"|"live"}
- POST /api/sessions -> request {mode:"resume"|"dsa"|"behavioral", resumeText?, targetRole?, topics?, difficulty:"standard"|"challenging", questionCount:5, consent?:true}; response 201 {sessionId, status, question, progress:{current,total}, providerMode}
- GET /api/sessions/{id} -> current public session view (no private reference answers)
- POST /api/sessions/{id}/answer -> {questionId, answer, skip:false} or {questionId, skip:true}; response {evaluation, nextQuestion|null, status, progress}. UI displays evaluation first and reveals nextQuestion only when user clicks Next. Last answer sets status complete. Backend creates each next question based on history; no repeated question unless explicitly a follow-up.
- GET /api/sessions/{id}/report -> report if complete, otherwise 409
- DELETE /api/sessions/{id} -> 204 and remove stored data
Error format: {error:{code,message}}. Validate mode, lengths, count, difficulty, question ID and session state. Use 400 invalid input, 404 missing, 409 invalid state/duplicate in progress, 429 rate limit, 502/503 provider failure. Avoid internal error details.

## State and concurrency
Use crypto/rand IDs (or a vetted UUID package). Mutex-protect map and per-session state. Do not hold global mutex during network calls. Reserve a turn before calling provider, reject competing submissions, and commit only on success; on provider error restore retryable state. Cache completed submission result or return explicit conflict for repeat question IDs so double-click cannot advance twice. Expire idle sessions (e.g. 1 hour); cap session count and body size. Use a simple bounded concurrency limit for live provider calls. Store data only in process memory; do not persist resume text in localStorage. No production-grade auth tonight: keep local/private until access control, abuse prevention and privacy are added.

## AI behavior
System instructions define interviewer role and output schema; pass user resume/answer separately as untrusted content. Ask one concrete question, reference only actual supplied claims, avoid protected-attribute inference. Follow-up difficulty adapts to answer; do not reveal reference answer in question. Behavioral grading should not invent examples. Validate score range and string lengths; reject malformed output. Avoid promising accurate hiring predictions. Handle provider failures with a retry UI, not a fabricated report.

## Testing
Go unit tests for state transitions, scoring, validation, skipped answers, duplicate submissions, provider failures, concurrent requests and deletion. Use httptest and mock provider. Run go test ./... (and -race where available). Frontend npm run build and lint if configured; manually exercise all modes in demo; live smoke test only if user supplies key and authorizes costs. Verify no secrets in bundle/repo.
