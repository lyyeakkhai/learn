# Product Overview

## Purpose
Build a **production-grade AI interview app** that improves:
- **Student learning** through document-based practice (quiz + learning interview + feedback).
- **Job preparation** through job-description-based interview simulation (behavioral + technical + scenario + feedback).

## Product Structure
The product has a **Mode System**:
- **Student Mode**
- **Job Mode**

Each mode has:
- **Separate UI**
- **Separate logic (prompts, scoring rubrics, flows)**
- **Separate history (sessions, results, analytics)**

## Primary User Journeys
### Student journey (MVP → full)
1. Upload document (PDF MVP; DOCX/TXT later)
2. Generate MCQ quiz (5/10/20 + difficulty)
3. Run chat-based learning interview (3–5 min MVP; voice later)
4. Receive feedback + scores + weak topics + **ideal answer**
5. Track progress across attempts

### Job journey (MVP → full)
1. Paste job description (MVP; file upload later)
2. Extract role + skills + level + responsibilities
3. Run chat-based interview (10 min MVP; 20–30 min later)
4. Receive feedback + scores + missing skills + **industry-level ideal answer**
5. Track improvement across sessions

## MVP Scope (Build First)
### Student MVP
- Upload **PDF**
- Extract text → chunk → embed → retrieve (RAG-ready)
- Generate **MCQ quiz**
- Chat interview (3–5 minutes)
- Basic feedback report + scores + ideal answer

### Job MVP
- Paste job description
- Skill extraction
- Chat interview (10 minutes quick)
- Feedback report + scores + ideal answer

## Out of Scope (for MVP)
- Voice interviews
- Multi-document study sets
- Team/classroom features
- Resume parsing and portfolio scoring

