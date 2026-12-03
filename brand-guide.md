# Brand Guide

**Product:** Pilates Studio (working name)
**Purpose of this document:** a concrete, unambiguous visual specification for redesigning the app's UI. Written for Loveable (and any designer) to apply directly — every color, font and measurement below is a decision, not a suggestion to pick from.

---

## 1. The problem with the current look

The app today uses one saturated sage green as its entire color identity, a generic sans-serif for UI text, and default card/shadow treatments. It reads as "AI-generated SaaS template" — competent, but interchangeable with thousands of other apps. Nothing about it says *classical Pilates studio*.

The direction below keeps what already works (warm cream background, a serif for headings, generous rounded corners) and replaces the parts doing the "generic app" damage: a single hero color asked to do everything, and a type pairing with no personality.

## 2. Brand positioning & personality

**Positioning:** the considered, classically-inspired studio companion for instructors who treat teaching as a craft — as premium and precise as the sessions it supports.

**Personality — lead with the left column, never the right:**

| We are | We are not |
|---|---|
| Refined | Sterile / clinical |
| Grounded, warm | Cold, corporate |
| Precise, controlled | Loud, gamified |
| Editorial, heritage-aware | Trendy-tech, gimmicky |
| Quietly confident | Shouty, sales-y |

**Voice & tone**
- Speak instructor-to-instructor, like a trusted peer — not a corporate product voice.
- Health/condition language is educational and careful, never diagnostic ("commonly favored / often avoided," "consult a qualified medical professional") — this is already correct in the app's copy; keep that register everywhere.
- Prefer plain, confident language over cheerful exclamation points. "Session saved." not "Woohoo, all done! 🎉"

