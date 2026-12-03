# Project profile

Read by the head developer and every sub-agent before work. Fill in during `/head-developer:onboard`; keep it current. Facts only; no secrets (never paste keys or passwords here).

Items marked **(to confirm)** are still open questions for Joe.

## Client and product
- Client / agency: Joe's own product (personal project, not for an agency).
- Product in one paragraph: Pilates Studio (working name). A session-planning and client-tracking tool for classical Pilates instructors, built first for Joe's wife, a classically trained instructor at a boutique apparatus studio. Replaces index cards, Notes and memory. Four areas: Clients (list plus profile with Overview, Health, 3-Month Plan, Assessment, Handoff tabs), Session Builder (ABC guided or free-form), Class Builder (six themes, class library) and Reference Library (PDF upload with text search via pdf.js). Not a scheduler, billing or general fitness app.
- Users and roles (who signs in, how): one instructor. A single shared password on the login screen, checked in the browser; session flag in `sessionStorage`. No accounts or roles.
- Owner's goals for the next 1 to 3 months: v3 redesign. The v2 design is judged "still too basic"; a v3 brief has been written for Claude Design (`claude-design-brief.md`, `claude-design-prompt-full.md`), starting with Clients. Then rebuild the app to the new design without losing features or data. (Confirmed 2026-12-03.)

## Environments and URLs
| Environment | Branch | App URL(s) | Data stores |
|---|---|---|---|
| Local demo | any | http://localhost:8743 (`static` in `.claude/launch.json`) | browser localStorage and IndexedDB on this machine |
| Staging | `staging` (exists locally and on origin) | none hosted | none |
| Production | `main` | not in use yet (confirmed 2026-12-03) | none yet |

## Stack
- Repo: **public** GitHub repo `joelostudios/pilates-teacher-app` (default branch `main`, plus `staging`). Everything committed is world-readable.
- Hosting: none. Single self-contained `index.html`, no build step, no backend. Not in use by anyone yet, so there is no real data to protect today.
- Database and auth: none server-side. Data in `localStorage` keys `sg_clients`, `sg_sessions`, `sg_class_library`, `sg_apparatus`, `sg_custom_conditions`, `sg_schema_version` (currently `2`, with a migration from v1). PDFs in IndexedDB `sg_reference_db`. Data lives only in the browser it was entered in: no sync, no backup.
- Other services: Google Fonts; pdf.js 3.11.174 from cdnjs.
- Plan limits worth knowing: browser storage quotas (PDFs in IndexedDB can be large).

## Production identifiers (never touch without the owner's OK)
- Domains: none known yet.
- GitHub repo `joelostudios/pilates-teacher-app` (public): pushes to `main` need Joe's OK.
- Database project refs: none.
- Other base or workspace IDs: none.
- Once the instructor starts using it, her browser data counts as production: never ask for it, export it or use it for testing.

## Commands
- Run locally: preview server `static` (python3 http.server on 8743), then open `/index.html`.
- Test suites: none yet.
- QA runner: none yet (browser-driven QA through the preview).
- Screenshots for docs: browser pane screenshots of the local preview with demo data.
- Production gate: none yet.

## Test accounts and fixtures
- Test user pattern: not applicable (single password). Use demo clients only (for example Maya Chen, Robert Kim, Priya Anand).
- Where test keys live: none needed.
- Fixtures: in-code seed data (117-exercise catalogue, 19 apparatus, `CONDITIONS_LIBRARY`, `THEMES`). Reference PDFs in `Pilates PDFs/` are licensed training manuals: local use only, never commit to a public repo or publish.

## Docs and tracking
- Task tracker and list: Markdown backlog in the repo, `docs/BACKLOG.md`.
- Help docs destination and registry file: `docs/help/` with `docs/help/REGISTRY.md`.
- Test case docs: acceptance criteria in `pilates-app-user-stories.md` (10 stories).
- Architecture or DevOps wiki: none.
- Security register: `docs/security/OPEN.md`.
- Production checklist: `PRODUCTION-CHECKLIST.md`.
- QA reports: `docs/qa/`. UX reports: `docs/ux/`.

## Brand and design system
- Brand guide location: `brand-guide.md`; audience in `ideal-customer-profile.md`; design briefs `claude-design-brief.md`, `claude-design-prompt.md`, `claude-design-prompt-full.md`.
- Design handoffs: `pilates-app-redesign/` (v2 Claude Design bundle, `.dc.html` prototypes plus screenshots); zips `Pilates app redesign-handoff.zip` and `pilates-studio-design-export.zip` are copies of earlier bundles.
- Tokens or CSS files: CSS variables at the top of `index.html` (`:root`).
- Fonts and colours: live app is v2 (Cormorant Garamond plus Inter, sage green). Brand guide target is clay / olive / brass with Fraunces plus Karla. v3 is expected to push past both.
- Heading and copy rules: British English, no em dashes. Instructor-to-instructor voice. Health copy is educational, never diagnostic, always with the disclaimer.

## People
- Who does what: Joe is product owner. The instructor (Joe's wife) is the primary user and the source of feedback.
- Who to draft messages to for which topics: none.

## House rules for this client
- Tools we must not write to: Joe's work ClickUp and Notion workspaces (keep this project out of them).
- Anything that always needs the owner's OK beyond the playbook: anything that could touch the instructor's real data (schema changes, migrations, storage key renames).
- Compliance: client health and condition notes are sensitive personal data (UK GDPR special category if she works in the UK). Keep them on-device or in a properly secured store; never in fixtures, the repo or a tracker. **(to confirm jurisdiction)**
