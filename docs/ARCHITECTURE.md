# LMS Training Portal — Architecture Plan

## 1. Reference and scope

- **Product:** LMS Training Portal
- **PRD:** [LMS Training Portal — Product Requirements Document](https://akshaykumarbmaifx.atlassian.net/wiki/spaces/LMS945/pages/164060)
- **Architecture page:** [LMS Training Portal — Architecture Plan](https://akshaykumarbmaifx.atlassian.net/wiki/spaces/LMS945/pages/196748)
- **Scope:** Initial web portal for students, instructors, and administrators. Supports course catalog and self-enrollment, private video/document content, progress, quizzes, assignments, manual grading, certificates, discussions, notifications, reporting, and administration/audit.
- **Scale target:** Up to 1,000 registered students, 100 courses, and at least 100 concurrent active users.
- **Availability target:** 99%.

This is a modular monolith for the initial release. It keeps transactional workflows in one deployable API while isolating domain modules so that high-load or independently scaling capabilities can be extracted later.

## 2. Architecture overview

```text
Browser (responsive React/TypeScript web app)
        |
 HTTPS / reverse proxy (Nginx or managed ingress)
        |
 FastAPI API container(s) -------------- PostgreSQL 16
        |                                      |
        +---- Redis (cache, rate limits, job broker)
        |
        +---- Celery workers ---- email provider / certificate renderer / report exporter
        |
        +---- S3-compatible private object storage
```

The API is the authorization boundary. Clients never receive permanent object-storage credentials. After checking the authenticated user, role, enrollment, course status, lesson access, and asset permission, the API issues short-lived presigned upload/download URLs. Object metadata and access relationships remain in PostgreSQL.

## 3. Technology stack

### Backend

- Python 3.12
- FastAPI and Uvicorn
- Pydantic v2 and pydantic-settings
- SQLAlchemy 2.x with psycopg 3
- Alembic for versioned migrations
- PostgreSQL 16
- Redis for caching, short-lived state, rate limiting, and Celery broker/result coordination
- Celery for asynchronous email, certificate generation, CSV/report exports, and file-processing jobs
- Argon2id password hashing
- JWT access/refresh tokens with secure HttpOnly cookies
- Pytest, pytest-asyncio, Ruff, mypy, and coverage

### Web client

The production web client is a separate React 18 + TypeScript + Vite application. It uses an API client generated or maintained from the OpenAPI contract, responsive CSS/component primitives, and role-aware route guards. The initial repository foundation is backend-first and includes the API skeleton; the frontend will be added without changing the domain or persistence contracts.

### Infrastructure

- Docker containers for API, worker, and reverse proxy
- Managed PostgreSQL, Redis, and S3-compatible object storage in production where available
- Docker Compose for local development with PostgreSQL, Redis, and MinIO/S3-compatible storage
- HTTPS at the ingress/reverse proxy
- Centralized structured JSON logs and basic application/worker health metrics

## 4. Repository structure

```text
LMS/
├── app/
│   ├── main.py
│   ├── core/                 # settings, security, database, logging, error handling
│   ├── api/v1/               # routers, dependencies, auth/context
│   ├── models/               # SQLAlchemy entities and relationships
│   ├── schemas/              # Pydantic request/response contracts
│   ├── repositories/         # persistence queries and transaction boundaries
│   ├── services/             # business rules and orchestration
│   ├── workers/              # Celery app and task definitions
│   ├── templates/            # certificate/email templates
│   └── integrations/         # object storage, email, PDF rendering
├── migrations/versions/
├── tests/unit/ and tests/integration/
├── docs/ARCHITECTURE.md
├── frontend/                 # planned React/TypeScript application
├── Dockerfile
├── docker-compose.yml         # planned local stack
├── requirements.txt
└── .github/workflows/ci.yml
```

Each API request must pass authentication and resource authorization dependencies before invoking a service. Services own business invariants; repositories do not make authorization decisions. Database writes that change progress, grading, completion, or certificates occur in explicit transactions.

## 5. Domain modules

1. **Identity and access:** registration, login/logout, password reset, activation/deactivation, roles, sessions, and RBAC.
2. **Catalog and courses:** course lifecycle (draft/published/unpublished/archived), categories, instructors, sections, modules, lessons, visibility, and completion configuration.
3. **Content/assets:** upload intents, asset metadata, MIME/size validation, private storage, replacement/removal, and authorization-checked delivery.
4. **Enrollment and progress:** self-enrollment, enrollment state, lesson view/completion events, assessment/assignment completion, and course percentage.
5. **Assessments:** quizzes/exams, questions/options, attempts, responses, submission, manual grading, feedback, deadlines, and attempt limits.
6. **Assignments:** instructions, due dates, rubric metadata, text/file submissions, resubmissions, grade and feedback history.
7. **Certificates:** idempotent issuance after completion, certificate ID, rendering, download, and public verification by ID.
8. **Discussions:** course/lesson threads and posts, author/timestamps, instructor replies, moderation and soft removal.
9. **Notifications:** in-app notification records and asynchronous email delivery with retry/dead-letter handling.
10. **Reporting:** indexed operational queries, filtered dashboards, and asynchronous CSV exports.
11. **Administration/audit:** user/course/content management and immutable-style audit events for privileged mutations.

## 6. Database schema

PostgreSQL uses UUID primary keys, UTC timestamps (`created_at`, `updated_at`), foreign keys, check constraints, and indexes on all high-cardinality access paths. Mutable records use explicit status fields; user/content removal is normally a soft deactivation or soft delete so audit and grading history remain coherent.

### Identity

- `users(id, email UNIQUE, password_hash, full_name, status, last_login_at, created_at, updated_at)`
- `roles(id, name UNIQUE)` with `student`, `instructor`, `administrator`
- `user_roles(user_id, role_id, PRIMARY KEY(user_id, role_id))`
- `password_reset_tokens(id, user_id, token_hash UNIQUE, expires_at, used_at)`
- `sessions(id, user_id, refresh_token_hash, expires_at, revoked_at, created_at)`

### Courses and content

- `courses(id, title, slug UNIQUE, description, category, estimated_duration_minutes, status, visibility, completion_rules_json, created_by, published_at, created_at, updated_at)`
- `course_instructors(course_id, user_id, PRIMARY KEY(course_id, user_id))`
- `sections(id, course_id, title, position, created_at, updated_at)`
- `lessons(id, section_id, title, description, lesson_type, position, is_required, status, created_at, updated_at)`
- `assets(id, owner_id, course_id, lesson_id, storage_key UNIQUE, original_filename, mime_type, size_bytes, checksum, status, created_at, deleted_at)`

### Enrollment and progress

- `enrollments(id, student_id, course_id, status, enrolled_at, completed_at, UNIQUE(student_id, course_id))`
- `lesson_progress(id, enrollment_id, lesson_id, status, first_viewed_at, completed_at, last_position_seconds, UNIQUE(enrollment_id, lesson_id))`
- `progress_events(id, enrollment_id, lesson_id, event_type, occurred_at)`

### Assessments and assignments

- `assessments(id, lesson_id, title, instructions, assessment_type, max_attempts, deadline_at, passing_score, status)`
- `questions(id, assessment_id, prompt, question_type, points, position)`
- `question_options(id, question_id, option_text, is_correct, position)`
- `assessment_attempts(id, assessment_id, student_id, enrollment_id, attempt_number, status, submitted_at, score, feedback, graded_by, graded_at)`
- `answers(id, attempt_id, question_id, response_json, awarded_points, feedback)`
- `assignments(id, lesson_id, title, instructions, due_at, max_score, allow_resubmission, status)`
- `assignment_submissions(id, assignment_id, student_id, enrollment_id, attempt_number, text_response, status, submitted_at, graded_by, graded_at, score, feedback)`
- `submission_assets(submission_id, asset_id)`

### Discussions, certificates, notifications, audit

- `discussion_threads(id, course_id, lesson_id NULL, author_id, title, status, created_at, updated_at)`
- `discussion_posts(id, thread_id, author_id, body, status, created_at, updated_at)`
- `certificates(id, certificate_id UNIQUE, enrollment_id UNIQUE, student_name_snapshot, course_name_snapshot, issued_at, storage_key, revoked_at)`
- `notifications(id, user_id, type, title, body, read_at, created_at)`
- `audit_logs(id, actor_id, action, resource_type, resource_id, metadata_json, occurred_at, request_id)`

Indexes include email, course status/category, course instructor, section/lesson ordering, enrollment by student/course, progress by enrollment, attempts/submissions by student and status, discussion by course/lesson and time, notifications by user/read state, and audit by resource/time. Unique constraints prevent duplicate enrollment and duplicate certificate issuance. JSON fields are limited to variable completion rules and response metadata; reportable fields remain relational.

## 7. Authorization and security

- Enforce HTTPS and secure headers at the ingress; redirect HTTP to HTTPS.
- Hash passwords with Argon2id; never log credentials, tokens, submission contents, or private storage URLs.
- Use short-lived access tokens and rotating, revocable refresh tokens in Secure, HttpOnly, SameSite cookies. Protect state-changing browser requests with CSRF controls appropriate to the cookie strategy.
- Apply explicit RBAC plus object-level rules: students access only their own enrollment/progress/submissions/certificates; instructors access only assigned courses; administrators may manage platform resources.
- Rate-limit registration, login, password-reset, upload-intent, and discussion endpoints. Return generic password-reset responses.
- Validate request schemas, content types, file size, filenames, and storage keys. Scan uploaded files where the deployment provides malware scanning; quarantine failures.
- Use least-privilege database, object-storage, and worker credentials. Encrypt data in transit and use provider encryption at rest.
- Audit role changes, account status changes, course publication, asset deletion, grading changes, moderation, certificate issuance/revocation, and administrative exports.
- Use parameterized SQL through SQLAlchemy, safe HTML rendering, output encoding, and dependency/container vulnerability scanning.

## 8. API conventions

Version APIs under `/api/v1`. Return consistent error envelopes containing a machine-readable code, safe message, request ID, and optional field errors. Use pagination for catalog, discussions, notifications, and reports. Use idempotency keys for certificate issuance and other retried commands. OpenAPI generated by FastAPI is the contract for the web client.

Representative endpoints:

- `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `POST /auth/password-reset`
- `GET /courses`, `POST /courses/{id}/enroll`, `GET /me/courses`
- `POST /courses`, `PATCH /courses/{id}`, `POST /courses/{id}/publish`
- `POST /lessons/{id}/asset-upload`, `POST /assets/{id}/download-url`
- `POST /lessons/{id}/complete`, `GET /enrollments/{id}/progress`
- `POST /assessments/{id}/attempts`, `POST /attempts/{id}/submit`, `POST /attempts/{id}/grade`
- `POST /assignments/{id}/submissions`, `POST /submissions/{id}/grade`
- `GET /certificates/{certificate_id}/verify`, `GET /me/certificates`
- `GET/POST /courses/{id}/discussions`, `POST /threads/{id}/posts`
- `GET /reports/...`, `POST /reports/exports`

## 9. Asynchronous work and storage

Large files upload directly from the browser to private object storage using short-lived presigned multipart URLs. The API records an upload intent and finalizes the asset only after size, checksum, type, and optional malware-scan checks pass. Downloads and video playback use short-lived presigned URLs or an authorized streaming proxy.

Celery tasks handle email notifications, certificate PDF generation, CSV report exports, scan/finalize workflows, and cleanup of expired upload intents. Tasks are idempotent, retry with bounded exponential backoff, and record failure state for operational review. Redis is not the source of truth for grades, progress, or certificates.

## 10. Completion and certificate rules

Each course stores versioned/configurable completion rules: required lessons, required assessments, assignment requirements, and minimum passing thresholds. A transaction recalculates progress after each completion/grading event. When all rules pass, certificate issuance is an idempotent command protected by the unique enrollment constraint. The certificate stores name/course snapshots so a later profile or course rename does not alter an already issued credential.

## 11. CI/CD and operations

GitHub Actions runs on pushes and pull requests. Required checks are Ruff formatting/lint, mypy, unit tests, integration tests against PostgreSQL/Redis services, coverage threshold, migration upgrade validation, dependency vulnerability scanning, and Docker build. Pushes to `main` run the test suite as the minimum required workflow; production deployment should require a protected environment and human approval.

Build immutable images, tag them with commit SHA, and deploy API and worker images independently from the same release. Run Alembic migrations as a controlled release step before application rollout. Use readiness/liveness endpoints, rolling deployment, structured logs with request IDs, error tracking, basic latency/error/job metrics, and alerts for failed health checks, queue growth, database saturation, and storage failures.

Back up PostgreSQL daily with encryption and retention policy; enable object-storage versioning/retention where possible. Test restores periodically. Recovery objectives for the initial release are a practical target of RPO 24 hours and RTO 4 hours, subject to selected managed services. Document rollback as image rollback plus forward-compatible migration strategy.

## 12. Performance and availability

Use connection pooling, indexed queries, bounded pagination, response compression, Redis caching for course catalog/configuration where safe, and asynchronous exports. Avoid N+1 ORM queries and load large lesson/course views deliberately. Video buffering and large downloads are excluded from the approximately three-second page/API target. The initial design supports the stated 100 concurrent users with horizontal API/worker scaling when required.

## 13. Privacy and retention

Collect only operationally necessary identity data. Restrict profile visibility, minimize report fields, and avoid exposing student data in certificate verification beyond intended certificate fields. Provide administrator-controlled deactivation/deletion workflows that preserve legally or operationally required audit/grading records according to organizational policy. Define retention periods for audit logs, submissions, notifications, and deleted assets before production launch.

## 14. Testing strategy

- Unit-test services, completion rules, authorization policies, schema validation, and grading calculations.
- Integration-test migrations, repository queries, API authorization, enrollment uniqueness, presigned URL workflows, grading, certificate issuance, and report filters.
- Add end-to-end browser coverage for registration/login, enrollment, lesson completion, assessment submission, grading, certificate access, and discussion moderation.
- Test negative paths: inactive users, unpublished courses, cross-student access, expired URLs, invalid files, exceeded attempts, resubmission limits, and revoked certificates.
- Load-test catalog/dashboard/course paths at target concurrency and verify database/query budgets.

## 15. Deliberate exclusions and future options

Payments, external SSO, native applications, live conferencing, advanced proctoring, automated grading, SCORM/xAPI, multilingual support, HRMS/CRM integrations, and marketplace features are not part of this foundation. If scale or product scope changes, extract reporting/export, media processing, notifications, or search first; retain PostgreSQL as the system of record until an evidence-based migration is justified.
