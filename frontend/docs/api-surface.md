# API Surface (MVP Level)

This lists **endpoint groups** at a planning level. Exact routes can vary based on implementation, but responsibilities should remain.

## Auth
- `POST /api/auth/signup`
- `POST /api/auth/login`
- `POST /api/auth/logout`
- `GET /api/auth/me`

## Documents (Student)
- `POST /api/student/documents` (upload + start ingestion)
- `GET /api/student/documents` (list)
- `GET /api/student/documents/:id` (detail + status)
- `DELETE /api/student/documents/:id`

## Quiz (Student)
- `POST /api/student/quizzes` (generate from document + config)
- `GET /api/student/quizzes/:id`
- `POST /api/student/quizzes/:id/submit` (answers → score)
- `GET /api/student/quizzes/:id/results`

## Job Descriptions (Job)
- `POST /api/job/descriptions` (create from pasted text)
- `GET /api/job/descriptions` (list)
- `GET /api/job/descriptions/:id`

## Interview Sessions (Student + Job)
- `POST /api/interviews` (create session; includes `mode` + config)
- `GET /api/interviews?mode=student|job` (list history)
- `GET /api/interviews/:id` (detail)
- `POST /api/interviews/:id/messages` (send user message, persist)
- `GET /api/interviews/:id/stream` (stream assistant response)
- `POST /api/interviews/:id/end` (close session, finalize)

## Feedback (Student + Job)
- `POST /api/interviews/:id/feedback` (generate report)
- `GET /api/interviews/:id/feedback` (fetch report)

## Analytics / Progress
- `GET /api/student/analytics/overview`
- `GET /api/job/analytics/overview`

