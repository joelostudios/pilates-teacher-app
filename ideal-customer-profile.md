# Ideal Customer Profile

**Product:** Pilates Studio (working name) — a session-planning, client-tracking and studio-management tool for classical Pilates instructors.
**Purpose of this document:** ground Loveable's UI/UX decisions in who actually opens this app between clients, under time pressure, standing next to a Reformer.

---

## One-line summary

An independent-minded classical Pilates instructor, 1–5 years into teaching, who manages 10–25 recurring private clients by memory and paper notes today, and needs something fast enough to use in the 90 seconds between sessions — not a practice-management platform, a scheduling tool, or a fitness app for the general public.

---

## Primary Persona: "Elena, the Classically-Trained Instructor"

*(Composite persona, inspired by early-career classical instructors — including the app's original user.)*

| | |
|---|---|
| **Age** | 30–45 (core: 34–40) |
| **Gender skew** | Predominantly women (~85–90% of classical instructors) |
| **Teaching experience** | 6 months – 5 years post-certification |
| **Certification lineage** | Comprehensive classical training (e.g. Real Pilates, BASI, Polestar, Balanced Body, STOTT/Merrithew) — 9–18 months of apprenticeship before ever teaching solo |
| **Employment** | Employee or 1099 contractor at a boutique classical studio — not a solo home-studio owner (see secondary personas) |
| **Studio type** | Apparatus-based classical studio (Reformer, Cadillac, Wunda Chair, Barrels, etc.), occasionally also runs mat or barre group classes at the same studio |
| **Client roster** | 10–25 active private/duet clients, seen 1–3x/week |
| **Session format** | Mostly 1:1 or 1:2 private sessions (40–60 min), plus occasional group mat/barre classes |
| **Tech comfort** | Comfortable daily user of Instagram, Notes app, Google Calendar, iMessage. **Not** a power user of complex SaaS — has likely tried and abandoned an over-built tool before |
| **Device context** | Phone or tablet, often propped on/near the apparatus. Frequently standing, mid-session, with a client present |
| **Income context** | Often paid per session (hourly/1099) — time spent on admin, note-taking or session prep is usually *unpaid* labor done before/after shifts or at home |

---

## A day in her life (before this app)

She arrives 10 minutes before her first client and tries to recall: *Did Maya's lower back flare up last time? What did we cover on Tuesday? Is she still avoiding deep flexion?* The answer lives in a mix of a paper index card in a binder, a note in her Notes app titled "Maya," and her memory. Between clients she has 5–10 minutes to plan the next session — barely enough time to think, let alone write anything down properly. If she's out sick, whoever covers for her gets nothing: no goals, no injury notes, no sense of where the client is in their progression. New clients fill out a paper intake form that gets scanned once and never referenced again.

She is good at her job. The system around her job is the weak point.

---

## Goals & what "success" looks like to her

- Walk into every session already knowing the client's history, goals, and what to avoid — without having to reconstruct it from memory.
- Deliver a session that feels *personalized and considered*, because that's what her clients are paying a premium for (private classical Pilates sessions commonly run $90–180/session — this is a boutique, relationship-driven service, not a commodity gym class).
- Protect clients from re-injury by never forgetting a contraindication.
- Show visible progress over months, not just track what happened in one session.
- Spend less unpaid time on admin outside of paid teaching hours.
- Hand off a client to a substitute instructor without a a 20-minute phone call.

## Pain points this product exists to solve

1. **No continuity between sessions** — "what did we do, and how did they respond?" lives in her head.
2. **No structured long-term progression** — sessions are planned one at a time with no visible arc across weeks or months.
3. **Inconsistent intake** — paper forms, if they exist at all, are filled out once and forgotten.
4. **Injury/condition tracking is informal** — sticky notes, memory, or nothing; a real safety and liability gap.
5. **Session planning has to happen in real time**, in the gap between clients, standing up, often on a phone.
6. **Covering for a colleague (or being covered)** means starting from zero context.
7. **Referencing classical training material** (cueing language, contraindication guidance, sequencing logic) currently means digging through PDFs on a laptop she doesn't have at the studio.
8. **Occasional group/barre classes** need a quick, reusable starting structure — she doesn't want to build one from scratch every time, and doesn't want her private-client tools cluttered with group-class concerns.

## Objections & adoption barriers to design around

- *"I don't want one more app."* → It has to replace her current system (notebook/Notes app), not sit alongside it.
- *"I don't have time to enter years of history."* → Value has to be evident from day one, with a single client, not after a big migration effort.
- *"This feels like a medical record system."* → Health/condition data must feel like a caring instructor's notebook, not a clinical EHR.
- *"I pay for my own tools."* → Price-sensitive; needs to feel worth paying for personally, not just "nice to have."
- *"I'm standing up, not at a desk."* → Must work one-handed, on a phone or propped tablet, with large touch targets and minimal typing.

---

## Secondary personas (support, but don't design *for* first)

**The Studio Owner/Director** — manages a roster of instructors, cares about consistency, safety documentation and substitute coverage across the whole team. May be the one who evaluates or pays for the tool on behalf of instructors. Wants standardization; doesn't personally build sessions day-to-day.

**The Veteran Instructor (10+ years)** — needs far less guidance than Elena. Wants speed: free-form session building, fast swap/suggest, quick history lookup. Will be frustrated by anything that feels like hand-holding or forces a rigid workflow (this is exactly why the app supports both a guided ABC flow *and* a fast free-form flow).

**The Barre-Hybrid Instructor** — teaches classical Pilates as her primary craft but also leads a themed barre or mat group class occasionally. Uses the Class Builder for that slice of her week, but the classical apparatus/condition/plan depth is not her primary need there. This should stay a light, secondary surface — not the app's center of gravity.

## Who this is *not* for

- Instructors leading anonymous, drop-in, high-volume group classes with no ongoing 1:1 relationship (e.g. typical boutique-fitness or big-box gym class formats).
- Yoga-only teachers (different method, different vocabulary, different apparatus).
- General personal trainers outside the Pilates method.
- Studios evaluating a full practice-management suite (scheduling, billing, payments) — this product is about the *teaching content*, not the business operations layer.

---

## What this means for design (for Loveable)

- **Glanceable over exhaustive.** She has seconds, not minutes, between clients. Client status, warnings, and "what's next" should be visible without digging.
- **Thumb-friendly, standing-up UI.** Large tap targets, minimal required typing, forgiving of a quick glance-and-tap workflow rather than sustained focused data entry.
- **Warm, not clinical.** Health and injury data should read like a trusted notebook kept with care, not a medical chart.
- **Premium, not generic SaaS.** Her clients are paying boutique prices for a considered, personal experience — the tool she uses to deliver that should look and feel like it belongs to that world, not to generic productivity software.
- **Two speeds, one app.** Guided structure for the less experienced or a new client; fast, low-friction paths for the veteran instructor who already knows exactly what she wants to do.
- **Controlled, deliberate motion.** Classical Pilates' own philosophy is precision and control over momentum — the interface's motion and interaction language should feel the same way: calm, intentional, never bouncy or gimmicky.
