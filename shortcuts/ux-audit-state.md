# /ux-audit-state

**When to use:** Health check without running a flow.

---

Inspect the web app in the current tab without running a full user test.

Read whatever client-side state the app uses (localStorage, sessionStorage, IndexedDB, cookies — discover what's there) and cross-reference with the rendered UI. For each top-level record, also INSPECT THE CONTENTS of any large serialized blobs (markdown, JSON strings, base64 payloads) — important fields like "pitch", "title", or "body" are often nested inside, not at the top level.

Report:
- Total record counts, with discrepancies between storage and UI called out
- Status breakdowns (in-progress vs complete, or whatever statuses exist)
- Orphans, duplicates, or entries that look like migration casualties
- Quality of titles, IDs, and other displayed metadata (placeholders, raw input bleeding through, missing fields)
- Inconsistencies in schema across records of the same type (e.g. some records have a field, others don't — likely indicates a generation or migration bug)
- Unrelated keys belonging to other apps (signal of localStorage leakage in development)

Pure inspection — no persona runs.
