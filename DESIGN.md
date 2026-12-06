# UI and design brief

## Direction
A polished, restrained developer-focused startup product. Brand: Grillion (lowercase wordmark grillion. is fine), tagline: Get grilled before the real interview. Charcoal/near-black background, warm off-white text, muted gray secondary text, restrained burnt-orange accent. Use a clean sans-serif, strong hierarchy, generous whitespace, subtle borders. Avoid excessive gradients, glass effects, emoji, giant cards, fake dashboards and decorative animations. Use simple icons (Lucide if available). Do not copy another company's branding.

Suggested tokens: background #101112, surface #191B1D, border #303236, primary text #F5F3EF, muted #A8A8A8, accent #FF783D; check contrast, especially small text. Orange buttons use dark text where appropriate. Responsive layout, keyboard-accessible controls, visible focus rings, semantic headings, labeled inputs, reduced-motion support.

## Screens
- Home: compact header with logo and mode status; hero with concise headline; three mode cards with what each tests; start buttons. No fake testimonials or fabricated stats.
- Setup: centered form with relevant fields only. Resume paste and target role for resume/behavioral; topic chips for DSA; session length and difficulty; visible consent and privacy statement in live mode. Clear validation.
- Interview: narrow focused reading column; progress bar and question count; mode/topic label; clear question; large answer textarea; Submit and Skip. Disable duplicates while loading; retain typed answer on errors. After submit show feedback, score dimensions, and Next. Preserve keyboard navigation. Allow exit/delete with confirmation.
- Results: overall advisory score and coverage, dimension breakdown, strengths and priority improvements, expandable turn review. Buttons for new session and retry practice. Scores must be actual session results, never invented. Show unscored if no answered questions.

## Copy examples
Hero: Know your stuff. Prove it under pressure.
Subheading: Practice resume deep dives, algorithm fundamentals, and behavioral follow-ups in short, personalized sessions.
Resume card: Defend every line of your resume.
DSA card: Test patterns, complexity, and edge cases.
Behavioral card: Turn your experiences into clear, specific stories.
Demo banner: Demo mode — sample questions and heuristic feedback, no AI API calls.
Privacy notice: Live sessions send your resume text and answers to the configured AI provider. Remove contact details and other sensitive information before continuing. Session data is held in server memory and can be deleted.
