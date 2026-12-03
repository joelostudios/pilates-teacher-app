# Design Brief for Claude Design: Pilates Studio, v3

**Read this whole document before designing anything.** This is the third pass at this product's design, not the first. The goal here is a real leap in quality and distinctiveness — not another incremental reskin.

---

## 0. Where this stands right now (read this first)

1. **v1** — a plain, hand-built vanilla-JS studio app: client list, a hardcoded exercise library, and an algorithmic "generate this week's classes" feature. Functional, visually generic.
2. **v2** — Claude Design was used to redesign it into four screens (Clients, Session Builder, Class Builder, Reference Library) with a sage-green/cream/serif visual language. That design was implemented into production code, extending the underlying feature set considerably (structured client conditions, a rolling 3-month plan, an assessment form, a substitute-handoff view, ABC vs. free-form session building, theme-based class building, a searchable reference library with real PDF upload).
3. **v2.5** — an Ideal Customer Profile and a brand guide (both attached) were written and handed to Loveable to push the visual design further: a three-color "clay / olive / brass" palette replacing the single sage green, and a Fraunces + Karla type pairing replacing the generic serif + Inter.
4. **Verdict on all of the above: still too basic.** Palette and font swaps alone haven't fixed the real problem. **This brief exists to name that problem precisely and ask you to solve the actual thing, not the color of the thing.**

