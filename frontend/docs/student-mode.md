# Student Mode (Key Features)

## 1) Document Management
### Features
- Upload: **PDF (MVP)**, DOCX/TXT (later)
- Store original document
- Extract text
- Make document searchable for AI (RAG)

### Backend logic (high level)
1. Validate file type/size
2. Parse and extract text
3. Split into chunks (e.g., ~500–1,000 tokens per chunk)
4. Compute embeddings per chunk
5. Store: document record + chunks + embeddings

### UI (high level)
- Upload button
- Recent document list (name, date, status)
- “Use this document” selector for quiz/interview

## 2) Quiz Generation (MCQ MVP)
### Features
- Generate quiz from a selected document
- Options:
  - #Questions: **5 / 10 / 20**
  - Difficulty: **Easy / Medium / Hard**
  - Question types: **MCQ (MVP)**; short-answer later

### AI behavior (high level)
- Retrieve relevant chunks from document
- Prompt AI to output:
  - Question
  - 4 options
  - Correct option
  - Explanation
  - (Optional) source references to chunks

### UI (high level)
- Quiz screen with question navigation
- Select answer
- Submit and show:
  - Score
  - Explanations per question

## 3) Learning Interview (Chat MVP)
### Features
- Interview grounded in the selected document
- Options:
  - Duration: **3 / 5 / 10 minutes**
  - Mode: **Chat (MVP)**; Voice later

### AI behavior (required step flow)
For each turn:
1. AI asks question
2. User answers
3. AI evaluates answer
4. AI chooses:
   - Follow-up question if weak/unclear
   - Next question if strong

### Question types
- Concept understanding: “Explain why…”, “How does…”
- Scenario-based: apply concept to a situation

### UI (high level)
- Chat interface
- Optional timer
- “Next question” fallback button (prevents getting stuck)

## 4) Feedback System (Must-have)
### After interview (report)
- Scores (0–100):
  - Understanding
  - Clarity
  - Accuracy
- Sections:
  - ✅ What you did well
  - ❌ What you missed
  - 📌 Weak topics
  - Suggestions (what to review/practice)
- **Must-have**: Ideal answer example (model “perfect” answer)

## 5) Progress Tracking
### Stored data
- Quiz attempts + scores
- Interview sessions + feedback reports
- Weak topics over time

### Analytics (high level)
- Score trends by week/month
- Top weak topics
- Improvement per topic (optional later)

