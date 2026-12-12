# Security review

## Summary

The reviewed repository source showed no indication of malware, host command execution, persistence, self-replication, or a mechanism for spreading files or code. This is not a guarantee that the repository or its dependencies are safe: the application was not run, and downloaded dependency code was not audited.

The findings below are application security risks, not evidence of a virus.

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟡 MEDIUM | `PromptToInvoice/backend/server.js`; `PromptToInvoice/backend/routes/aiInvoiceRouter.js` | 33; 185 | The AI generation endpoint is mounted without authentication and uses the server's Gemini API key. If the backend is reachable by untrusted clients, they may consume the operator's quota or incur charges. | 8/10 |
| 2 | 🟡 MEDIUM | `PromptToInvoice/backend/routes/businessProfileRouter.js`; `PromptToInvoice/backend/server.js` | 14-26; 28 | Authenticated uploads accept extensions derived from supplied filenames without a file-type filter, and the upload directory is served publicly. Uploaded active content could be hosted at public URLs; exploitability depends on file type and deployment/origin configuration. No exploitable XSS path was confirmed. | 8/10 |
| 3 | ⚪ LOW | `PromptToInvoice/frontend/context/AuthContext.jsx` | 19, 27, 62 | JWTs are stored in `localStorage`, increasing the impact of a future same-origin script injection. No direct script-injection sink was identified in the reviewed frontend source. | 9/10 |

## Scope and limitations

The review covered root/backend/frontend package manifests and scripts, backend server, routes, authentication, controllers, models and database setup, frontend auth context, components and build configuration, lockfile metadata, and the ZIP archive's file listing. The review did not execute application code or scripts, install dependencies, download or audit dependency source, extract or analyze binary assets, inspect `PromptToInvoice/backend/.env`, or assess deployment topology. Package metadata indicates some dependencies have install scripts, but those scripts were not inspected.

## Recommendations

- Require authentication and suitable rate limiting for AI generation; apply usage limits to protect the Gemini API key.
- Restrict upload types and serve user uploads from an isolated origin or as downloads with safe content headers.
- Keep JWTs out of browser-accessible storage where practical, and maintain strong protection against script injection.
- Before installing or running the application, review dependency install scripts and inspect configuration locally without sharing secrets.
