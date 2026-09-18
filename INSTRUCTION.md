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
- **Mitigation**: Restricted file uploads strictly to `application/pdf` and `image/png`, verified file extensions, and delegated binary hosting directly to Cloudinary CDN.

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
