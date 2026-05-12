# Final Berkshire Hathaway Redesign

A redesign of `berkshirehathaway.com` grounded in the synthesis of Apple's Human Interface Guidelines and Warren Buffett's 1996 Owner's Manual. Built as the final UX/UI project of my Pursuit fellowship.

**Loom walkthrough:** https://www.loom.com/share/9787789f4a3a453883a8af9668629ab5

---

## What's in this repository

### Working mock

**Live demo:** https://nessaisling-lab.github.io/Final-Berkshire-Hathaway-redesign/

- `index.html` — Single-file HTML mock. Six routed pages, no build step, ~80KB. Loads on a 2003 laptop. Open in any browser, or visit the live demo above.
- `berkshire-annotated-letter-print-proof.pdf` — Print proof of the annotated 2025 letter. Four US-letter pages.

### Design system (Figma spec)

- `figma-spec.md` — Single source of truth for the Figma rebuild. 18 color tokens, 13 text styles, spacing variables, 15 components, 6 screen blueprints, WCAG 2.2 AA accessibility rules.
- `figma-prompt.md` — Master prompt for scaffolding the Figma file via AI tooling (Figma Make, Builder.io Visual Copilot).
- `figma-roadmap.md` — 7-hour manual roadmap for building the Figma file by hand.

### Companion documents (the mailing packet)

- `berkshire-design-principles.docx` / `principles.txt` — Seven paired principles, each binding an Apple HIG claim to an Owner's Manual claim.
- `berkshire-redesign-comparison.docx` / `comparison.txt` — A letter to Warren Buffett comparing the live site to the redesign and presenting four directions for revision.
- `berkshire-redesign-rationale.docx` / `rationale.txt` — Eight-section intellectual rationale for synthesizing the two design traditions.
- `berkshire-redesign-changelog.docx` / `CHANGELOG.txt` — Append-only artifact log.
- `THREAD-LOG.txt` — Append-only decision log.

### LinkedIn artifacts

- `linkedin-post.md` — Three drafts of the announcement post + posting checklist.

---

## Design philosophy

> Where Apple's HIG and the Owner's Manual disagree, the Owner's Manual governs.

The redesign inherits its stance toward the reader from Buffett's Owner's Manual and its stance toward the screen from Apple's HIG. Restraint as candor. Frugality as style. Time as the hero.

### The seven paired principles

1. **Time is the hero** — Apple's ten-year design horizon meets Buffett's "favorite holding period is forever."
2. **A circle of competence, drawn visibly** — Apple's clarity meets Buffett's "never invest in what you cannot understand."
3. **Margin of safety, in a hundred small places** — Apple's "the best error is the one the user never made" meets Buffett's "Rule No. 1: never lose money."
4. **Intrinsic value over market price** — Apple's deference to content meets Buffett's "price is what you pay, value is what you get."
5. **Candor as house voice** — Apple's honest materials meet the Owner's Manual's Principle 7.
6. **Frugality, read as style** — Apple's reduction meets Buffett's "we will reject interesting opportunities rather than over-leverage."
7. **Partnership voice, not corporate voice** — Apple's direct warm writing meets the Owner's Manual's "owner-partners."

---

## What this redesign refuses, on principle

| Refused | Reason |
|---|---|
| Newsletter signup modals | Treats the reader as a conversion |
| Cookie banners beyond legal minimum | Theater |
| Live chat bubbles | Wrong medium for the relationship |
| Skeleton screens / loading shimmers | Frugality |
| Marketing video | Not a marketing site |
| Drone shots of Omaha headquarters | Not a brand site |
| Parallax hero sections | Not a portfolio |
| Animated stock tickers | Price ≠ value |
| "Trending now" / "Most read" rails | Engagement bait |
| Third-party analytics beyond legal minimum | Trust |
| Social-login prompts | The reader is an owner, not a user |
| Push-notification prompts | Same |

Each pattern is named explicitly so a future revision can refuse it for the same reason.

---

## Tech stack

- **HTML mock:** vanilla HTML / CSS / JavaScript. No frameworks. No build step. Variable fonts (Fraunces, Source Serif 4, Inter) via Google Fonts with preconnect.
- **Figma:** Design tokens, components with auto-layout, WCAG 2.2 AA compliant.
- **Companion documents:** Microsoft Word (`.docx`) + plain text (`.txt`) companions for grep-friendliness and screen-reader compatibility.
- **Print stylesheet:** `@media print` with US Letter / 1.5in margins / Georgia 12pt body. Annotated edition prints as 4-page correspondence.

---

## How to view the mock

```bash
# Just open the file in a browser.
open index.html
# Or on Windows:
start index.html
```

No server required. No npm install. No build.

Or skip the clone entirely and visit the live demo:
**https://nessaisling-lab.github.io/Final-Berkshire-Hathaway-redesign/**

---

## License

This is a portfolio / educational project. The redesign is not affiliated with Berkshire Hathaway Inc. The 2025 annual letter content used in the annotated-letter feature is fictional, written in the voice of the 2024 letter for design demonstration purposes. The corporate address (3555 Farnam Street, Omaha, NE 68131) is publicly known.

---

## Built by

Aisling Ld Pursuit — final UX/UI project of the Pursuit fellowship, May 2026.

Loom walkthrough: https://www.loom.com/share/9787789f4a3a453883a8af9668629ab5
