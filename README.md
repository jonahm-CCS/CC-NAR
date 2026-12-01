# CCS National Account Review

CCS-NAR is a static dashboard for reviewing management company portfolios across Community Concierge Services. The repository contains application code, synthetic example data, and an approved public property snapshot. The published dashboard loads the snapshot automatically.

## Run and import

1. Open `index.html` in a browser or open the published GitHub Pages site.
2. Select **Import properties or QBR** and choose a Command Center snapshot, a Properties CSV export, or a NAR QBR JSON file.
3. Filter the national view by company, state, or property status. Open a company to see its property directory, jump to individual records in Command Center, or export filtered rows as CSV.

Files are parsed in the browser and kept in memory for the current session. A reload clears the imported data. Use **Clear data** to remove it immediately. Each new import replaces the current view.

A Command Center snapshot is a JSON object with `kind: "nar-property-snapshot"`, optional `capturedAt` and `source`, and a `properties` array. Each property can include `id`, `name`, `company`, `companyId`, `status`, `modules`, `units`, `city`, `state`, `zip`, `market`, `region`, and `serviceDays`. Only the name is required. Exported rows without company assignments stay under **Unassigned**. Unknown statuses and missing unit counts stay unknown. Unit totals include the records shown by the current filter.

Current Command Center Properties exports can be missing company assignments, status, and property IDs even when the signed-in Properties page shows those values. A snapshot captured from the active and inactive views preserves that coverage.

A QBR import uses `kind: "nar-qbr-snapshot"` and a `portfolios` array. QBR counts and opportunities come from the supplied review. Verified service performance, concerns, violations, contracts, day services, and growth require their own source records. A property snapshot leaves those fields empty.

## GitHub Pages

In repository **Settings → Pages**, select **Deploy from a branch**, then `main` and `/ (root)`. The expected URL is <https://jonahm-ccs.github.io/CC-NAR/>. Only publish approved property snapshots. Keep credentials outside the repository.

## Live integration

The static dashboard has an optional HTTPS API configuration in `index.html`. Deployment of a compatible authenticated service is required for live sync and client links.

- `GET /portfolios` returns `{portfolios, national}` for authorized staff.
- `POST /shares` accepts `{portfolioId}` and returns `{token}` for authorized staff.
- `GET /review/:token` returns one sanitized portfolio for a valid, unexpired token.

Use a scoped Command Center integration identity and authorize every staff request server-side. Apply CORS and CSRF controls for credentialed requests. Store hashes of random review tokens, expire and revoke them server-side, and limit review responses to the intended customer data. Keep employee, payroll, and internal financial records out of the client response.

When ingesting performance data, verify the Command Center schema and reporting period, preserve historical management assignments, deduplicate service events, and exclude contractual non-service days. Aggregate national service success using eligible service-event counts. Leave missing outcomes unknown.
