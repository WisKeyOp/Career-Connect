# Career-Connect — Agent Operating Guidelines & Security Boundaries

## Auth & Railway Operational Rules (Strict)

### 1. Auth Implementation Invariants
- Use standardized authentication architecture. For MERN API, manage sessions exclusively via `HttpOnly; Secure; SameSite=Lax` cookies. Never store auth tokens or session secrets in `localStorage` or `sessionStorage`.
- All OAuth flows MUST use PKCE (`S256`) and validate the cryptographic `state` parameter to prevent authorization code interception and CSRF.
- Account Linking Guardrail: Only auto-link an OAuth identity to an existing email/password account if the OAuth provider explicitly asserts `email_verified: true`.
- Always configure reverse-proxy trust (`app.set("trust proxy", 1)` in Express) so `X-Forwarded-Proto` resolves to `https://` behind Railway's edge proxy.
- Maintain a clean `.env.example` with placeholder keys for every required auth variable (`JWT_SECRET`, `AUTH_SECRET`, `APP_URL`, `FRONTEND_URL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`). Never hardcode secrets or callback URLs.

### 2. Railway CLI Boundaries
- **NEVER** run `railway variables`, `env`, `printenv`, or `cat .env` to inspect secret values. Verify variable names strictly against `.env.example`.
- **NEVER** push or deploy directly to the `production` Railway environment without explicit human confirmation. Target `staging` or `dev` by default.
- Allowed Railway CLI commands: `railway status`, `railway logs`, `railway up --detach` (staging only), and `railway run` for database migrations after showing the migration diff.
- If an OAuth `redirect_uri_mismatch` or missing env var error appears in `railway logs`, report the exact expected variable name and callback URL for the user to update manually in the Railway dashboard and OAuth provider console.

### 3. Secret Injection Standard
- Inject production secrets (`DB_URL`, `JWT_SECRET`, `CLOUDINARY_*`, `AUTH_SECRET`) strictly via Railway Dashboard variables or Project Tokens, never through agent prompts or terminal print statements.
- Use Railway reference variables (`DATABASE_URL=${{MongoDB.DATABASE_URL}}`, `APP_URL=https://${{RAILWAY_PUBLIC_DOMAIN}}`) to eliminate configuration drift.
