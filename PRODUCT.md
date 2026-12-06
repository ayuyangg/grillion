# Product specification

## Vision
Grillion is a rapid-fire SWE interview trainer for college students and early-career engineers. It tests whether users can explain what they know, not just memorize solutions. A session takes roughly 5–15 minutes. The differentiation is adaptive follow-up questions, concise feedback, and focused practice across resume, DSA, and behavioral knowledge.

## Tonight's scope
A desktop-friendly responsive web app, no account required. A user can select a mode, configure a session, answer five questions one at a time, and see a final report. Five questions is the default; allow 3 or 5 if easy. All three modes share the interview engine.

### Resume Grill (highest priority)
Paste resume text; optionally enter a target role. Ask questions grounded in specific resume claims: implementation, architecture, tradeoffs, testing, performance, failure cases, ownership. Follow up on weak or incomplete answers. Never invent experiences. Example: if a resume mentions token caching, ask how concurrent refreshes are handled.

### DSA Grill
Select topics (arrays/hash maps, trees, graphs, DP, heaps, sliding window, intervals, backtracking, etc.) or mixed practice. Ask short original scenario questions on data structure choice, pattern recognition, complexity, correctness, edge cases, or optimizations. Do not require a full coding editor. Maintain a small curated local question bank with reference answers for reliable grading. Example: a sorted array must be searched for a target; explain the algorithm and time/space complexity. Avoid reproducing proprietary problem statements. Adaptive follow-ups should stay grounded in the selected topic and reference answer.

### Behavioral Grill
Paste resume text (optional), choose target role, and practice questions on ownership, conflict, failure, ambiguity, teamwork and impact. Ask follow-ups for missing STAR details and individual contributions. Evaluate specificity, structure, reflection and clarity, not whether the user's experience is impressive. Never encourage fabricated achievements.

## User journey
1. Landing/dashboard: clear value proposition, three mode cards, demo/live indicator.
2. Setup: mode-specific form, optional target role, difficulty (standard/challenging), session length, and consent for AI processing when live.
3. Interview: one question at a time; textarea, progress, submit, loading/error states. Show concise feedback after each answer, then Next question. No answer hints before submission unless user explicitly skips. Skip records an unanswered question without fabricating a score.
4. Results: overall rubric score, per-question scores, strengths, weak topics, actionable suggestions, question/answer review. Restart or practice again. No claim that scores predict hiring outcomes.

## Evaluation rubric
Use 0–100 integer scores for accuracy/relevance, depth/specificity, and clarity (behavioral: relevance, specificity/STAR, clarity). Overall is the rounded mean of applicable dimensions across answered questions. Show coverage (answered / total); skipped questions are unscored. Feedback should identify one concrete strength, one gap, and what a stronger answer would cover. Distinguish factual errors from missing evidence. AI grading is advisory and can be wrong. Keep a visible disclaimer.

## Non-goals tonight
Voice, video, coding sandbox, login, PDF parsing, payments, social features, persistent history, spaced repetition, cloud deployment, company-specific question scraping. Resume paste is intentional. Sessions disappear on restart; no durable storage. Do not add fake testimonials or fabricated usage metrics.

## Future roadmap
PDF extraction, authentication, PostgreSQL, mastery tracking and spaced repetition; AWS S3 for private resume storage; SQS evaluation queue with idempotent workers, Redis only where justified, monitoring and load tests. Add these after real demand and measured bottlenecks.
