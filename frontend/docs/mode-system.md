# Mode System

## Modes
- **Student Mode**: document-based learning (quiz + learning interview).
- **Job Mode**: job-description-based interview prep (behavioral + technical).

## Separation Rules (must-have)
Each mode has its own:
- **UI routes/navigation**
- **AI logic** (prompts, scoring rubrics, question selection)
- **History** (sessions, results, analytics)

## Shared Components (allowed)
Shared platform components can be reused by both modes:
- **Chat engine** (streaming, message persistence)
- **AI provider wrapper** (LLM calls, retries, JSON validation)
- **RAG pipeline** (ingest, chunk, embed, retrieve)
- **Auth + user dashboard shell**
- **Storage/DB + analytics utilities**

## Mode-aware data model
Every saved session/result must include `mode` so filtering is trivial:
- `mode = "student" | "job"`

## Mode-aware UX
The UI should always make the active mode obvious:
- Mode toggle is visible on app shell
- History pages are mode-specific
- “Start new session” creates a mode-typed session

