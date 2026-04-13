# AI Engine (Core Architecture)

## Responsibilities
The AI Engine powers:
- Quiz generation (Student)
- Interview simulation (Student + Job)
- Answer evaluation (Student + Job)
- Feedback report generation (Student + Job)

## Chat Engine (shared)
### Capabilities
- Real-time **streaming** assistant responses
- Session-based conversation
- Persistent message history per interview session

### State per session
- `mode` (student/job)
- `config` (duration, level, etc.)
- Conversation messages
- Current turn metadata (question id, topic, difficulty)

## RAG System (retrieval-augmented generation)
### Ingestion pipeline
1. Parse document/JD text
2. Normalize text (whitespace, encoding)
3. Chunk into semantically coherent segments
4. Create embeddings for each chunk
5. Store chunks + vectors + metadata

### Retrieval pipeline
1. Build a query from the current question/context
2. Retrieve top-k chunks (vector similarity)
3. Provide retrieved chunks to the model as grounding context

## Prompt Templates (mode-specific)
Maintain separate templates/rubrics for:
- Student quiz generation
- Student learning interview questions
- Job interview questions (behavioral/technical/scenario)
- Evaluation rubric (scores + follow-up decision)
- Feedback report synthesis

## Structured Output Contracts (reliability)
To ship production-grade features, AI responses should be constrained to **strict JSON** for key calls:
- `Quiz` generation returns `Question[]` with options, correct answer, explanation, and (optional) sources.
- `InterviewTurn` returns `next_question`, `question_type`, and whether follow-up is needed.
- `Evaluation` returns `scores`, `rationale`, `weak_topics`, `ideal_answer`, and `follow_up_needed`.
- `FeedbackReport` returns aggregated sections + suggestions + ideal answers.

### Guardrails
- Server validates JSON against a schema
- If invalid: retry with a “repair JSON to match schema” prompt
- Persist evaluation artifacts so analytics can be computed later

## Evaluation Engine (how scoring works at a high level)
Inputs:
- The question
- The user answer
- A rubric (mode + level)
- Retrieved grounding context (optional but preferred)

Outputs:
- Scores (0–100 per dimension)
- Specific feedback bullets
- Weak topics
- Follow-up decision + follow-up prompt (if needed)
- Ideal answer (must-have)

