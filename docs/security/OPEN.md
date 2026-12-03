# Security register

Open security findings, maintained by `security-reviewer`. Severity: C (critical), H (high), M (medium), L (low). IDs never get reused.

| ID | Severity | Finding | Fix | Status | Opened | Closed |
|---|---|---|---|---|---|---|
| S-1 | H | Login password is a plain string in `index.html`, checked in the browser, and the file is in a **public** GitHub repo, so the password is published. Low impact today (no real data), but never reuse it anywhere. | Treat that password as burned. Before any real use or hosting: real auth (hosted identity provider) or at minimum host behind access control. | open | 2026-12-03 | |
| S-2 | M | Client health notes (special category data) sit unencrypted in browser storage with no backup; clearing the browser loses everything. Nothing real stored yet. | Decide storage before real use: secured backend with backups, or encrypted export and import. | open | 2026-12-03 | |
| S-3 | L | pdf.js and fonts load from CDNs without Subresource Integrity. | Add `integrity` and `crossorigin` attributes, or self-host. | open | 2026-12-03 | |

Risk accepted items need the owner's decision and the date.
