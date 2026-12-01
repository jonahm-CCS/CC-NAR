# CCS-NAR — National Account Review

Public GitHub Pages frontend for Community Concierge Services. No real customer data or credentials are included. The preview is synthetic.

## Publish
In repository Settings > Pages choose Deploy from a branch, main, / (root). Save. The expected URL is https://jonahm-ccs.github.io/CC-NAR/.

## Integration contract
The frontend requires a separately deployed HTTPS API. Set API_BASE in index.html after configuring authentication and CORS. GET /portfolios returns {portfolios:[],national:{}} for authorized CCS staff only. POST /shares accepts {portfolioId} and returns {token} for authorized staff only. GET /review/:token returns one sanitized portfolio. Generate cryptographically random tokens server-side, store hashes, enforce expiration and revocation, rate-limit requests, and never return other portfolios or employee/payroll/financial records in the client response. Do not implement sharing by filtering public data in JavaScript. Configure session authentication and CSRF protection for staff requests.

## CC ingestion
Read authorized management-company, property, schedule, service completion, concern, violation, audit, contract and day-service records from Command Center using a least-privilege server-side identity. Verify actual Firebase schema before writing adapters. Group by immutable management-company IDs, preserve historical assignments, deduplicate logical service events, exclude contractual non-service days, and represent unknown metrics as null. National success rate must be weighted by eligible scheduled events, not average portfolio percentages. Never infer missing completion status as missed. Compare equivalent periods. Maintain data freshness and coverage indicators. Available portfolio inventory and growth opportunities require verified external inventory or CC prospect records.

## Current state
Initial frontend only. Live integration, authentication, sharing backend, complete analytics, and deployment testing remain pending. No real client link can be generated yet.