You have full creative license to make bold structural and interaction changes, not just visual ones. This is a design exploration, not a literal spec to reskin — the coding implementation happens afterward and can adapt to whatever you propose (that's exactly what happened last time: your earlier output was a set of `.dc.html` prototypes that got faithfully re-implemented as a real app afterward).

---

## 1. What this actually is

A session-planning and client-tracking tool for **classical Pilates instructors** — built originally for the founder's wife, a classically-trained instructor about a year into her career at a boutique studio. It replaces paper index cards, a Notes app, and memory with a single place to track clients, plan sessions in real time, and hand off safely to a substitute.

This is **not** a general fitness app, not a gym-class scheduler, and not a practice-management/billing suite. It is specifically about the *teaching content*: what a client's body needs, what's been done with them before, and what to do next.

## 2. Who it's for (full profile attached as `ideal-customer-profile.md` — key points below)

- **30–45 year old classically-trained Pilates instructor**, 6 months–5 years into teaching, working at a boutique apparatus-based studio (Reformer, Cadillac, Wunda Chair, etc.), not a big-box gym.
- Manages **10–25 recurring private clients**, seen 1–3x/week for 40–60 minute 1:1 sessions.
- Uses the app **standing up, next to the apparatus, in the 60–90 seconds between clients** — often on a phone or a tablet propped nearby. This is the single most important design constraint and it is currently not reflected anywhere in the visual design, only in the interaction logic.
- Her clients pay **$90–180 per private session** — this is a boutique, premium, relationship-driven service. The tool she uses to deliver it should feel like it belongs in that world, not like generic business software.
- Injury/condition data must read as a **caring instructor's notebook**, never as a clinical chart.
- Two very different comfort levels use the same app: a **newer instructor** who benefits from guided structure (hence the ABC session format), and a **veteran** who wants pure speed (hence free-form). The design should visibly support both without one feeling like training wheels.

## 3. Diagnosis: why it still reads as basic

This is the part worth designing against directly.

**a. Every screen is the same template.** Sidebar, page header with a button top-right, then a grid of identical white rounded-corner cards with a 1px border and a soft shadow. Client cards, theme cards, document cards, format-selection cards — visually indistinguishable from each other and from any generic SaaS dashboard (CRM, project tracker, admin panel). Changing the accent color doesn't fix this; the *shape language* itself is the generic part.

**b. Nothing about the layout is specific to Pilates.** This is an intensely physical, visual domain — apparatus, the body, movement, spinal articulation — and none of that shows up structurally. It's all text-in-a-box: forms, lists, tabs. There is no moment in the product that could only exist for this subject.

**c. Icons and imagery are placeholders, not a system.** Class Builder's theme "icons" are literally solid-colored dots. The sidebar uses default emoji. There are 16+ distinct pieces of apparatus and this is never used as a design opportunity (a real icon set, a visual apparatus picker, anything beyond a `<select>`-equivalent list).

**d. Typographic hierarchy is timid.** Sizes step down in small, safe increments everywhere. There's no single moment of real scale contrast — nowhere the design commits to something big, confident, or editorial. A client's name on their own profile is the same visual weight as a form label three sections down.

**e. No motion or craft signals.** No considered hover/press states, no transitions with intention, nothing that suggests the interface was made with the same care as the practice it supports. (The brand guide already proposes a rationale for this — Pilates is controlled, deliberate movement; the interface's motion language should carry that same restraint rather than having none at all.)

**f. The "standing up, phone in hand, 90 seconds" reality has never driven a layout decision.** Today's responsive behavior is a desktop dashboard that collapses to fit a phone. Nothing was designed mobile/tablet-first, kiosk-style, for genuinely fast one-handed use during a session.

**g. It doesn't feel like the $90–180/session world it serves.** Nothing here signals boutique or premium the way the actual service does.

## 4. What "better" should actually mean here

Concrete permission, not just a mood:

- **Break the one-card-shape-fits-all pattern.** Different content deserves different structural treatment — a client profile, a session-in-progress, and a document library are not the same kind of thing and shouldn't look like the same kind of thing.
- **Find a real visual metaphor from the subject** and let it structure something, not just decorate a logo. Candidates already floated: the spinal C-curve/arc (the Roll Up, "controlled articulation" — the core philosophy of the method), the apparatus itself as a literal visual element, a session's arc from warm-up through cool-down rendered as an actual shape/flow rather than a plain vertical list.
- **Design a real icon system for the apparatus list** (Reformer, Mat, Cadillac, Wunda Chair, Pedi Pull, Foot Corrector, Tower Mat, Spine Corrector, Small/Ladder Barrel, Wall, Dumbbells, Guillotine, Baby Arm Chair, Magic Circle, plus user-added ones) — this is a gift of a design opportunity and it's currently unused.
- **Commit to at least one moment of real typographic scale** — somewhere the type gets big and confident, not just incrementally larger than the line above it.
- **Design the standing-up, one-handed, tablet-propped-on-the-Reformer use case as a first-class mode**, not a squeeze-down of desktop. Consider what a kiosk-style session-builder view would look like if it were designed for that context from scratch.
- **Let it feel premium.** Boutique-hospitality, considered-object energy — closer to a nice hotel's own app or a high-end wellness brand than to Salesforce or Notion.
- **Keep — don't necessarily copy exactly, but keep in mind** — the existing brand direction as a floor, not a ceiling: warm cream/ink neutrals, a three-color signature system (clay as the *only* primary-action color, olive as structural/secondary, brass as a genuinely scarce accent), Fraunces + Karla for type. Full spec in `brand-guide.md`. You are explicitly encouraged to push further than that document did — it fixed the palette; it didn't fix the shape language.

## 5. What the product actually has to do (functional scope — don't lose this in the redesign)

Full acceptance-criteria-level detail is in `pilates-app-user-stories.md`. Screen-by-screen, today:

**Clients** — a list of clients (avatar, name, experience level, condition count) → a profile with five tabs:
- *Overview*: goals, recent session history with goal-tag pills, current 3-month-plan focus, active conditions, a "+ New Session" entry point.
- *Health*: structured conditions (searchable library + custom entries) each opening an educational reference panel (favored/avoided movements, always with a non-diagnostic disclaimer); a symptom log with the same kind of educational reference lookup.
- *3-Month Plan*: a rolling 12-week apparatus/focus plan, current week auto-derived from a start date, inline per-week editing, an "ending soon" prompt to extend, and a way to start a session directly from a given week (pre-filling that week's apparatus).
- *Assessment*: a 4-section intake form (Goals / Lifestyle / Experience / Contraindications) with per-section completion and an overall progress bar — explicitly save-as-you-go, not a single long form.
- *Handoff*: an at-a-glance summary and a generated "substitute handoff" view — safety-first, no editing controls, meant to be shared with a covering instructor.

**Session Builder** — entered per-client (from their profile, or from a specific 3-month-plan week). Two formats: a guided 3-stage **ABC wizard** (assessment apparatus → diagnostic apparatus → targeted exercises, for newer/beginner clients) and an open **free-form** block builder (any apparatus, any order, for advanced clients). Shared across both: an optional mobility warm-up segment, four goal tags (Strengthen / Stretch / Stamina / Stability), an exercise picker that can pull from the full exercise catalog *or* from the Reference Library (with a link back to source), a "suggest exercises" assist and a swap-for-alternative action, and inline warnings when a chosen exercise conflicts with a client's logged condition. Ends in a read-only session summary before saving.

**Class Builder** — client-agnostic. Pick one of six themes (Full Body Connection, Stretch & Strength, Lateral Focus, Core Foundations, Postural Reset, Power Flow) to generate a suggested group/barre class structure, then reorder/add/remove and save to a reusable class library (open to keep editing, or duplicate as a template for a new class).

**Reference Library** — a searchable set of classical training documents; upload a real PDF and it's text-extracted and becomes genuinely keyword-searchable (not just a filename); linked into Session Builder so an exercise can be added to a session directly from a reference document.

Underlying data model highlights, if useful: a 117-exercise catalog tagged by apparatus/difficulty/body-region, a 19-item extensible apparatus list, a 10-condition reference library plus studio-wide custom conditions, and a migration path from the product's earlier schema (so this has real users' data behind it, not just a demo).

## 6. Current implementation, as it exists today

`index.html` (attached) is the live, working app — a single self-contained file, no build step. It is the ground truth for exactly what exists right now: every screen, every color value, every interaction. Open it directly to see the current state rather than relying on a description of it. Treat its *feature set and data model* as the thing to preserve; treat its *visual and structural design* as the thing this brief is asking you to move past.

## 7. Deliverable

New concept designs for the four core screens (Clients — list + profile, Session Builder, Class Builder, Reference Library), demonstrating a genuinely distinctive visual and structural direction per section 4 above — not a color/font pass on the existing layout. Prototype in whatever your normal `.dc.html` format is; a coding agent will take it from there, the same way it did last time.

---

**Attachments accompanying this brief:** `ideal-customer-profile.md`, `brand-guide.md`, `pilates-app-user-stories.md`, `index.html` (current live app).
