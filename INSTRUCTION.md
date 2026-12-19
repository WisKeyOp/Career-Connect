# Career-Connect Project Log & Instructions

This file maintains the architectural flow, role-based workflows, database schemas, failure mitigation strategies, and Mistake Log for the Career-Connect recruitment platform.

---

## 1. Architectural Flow

**Career-Connect** is a multi-tenant applicant tracking system engineered using the MERN stack (MongoDB, Express.js, React.js, Node.js).

```
          [Job Seeker Portal]               [Employer Portal]
                   │                                │
                   ▼ (JWT + Job Seeker)             ▼ (JWT + Employer)
          [Express.js Auth Middleware (isAuthenticated & Role Guard)]
                   │                                │
                   ├────────────────────────────────┤
                   ▼                                ▼
        [Application Controller]             [Job Controller]
                   │                                │
                   ▼                                ▼
       [Cloudinary Document Bucket]         [MongoDB Atlas]
```

### Key Architectural Reference
- Complete HLD, LLD, and Data Contracts are documented in [SYSTEM_DESIGN_HLD_LLD.md](file:///d:/Desktop/Personal%20Projects/Career-Connect/SYSTEM_DESIGN_HLD_LLD.md).

---

## 2. Failure-Mode Analysis & Error Logging

### A. Cross-Role Privilege Escalation
- **Failure Mode**: Job seekers invoking employer-only routes (`/api/v1/job/post`) to publish unauthorized job postings.
- **Mitigation**: Enforced server-side `req.user.role === "Employer"` verification on all requisition mutating endpoints.

### B. Resume MIME-Type Injection
- **Failure Mode**: Uploading executable payloads (.exe/.sh) disguised as resume attachments.
- **Mitigation**: Restricted file uploads strictly to `application/pdf`, `image/png`, `image/jpeg`, and `image/webp`, verified file extensions, and delegated binary hosting directly to Cloudinary CDN via `{ resource_type: "auto" }`.

### C. Hardcoded 1500px Viewport Overflow Clipping
- **Failure Mode**: When viewports are under 1500px (all mobile phones, tablets, and 1080p desktop monitors with scaling), horizontal content was clipped and unscrollable due to `min-width: 1500px` combined with `* { overflow-x: hidden; }`.
- **Mitigation**: Eliminated all 12 instances of `min-width: 1500px;` across container classes, standardizing on fluid `width: 100%; max-width: 1500px; margin: 0 auto;`.

### D. Regular Expression Denial of Service (ReDoS) on Job Search
- **Failure Mode**: Unescaped `category` query parameter passed directly to `{ $regex: category, $options: "i" }` allowing malicious regexes to trigger catastrophic backtracking in the V8 runtime.
- **Mitigation**: Sanitized query input with escape string substitution `replace(/[.*+?^${}()|[\]\\]/g, "\\$&")` and clamped max length to 100 characters.

### E. Express Middleware Ordering
- **Failure Mode**: Registering `app.use(errorMiddleware)` before routes prevents uncaught exceptions from reaching the central error handler.
- **Mitigation**: Positioned `app.use(errorMiddleware)` strictly as the terminal middleware in `app.js`.

---

## 3. Mistake Log

### Entry 01
- **Mistake**: Used `print()` for debugging in production-ready agents.
- **Why**: Zero observability and hard to filter.
- **Rule**: Use structured logging with context.
- **Check**: Reject any PR with `print()` in core logic.

### Entry 02
- **Mistake**: Forgot `None` checks in LangGraph state transitions.
- **Why**: Brittle flow and hidden runtime crashes.
- **Rule**: Validate state at every boundary.
- **Check**: Verify optional fields before transition logic.

### Entry 03
- **Mistake**: Hardcoding `min-width: 1500px` across responsive layout containers.
- **Why**: Breaks layout on all standard mobile and laptop screens (<1500px), clipping forms and navigation without scroll.
- **Rule**: Containers must always be fluid: `width: 100%; max-width: {breakpoint}px; margin: 0 auto;`.
- **Check**: Audit CSS for any `min-width` rules exceeding viewport widths.

### Entry 04
- **Mistake**: Restricting candidate resume uploads to image formats only (`image/png`, `image/jpeg`, `image/webp`).
- **Why**: Prevents candidates from uploading industry-standard PDF resumes.
- **Rule**: Candidate document upload handlers must always support `application/pdf` with Cloudinary `{ resource_type: "auto" }`.

### Entry 05
- **Mistake**: Constructing dynamic MongoDB regex filters directly from unescaped user query strings.
- **Why**: Susceptible to ReDoS attacks freezing the single-threaded Node.js event loop.
- **Rule**: Always escape regex metacharacters before executing `{ $regex: query }`.

---

## 4. Auth Standardization & Railway Operational Security Protocol

### A. Architectural Invariants
1. **Reverse Proxy Trust**: Configured `app.set("trust proxy", 1)` in `backend/app.js` to ensure Railway's edge reverse proxy forwards `X-Forwarded-Proto` correctly resolving to `https://`.
2. **Session Cookie Isolation**: Hardened `backend/utils/jwtToken.js` with `httpOnly: true`, `secure: process.env.NODE_ENV === "production"`, and `sameSite: "lax"`. Storing session tokens in `localStorage` or `sessionStorage` is strictly prohibited.
3. **OAuth & State Validation**: All OAuth flows require PKCE (S256) and explicit `state` verification. Account auto-linking requires `email_verified: true`.

### B. Agent & Terminal Boundaries (`AGENTS.md`)
1. **Secret Leakage Prevention**: Running `railway variables`, `env`, `printenv`, or `cat .env` is strictly prohibited in agent terminal sessions.
2. **Production Deployment Protection**: Never deploy directly to Railway `production` without human confirmation; target `staging`/`dev` exclusively.
3. **Environment Isolation**: `.env.example` serves as the sole source of truth for required variable schemas.

