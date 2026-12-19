# Career-Connect — Technical Interview & System Design Defense Guide

This document prepares the engineer to defend the architecture, authentication, application state machine, and file upload pipelines of **Career-Connect** in technical interviews.

---

## 1. System Overview & Core Invariants

### Q1: What is the core architecture of Career-Connect, and what invariants does it enforce?
**Answer**:
Career-Connect is a full-stack recruitment platform with role-based access control (RBAC):
1. **Role Invariant**: Users are strictly partitioned into `Job Seeker` and `Employer`. Employers can post, edit, and close job vacancies, and inspect applicant resumes. Job Seekers can browse vacancies, filter opportunities, and submit applications. An Employer is barred from applying to vacancies; a Job Seeker cannot create vacancies.
2. **Single-Application Invariant**: A job seeker cannot apply to the same job opening more than once. This is enforced at the database level via a compound unique index: `{ jobId: 1, applicantId: 1 }`.
3. **Cookie-Based Stateless Auth**: JWTs are transferred via `httpOnly` secure cookies with `SameSite=Lax`, mitigating Cross-Site Scripting (XSS) token extraction.

```mermaid
flowchart TD
    subgraph Client ["Vite React Client (Port 5173)"]
        SeekerUI[Job Seeker Portal]
        EmployerUI[Employer Dashboard]
    end

    subgraph Backend ["Express.js API (Port 4000)"]
        AuthMiddleware[JWT & Role Authorization Guard]
        JobService[Job Management Service]
        AppService[Application State Machine]
        UploadService[Cloudinary Stream Handler]
    end

    subgraph Storage ["Cloud Services & Database"]
        MongoDB[(MongoDB 7.0)]
        Cloudinary[Cloudinary Document CDN]
    end

    SeekerUI -->|1. Apply with Resume File| AuthMiddleware
    AuthMiddleware -->|2. Verify Role == Seeker| AppService
    AppService -->|3. Stream Resume| UploadService
    UploadService -->|4. Store PDF/Docx| Cloudinary
    Cloudinary -->>|5. Secure Asset URL| UploadService
    AppService -->|6. Atomic Insert with Unique Index| MongoDB
    MongoDB -->>|7. Success or E11000 Duplicate Key| AppService
    AppService -->>|8. Application Confirmed| SeekerUI

    EmployerUI -->|A. Post New Job| AuthMiddleware
    AuthMiddleware -->|B. Verify Role == Employer| JobService
    JobService -->|C. Insert Job Document| MongoDB
```

---

## 2. Security & Authentication Deep Dive

### Q2: Why did you store JWTs in HTTP-only cookies instead of LocalStorage?
**Answer**:
1. **XSS Protection**: Tokens stored in `localStorage` or `sessionStorage` are directly accessible to any JavaScript running in the browser. If a third-party dependency contains a malicious payload or an XSS vulnerability exists, the token can be exfiltrated via `fetch()`. `httpOnly` cookies cannot be read by `document.cookie`.
2. **CSRF Mitigation**: To prevent Cross-Site Request Forgery (CSRF), we combine `SameSite=Lax` (or `SameSite=Strict`), CORS whitelisting of exact frontend origins (`credentials: true`), and custom request headers (`Content-Type: application/json` or bearer tokens).

### Q3: How are resume file uploads secured against malicious executables?
**Answer**:
1. **MIME-Type & Extension Whitelisting**: The file handler strictly checks both the `mimetype` and file extension, permitting only `application/pdf`, `image/png`, and `image/jpeg`. Executable formats (`.exe`, `.sh`, `.php`, `.js`) are rejected before disk buffering.
2. **Buffer Streaming to Cloudinary**: We avoid persisting files to the server's local filesystem long-term. Files are streamed to Cloudinary, and any temporary buffer is discarded immediately in a `try...finally` block, preventing inode and disk-space exhaustion (DoS).
3. **Payload Size Limits**: Enforced 5MB maximum upload limit via `express-fileupload` limits.

---

## 3. Concurrency & Application Invariants

### Q4: How do you handle race conditions when two identical application requests arrive simultaneously?
**Answer**:
We enforce idempotency at the database tier using a compound unique index in Mongoose:
```javascript
applicationSchema.index({ jobId: 1, "applicantID.user": 1 }, { unique: true });
```
If a user double-clicks the "Apply" button, the first request succeeds (HTTP 201). The second concurrent write hits MongoDB's unique key constraint and throws error code `11000 (DuplicateKeyError)`. The backend catches this specific code and returns a graceful HTTP 409 Conflict: `"You have already applied for this job."`

---

## 4. Failure Modes & Edge Case Matrix

| Failure Mode | Impact | Remediation Strategy |
| :--- | :--- | :--- |
| **Cloudinary Outage during Application** | Resume upload fails | Atomic abort: application document is not persisted unless asset upload returns a valid HTTPS URL. |
| **Job Deleted While Candidate Applying** | Orphan application created | Pre-write check verifies job document `isPosted: true` and not deleted within an active transaction. |
| **Expired JWT Mid-Session** | Unexpected 401 on submit | Client interceptor catches 401, clears user state, and redirects to `/login` with return URL. |
| **MongoDB Atlas Connection Drop** | Failed query | Mongoose connection pool maintains automatic reconnection with exponential backoff. |

---

## 5. Codebase Verification Pointers

- **JWT Authentication & Role Middleware**: `backend/middlewares/auth.js`
- **Application Controller & Unique Checks**: `backend/controllers/applicationController.js`
- **Job Posting Controller**: `backend/controllers/jobController.js`
- **Cloudinary Setup**: `backend/server.js`
- **Docker Compose & Deployment**: `Dockerfile`, `backend/Dockerfile`, and `docker-compose.yml`
