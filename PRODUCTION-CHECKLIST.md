# Production checklist

Walk the owner through this one step at a time on release day. Tick each item with evidence.

## Before the release
- [ ] All work for the release is on `staging` and listed in the tracker.
- [ ] Full `qa-tester` pass on staging: no open high bugs.
- [ ] `ux-critic` pass on changed screens (phone, tablet, desktop).
- [ ] `security-reviewer` on the full `main..staging` diff, against production config. Verdict OK or follow-ups agreed with the owner.
- [ ] Help docs updated and screenshots current.
- [ ] Production database changes written as numbered whole SQL files, each with a true/false verify file.
- [ ] Production env vars and third-party settings listed (what, where, value source).
- [ ] Production gate script passes (no placeholders, no known blockers).
- [ ] The owner has smoke-tested staging.

## Release (owner's OK required)
- [ ] Owner runs production SQL (setup, then verify: all true).
- [ ] Owner sets production env vars and settings, one step at a time; verify each.
- [ ] Merge `staging` into `main` and push.
- [ ] Deployment finished; check the live URLs respond and key flows work (read-only checks).
- [ ] Tracker tasks moved to done with evidence; release note drafted for the team.

## After
- [ ] Watch error alerts for 24 hours.
- [ ] Handoff note updated.
