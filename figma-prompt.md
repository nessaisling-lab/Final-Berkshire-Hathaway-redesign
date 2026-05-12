# Figma Master Prompt — Berkshire Hathaway Redesign

Paste this into Figma Make (or any AI Figma plugin like Builder.io Visual Copilot, Magician, etc.) along with the attached `figma-spec.md`. Use it to scaffold the tokens, components, and a first-pass home screen. Then polish manually.

---

## PROMPT (paste this in)

```
Build a Figma design system and screen set for a redesigned
Berkshire Hathaway corporate website. The design philosophy
synthesizes Apple's Human Interface Guidelines with Warren
Buffett's Owner's Manual: editorial restraint, partnership
voice, candor, frugality, and long-term thinking. The site
should feel like a printed annual report, not a fintech
dashboard.

Use the attached figma-spec.md as the single source of truth
for every token, component, and screen. Do not invent tokens
or deviate from the spec.

DELIVERABLES (in this exact order):

1. Tokens page
   - Create color styles for every entry in section 1
     (Color Tokens) of the spec, named exactly as written
     (e.g., "bg/page", "ink/primary", "accent/gold").
   - Create text styles for every entry in section 2
     (Typography), named exactly as written (e.g.,
     "display/hero", "body/lg", "numeric/stat"). Use
     Fraunces for display, Source Serif 4 for body, Inter
     for numerics — all from Google Fonts.
   - Create local variables for spacing (space/0 through
     space/9) and radii (radius/sm, radius/md, radius/none)
     from section 3.

2. Components page
   - Build each of the 15 components in section 4 as a
     Figma component, with the variants listed.
   - Use auto-layout on every component.
   - All interactive components must include a "focus" state
     with a 2px outline using the "focus" color token,
     offset 3px.
   - Minimum touch target: 44x44px on any button or
     interactive element.

3. Screens — Desktop page
   - Build the Home screen first, at 1440px wide, following
     section 5.1 (Screen 1 — Home) of the spec.
   - Use the components from step 2. Do not redraw elements
     inline.
   - Apply text styles by name. Do not hardcode font sizes.
   - Apply color styles by name. Do not hardcode hex values.

4. Accessibility annotations
   - On the Home screen, add numbered sticky-note annotations
     showing the keyboard tab order (start at the skip link,
     then controls strip, then masthead nav, then main
     content top-to-bottom, then footer).
   - Add a separate sticky note next to any text/background
     pair that uses tokens "ink/tertiary" or "accent/gold"
     stating the WCAG contrast ratio.

CONSTRAINTS:

- Honor all exclusions in section 9 of the spec. Do not add
  modals, live chat, newsletter prompts, cookie banners,
  skeleton screens, photographs of executives, or any pattern
  the spec refuses on principle.
- The hero of the home page is a 60-year book-value chart on
  a log scale (1965 → 2025, $19 → $460,210). Build the chart
  as an SVG placeholder frame at 1000x400 with the four
  gridlines and axis labels visible. Do not attempt to plot
  the line in this pass — leave a note "REPLACE WITH FIXED
  CHART (see figma-spec section 5.1)".
- All long-form text frames must use a max width of 720px
  for the annotated letter body and 640px for general
  reading text. This enforces the 65-character reading
  measure.
- Use placeholder text from the live mock where possible.
  If absent, generate prose in the partnership voice (first-
  person plural, plain language, no marketing jargon).

DO NOT:

- Generate any analytics, tracking, or marketing patterns.
- Use color-only as the sole signal for any state.
- Place a label inside an input field (no placeholder-as-
  label).
- Skip heading levels (H1 → H3 without an H2).
- Use stock photography of people, headquarters, or product.

OUTPUT STYLE:

- Calm, editorial, paper-first.
- Generous whitespace. Single accent gold, single accent
  navy, three ink tones.
- Typography does the work; no decorative gradients, drop
  shadows, or icon zoo.

When finished, list every screen you built and every
component you created, with their Figma node IDs, so I can
review them in sequence.
```

---

## How to Use This Prompt

### Option A — Figma Make (Figma's native AI)
1. Open Figma, create a new file.
2. Open Figma Make from the right sidebar (currently in beta — may need to enable).
3. Upload `figma-spec.md` as context.
4. Paste the prompt above.
5. Let it scaffold tokens + components + Home screen.
6. **Stop there.** Manually build the other five screens yourself using the components it created. Don't let it auto-generate the remaining screens — class wants to see your work, and AI is far less reliable on multi-screen consistency.

### Option B — Builder.io Visual Copilot
1. Use the prompt above as the system context.
2. Generate each screen one at a time, attaching the spec each time.
3. Same advice: scaffold only, polish manually.

### Option C — No AI
Use the prompt as a self-checklist instead. Each section corresponds to a manual step in `figma-roadmap.md`.

---

## Red Flags to Watch For (when AI generates this)

| Symptom | Why it's a problem | What to do |
|---|---|---|
| Hex colors hardcoded instead of styles | Breaks token system | Replace w/ named styles |
| Generic Roboto / Inter everywhere | Doesn't match editorial voice | Apply Fraunces + Source Serif as specified |
| Sample text reads like marketing copy | Violates candor principle | Rewrite in partnership voice |
| Buttons with rounded radius 8+ | Too modern-fintech | Drop to radius/sm (2px) |
| Stock photo of "smiling business person" | Violates exclusion list | Delete it |
| Card grids with shadows / elevation | Violates frugality principle | Replace shadows w/ hairlines |
| Centered hero w/ "Get started" CTA | Marketing pattern, not editorial | Replace w/ chart-as-hero |

---

## After AI Scaffolds — Your Manual Polish Pass

The AI gets you to ~60% in 10 minutes. Manual work for the remaining 40%:

1. Re-check every contrast ratio with Stark
2. Verify tab order annotations match logical reading order
3. Replace any AI-generated placeholder prose with copy from the live mock
4. Add the SVG chart placeholder w/ the actual gridlines from spec section 5.1
5. Build the annotated letter screen (this needs hand-craft — AI will miss the two-column grid + inline marks)
6. Add the mobile variants (390px) for at least Home + Letter

That's the deliverable.
