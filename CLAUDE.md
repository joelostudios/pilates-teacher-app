# Pilates Studio

This project is run with the `head-developer` plugin. Its playbook (loaded at session start) sets how we work; this file adds project rules. Project facts are in `.claude/project-profile.md`.

## Done includes QA, UX, security, docs and the backlog

Use the plugin's sub-agents to finish any change:
1. `qa-tester` after a change, on the affected areas (full pass before production).
2. `ux-critic` after any UI change and before releases.
3. `security-reviewer` on the diff before every push to `staging` and always before production. Tell the owner about anything high or critical before pushing.
4. `help-docs-writer` after any shipped feature, change, UI tweak or fix.
5. `backlog-manager` when work starts, ships or gets blocked, and after QA, security and UX reports.

None of them push. Anything going to `main` or production needs the owner's explicit OK.

## Rules
- `main` = production, `staging` = staging. Feature branches merge into staging.
- Never delete files; move with `mv -n`. Never open `.env*` files.
- Use `git -C "<dir>" ...`, never `cd <dir> && git ...`.
- British English. Never use em dashes.
- `docs/BACKLOG.md` is the task tracker; help docs live in `docs/help/`.

## This project
- The GitHub repo is **public**. Never commit secrets, real client data, licensed manuals or anything private.
- The app is one self-contained file, `index.html` (vanilla JS, no build step). Run it with the `static` preview server (port 8743).
- Data lives in the browser: `localStorage` keys prefixed `sg_` and IndexedDB `sg_reference_db`. Any change to those keys or shapes needs a migration step (see `sg_schema_version`) and Joe's OK.
- `Pilates PDFs/` holds licensed training manuals. Local use only: never commit, publish or upload them.
- Design inputs: `brand-guide.md`, `ideal-customer-profile.md`, `claude-design-brief.md`, `pilates-app-user-stories.md`, and the v2 handoff in `pilates-app-redesign/`.
- Health and condition copy is educational, never diagnostic, and keeps the disclaimer.
- Demo data only (for example Maya Chen, Robert Kim, Priya Anand). No real client details anywhere.
