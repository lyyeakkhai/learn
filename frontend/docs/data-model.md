# Data Model (High Level)

This describes the **core entities** required for Student + Job mode and how they relate. Names are indicative (can map to SQL tables, Prisma models, etc.).

## Entities
### `users`
- Account identity and profile.

### `documents`
- Owned by a user.
- Stores file metadata + storage location.
- May store extraction status.

### `document_chunks`
- Belongs to a `document`.
- Stores chunk text + embedding vector + metadata (chunk index, page, etc.).

### `quizzes`
- Belongs to a user.
- Optionally linked to `documents`.
- Stores quiz config (count/difficulty) + generated questions (structured).

### `quiz_answers`
- Belongs to a quiz + user.
- Stores chosen answers + computed score + timestamps.

### `job_descriptions`
- Belongs to a user.
- Stores raw JD text + extracted structured fields (title/skills/level/responsibilities).

### `interviews`
- Belongs to a user.
- Has `mode = student | job`.
- Links to either:
  - Student: `document_id` (optional but typical)
  - Job: `job_description_id`
- Stores config (duration, level).

### `interview_messages`
- Belongs to an `interview`.
- Stores chat messages: role (user/assistant/system), content, time.

### `feedback_reports`
- Belongs to an `interview`.
- Stores dimension scores + sections + weak topics + ideal answers.

## Relationships (conceptual)
- `users 1—N documents`
- `documents 1—N document_chunks`
- `users 1—N quizzes`
- `quizzes 1—N quiz_answers`
- `users 1—N job_descriptions`
- `users 1—N interviews`
- `interviews 1—N interview_messages`
- `interviews 1—1 feedback_reports` (or 1—N if regeneration allowed)