**Naming (optional, offered for consideration — not required to act on):**
If you ever revisit the product name, directions worth exploring: *Contrology* (Joseph Pilates' original name for the method), *Powerhouse*, *The Ledger*, *Apparatus*, *C‑Curve*. Not required for this redesign — the visual system below works under the current name too.

---

## 3. Color palette

Replace the single-green system with a three-color signature palette drawn from the physical materials of a classical studio: **terracotta tile and leather straps, deep olive canvas, and brass hardware.**

### Core neutrals (keep — these already work)

| Token | Hex | Use |
|---|---|---|
| `ink` | `#2A2621` | Primary text |
| `ink-muted` | `#7A7068` | Secondary text, labels |
| `ink-faint` | `#A89F93` | Placeholder text, disabled |
| `cream` | `#FAF7F2` | Page background |
| `surface` | `#FFFFFF` | Cards, modals |
| `stone` | `#F0EAE0` | Secondary surfaces, hover states |
| `line` | `#E6DECF` | Borders, dividers |

### Signature palette (new — this is the fix)

| Token | Hex | Role |
|---|---|---|
| `clay` | `#B1583C` | **Primary brand color.** Primary buttons, active nav state, primary links, key CTAs |
| `clay-dark` | `#8F4530` | Hover/pressed state for clay |
| `clay-light` | `#F3E2DB` | Subtle backgrounds behind clay accents (badges, highlighted rows) |
| `olive` | `#4B5A42` | **Secondary brand color.** Secondary buttons, sidebar background, supporting accents |
| `olive-light` | `#DEE5D3` | Success-adjacent badges, secondary highlight backgrounds |
| `brass` | `#A97F3F` | **Tertiary accent.** Small high-value details only: current-item indicators, icon accents, dividers, "featured" markers |
| `brass-light` | `#F1E6CC` | Backgrounds behind brass accents |

### Semantic colors (status, distinct from the brand palette so they never get confused with primary actions)

| Token | Hex | Bg | Use |
|---|---|---|---|
| `level-beginner` | `#4F7A46` | `#E5EFDF` | Beginner badges |
| `level-intermediate` | `#A97327` | `#F5E6C8` | Intermediate badges |
| `level-advanced` | `#8B4B63` | `#F3E1E8` | Advanced badges |
| `warning` | `#B3402C` | `#FBE9E3` | Contraindication / injury warnings |
| `error` | `#A3352A` | `#F8E4E0` | Destructive actions, errors |

**Usage rule:** Clay is the *only* color used for primary calls-to-action ("Save," "Add Client," "Finish"). Olive lives in structural chrome (sidebar, secondary buttons). Brass is scarce and decorative — if more than ~5% of a screen is brass, pull it back. This scarcity is what makes it read as premium rather than decorative clutter.

**Accessibility:** every text/background pairing above meets WCAG AA (4.5:1) for body text at the sizes specified in section 4. Don't substitute lighter tints of `clay` or `brass` behind white/cream text — they were chosen for their darker values specifically to hold contrast.

---

## 4. Typography

**Pairing:** [Fraunces](https://fonts.google.com/specimen/Fraunces) (display/headings) + [Karla](https://fonts.google.com/specimen/Karla) (UI/body). Both are free, variable Google Fonts.

Why this pairing: Fraunces has the same heritage, editorial warmth as the current Cormorant Garamond but with more character and a "soft," slightly imperfect old-style quality that feels crafted rather than templated. Karla replaces Inter as the workhorse font — still a clean humanist sans, but rounder and warmer, so the whole system feels considered rather than default.

```css
@import url('https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,500;9..144,600;9..144,700&family=Karla:wght@400;500;600;700&display=swap');
```

| Role | Font | Weight | Size / line-height |
|---|---|---|---|
| Display (rare — empty states, login) | Fraunces | 600 | 34px / 1.15 |
| H1 (page titles) | Fraunces | 600 | 28px / 1.2 |
| H2 (section titles) | Fraunces | 600 | 20px / 1.25 |
| H3 (card titles) | Fraunces | 500 | 17px / 1.3 |
| Body | Karla | 400 | 14px / 1.55 |
| Body emphasis | Karla | 600 | 14px / 1.55 |
| Small / meta | Karla | 500 | 12px / 1.4 |
| Micro label (uppercase, tracked) | Karla | 700 | 10.5px / 1.3, letter-spacing 0.6px |

Use Fraunces' italic weight sparingly for a single editorial accent per screen at most (e.g. a quoted line from a classical reference document) — never for UI labels or buttons.

---

## 5. Iconography

- Thin line icons only, 1.5–1.75px stroke, rounded caps and joins, no fills except small solid status dots.
- 16–20px in UI chrome, 22–26px for empty-state/feature icons.
- Icons render in `ink-muted` by default, `clay` when representing the active/selected state, `warning` red only for genuine safety alerts.
- Avoid emoji as functional icons in the shipped product (fine for internal prototyping only) — replace with the line-icon set for a cohesive, intentional feel.

## 6. Imagery (if/when photography is used)

- Natural window light, neutral studio tones — wood, cream, terracotta, muted canvas straps.
- Close, tactile crops: hands on a spring, feet in straps, chalked leather — texture over posed smiling stock photography.
- No gym-stock imagery (bright gradients, neon, group high-fives). This is a boutique, precise, quiet world.
- If illustration is needed for empty states, keep it minimal single-line-weight art in the brand palette — never cartoonish or filled-flat-illustration style.

## 7. Mark / logo direction

Primary concept: **the Arc** — a single continuous curved line evoking the spinal C-curve of a Roll Up or Roll Over, the most iconic classical Pilates shape and a literal nod to "controlled articulation," the core philosophy of the method. Rendered as one confident stroke in `ink` or `clay`, paired with the wordmark set in Fraunces 600.

Alternate concept: **the Ring** — a simple open circle referencing the Magic Circle prop. Simpler, slightly more generic, but a safe fallback if the Arc doesn't translate well at small sizes (favicon, app icon).

Either mark should work as a single-color line at 24px (nav bar) and as a monochrome favicon.

---

## 8. UI component language

**Radius**
- Cards, modals, large surfaces: `16px`
- Buttons, inputs, small cards: `9px`
- Badges, chips, pills, toggles: `999px` (full pill)

**Shadow** — always warm-tinted, never pure black:
- Resting card: `0 2px 12px rgba(70, 45, 25, 0.06)`
- Raised / modal: `0 20px 50px rgba(50, 30, 15, 0.16)`

**Buttons**
- Primary: `clay` fill, white text, `clay-dark` on hover.
- Secondary: transparent fill, `ink` text, `line` border, `stone` on hover.
- Ghost/tertiary: text-only in `olive`, no border.
- Destructive: transparent fill, `warning`/`error` text and border.
- *Do not* use olive or brass as a primary-action fill — reserve `clay` exclusively for that role so it stays legible as "the button that moves you forward."

**Cards & surfaces**
- White `surface` on `cream` background, `line`-colored 1px border, resting shadow above.
- Sidebar: `olive`-family dark background (not pure black, not the current bright green) with cream/stone text — see palette above.

**Badges**
- Pill shape, small caps or normal case, background = the semantic-color's light tint, text = the semantic-color's dark value (see table in §3).

**Forms**
- Labels: micro-label style (§4), always above the field.
- Inputs: `stone` or `cream` background, `line` border, `clay` border on focus (not olive) — focus states should always use the primary brand color so they're consistent and instantly recognizable.

**Motion**
- Transitions: 150–220ms, ease-out only. No spring/bounce easing anywhere.
- Rationale: classical Pilates is built on controlled, deliberate movement — momentum and bounce are exactly what the method trains *against*. The interface should carry that same restraint.

## 9. Spacing system

8px base unit. Standard steps: `8 / 12 / 16 / 20 / 24 / 32 / 44 / 60`. Page margins: 32–48px on desktop, 16–20px on mobile. Don't introduce arbitrary in-between values — consistency here is part of what reads as "considered" rather than "assembled."

---

## 10. Quick gut-check before shipping any new screen

1. Is `clay` the only fill color used for the primary action? (If two different colors compete for "most important button," something's wrong.)
2. Is brass used sparingly enough that it still feels special?
3. Would this screen look at home printed in a boutique studio's intake binder — or does it look like generic SaaS?
4. Does anything move with a bounce, spring, or gimmicky flourish? If so, remove it.
5. Is injury/condition information presented with care and warmth, not clinical starkness?
6. Can this be used one-handed, standing up, in under 10 seconds?

If the answer to #6 is no, it doesn't matter how good the rest looks.
