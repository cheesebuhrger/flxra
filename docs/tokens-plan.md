# Tokens (roadmap step 4)

Fill `@flxra/tokens` with the portfolio's foundations: colour, spacing, radius, z-index and motion. Then make the portfolio consume them.

Drafted 2026-11-30. Reviewed by Fable the same day: sound, with changes, all applied (see the end).

**Revised 2026-11-30: evaluate before porting.** The portfolio's token system dates from its first version. Some of its patterns may be outdated or non-standard, for example text colours made with opacity. So the step now has two phases:
- **4a. Evaluate:** compare today's system with current practice and settle the decisions in "Phase 4a" below. The user decides each one.
- **4b. Implement:** build the tokens to match those decisions, then adopt them in the portfolio.

**Status (2026-11-30): 4a is done.** Its decisions are listed under "Decisions", and "Token design" has been rewritten to match them (it was a faithful port of today's system). The revised design goes to Fable before 4b starts.

The parity rule changes too. Anything that only renames or moves values must be pixel-identical. Anything a 4a decision changes on purpose (solid text colours, fluid spacing) is a **visible change**: it gets before/after screenshots and is approved in its own commit, as §5's grid work will be.

**Units:** every size is in **rem**, as Tailwind and the portfolio's config are today. The px values in this plan are only for reading; they assume the default 16px root size. px values would stop scaling for people who set a larger browser font size.

**Context:** Flxra is being built privately before it's published (see `setup-plan.md` → "Building before publishing"). This step cuts internal version `0.2.0` and doesn't publish. The portfolio installs a vendored tarball.

## Scope

**In:** colour (primitives, theme and background scopes), spacing (a static scale plus fluid page aliases), the column grid's tokens with `grid.css` and a `<Grid>` component, radius, z-index layers, and motion (CSS variables plus a JS export for GSAP).

**Out, with reasons:**
- **Type** (sizes, line heights, families) gets its own step.
  - The portfolio's sizes go through `fluid-tailwind`, which computes `clamp()` from literal rem values in the Tailwind config and can't read `var()`.
  - Surt and PP Editorial Old are commercial fonts and can't be shipped in a public package.
  - Both need decisions of their own.
- **Moving the portfolio's sections onto the grid** stays in step 5, with the G-key overlay.
- **Adopting tokens inside the basic UI components** (`Badge` radius, `Dialog`/`Tooltip` z-index) waits for step 6, as `modernize-plan.md` decided, so those components aren't restyled twice.
- **Docs pages for the tokens** are step 7.

## Phase 4a: evaluate and decide

Each topic below lists how today's system works, what current practice does, and a recommendation to start the discussion. None of it is decided yet. The output of 4a is a "Decisions" list added to this plan.

### 1. Token tiers and naming

**Today:**
- Two tiers: RGB-triplet primitives in `global.css` (`--black-100`, `--pink-05`) and semantic colours in the Tailwind config (`text-primary`, `surface-secondary`).
- Dark areas use a parallel set of tokens with a `-negative` suffix (`text-primary-negative`).
- Some names overlap: `surface-background` and `surface-primary` are both `white-95`.
- The primitive numbers aren't a scale: `black-100` means "full", but `pink-05` means "lightest".

**Current practice:**
- **Three tiers:**
  - **primitive/reference:** raw values, never used directly in components;
  - **semantic/system:** roles, such as "text on a surface";
  - **component:** for example `--flxra-button-bg-hover`, added only when a component needs it.
  - This is Material 3's ref/sys/comp model, and most mature systems use it.
- **A predictable name structure:** `--flxra-{category}-{role}-{variant}-{state}`, for example `--flxra-color-text-secondary` or `--flxra-color-surface-raised`. A category prefix (`color-`, `space-`, `radius-`) keeps related tokens together and lines up with the token types in the W3C Design Tokens (DTCG) format.
- **Primitive scales** use a consistent ramp, either 50–950 (Tailwind, Radix-style steps) or tone 0–100 (Material 3), where a higher number always means darker, or always means lighter.
- **Dark areas use scoped themes instead of parallel token sets.** A dark section re-declares the *same* semantic tokens. Everything inside it, for example `--flxra-color-text-primary`, automatically resolves to the light-on-dark value, so a component doesn't need to know what it sits on. Material 3 calls this "inverse surface".
- **The source format:** hand-written CSS is fine at this size. A DTCG JSON source compiled by Style Dictionary (to CSS, JS and Figma variables) is worth it if tokens should stay in sync with Figma variables.

**Recommendation:**
- three tiers, a `{category}-{role}-{variant}-{state}` naming scheme, and one consistent primitive ramp;
- replace `-negative` with an `inverse` theme scope (`[data-flxra-theme="inverse"]`);
- decide on the source format now: if the Figma file uses, or will use, variables, choose DTCG JSON plus Style Dictionary; if not, choose hand-written CSS. The choice changes how `@flxra/tokens` is built.

**For the user to decide:** the naming scheme, the primitive ramp, the inverse scope, and whether to sync with Figma.

### 2. Text colour: opacity or solid

**Today:** text is black or white with transparency (80 / 54 / 40%). That was an easy way to get the right tint on any background.

**What that gives today** (contrast computed against the surfaces actually used):

| Token | On white-95 | On pink-05 | On black-90 (`-negative`) |
|---|---|---|---|
| primary (80%) | 11.8:1 | 11.4:1 | 11.4:1 |
| secondary (54% / 60%) | **4.49:1** | **4.41:1** | 6.9:1 |
| tertiary (40%) | **2.82:1** | **2.81:1** | 3.83:1 |

WCAG AA needs 4.5:1 for body text and 3:1 for large text or UI. `secondary` misses 4.5 by a hair on light surfaces. `tertiary` misses even 3:1 there.

**Problems with opacity text:**
- **Contrast depends on whatever is behind the text**, so a token can't guarantee it. It only shows up surface by surface, as in the table above.
- **Overlapping content shows through:** text over an image or a gradient picks up its colours.
- **Design tools and code drift apart.** The colour in Figma is only correct on the background it was checked against.

**Current practice:**
- **Text and icons:** solid (opaque) colours, defined per surface theme. A scoped theme re-declares them, so the "right colour on any background" benefit stays, but it's now guaranteed and testable.
- **To keep today's look:** the solid colour can be computed from the primitives with the same mix, for example `color-mix(in srgb, var(--flxra-black-100) 54%, var(--flxra-white-95))`. On its own surface that renders the same pixels as today.
- **Where transparency is still standard:** scrims and overlays, hover and pressed "state layers" (Material 3's model), and often dividers and borders. These really do need to work over varied content.

**Recommendation:**
- solid text and icon colours per theme;
- transparency only for scrims, overlays, state layers and borders;
- raise `secondary` slightly to reach 4.5:1, and decide what `tertiary` is for (disabled or decorative text is exempt from WCAG; body text isn't).
- The contrast changes are visible and reviewed with screenshots. The switch to solid colours alone renders the same on the matching surface.

**For the user to decide:** solid or transparent for each role, and the new contrast targets.

### 3. Spacing and responsiveness

**The pain point:** responsiveness should come built in. Margins and padding should adapt on their own, without every component carrying `p-4 md:p-6 lg:p-8` chains. But how a page should respond is different from how a component should respond.

**Today:** stepped breakpoint chains repeated in each component (the gutter chain alone appears 37 times). The baseline plan below gives them names (stepped aliases), but they're still tied to the viewport.

**Current practice: two layers, each responding to something different.**

| Layer | What it controls | Responds to | Technique |
|---|---|---|---|
| **Page/layout** | page margins, gutters, space between sections, the grid | the **viewport** | **Fluid tokens:** `clamp(min, calc(… + …vw), max)`, which grow smoothly between a smallest and a largest screen, with no breakpoints. This is the Utopia method, also used for type. |
| **Component** | padding, gaps and spacing inside a card, a dialog or a button | the **component's own size** or its `size` prop | A fixed scale picked by a `size` variant (`sm`/`md`/`lg`), plus **container queries** (`@container`, `cqi` units) when a component should change with the space it's *placed in*. A card in a sidebar and the same card full-width are then each correct automatically. |

- **Why split them:** a viewport-based token is wrong inside a narrow column on a wide screen, and that's the classic problem with responsive padding at the component level. Container queries have worked in all browsers since 2023.
- **Fluid or stepped for the page layer:** fluid gives the "it just adapts" feel with no breakpoint jumps. It's a visible change, though, because values sit between today's steps at in-between widths. Stepped keeps today's look exactly.
- **This also covers type later:** the same fluid method (min/max sizes over a min/max viewport) can replace `fluid-tailwind` in the type step, so spacing and type follow one rule.

**Recommendation:**
- **Page layer:** fluid `clamp()` tokens (`--flxra-space-gutter`, `-stack`, `-section`, `-page-top`) between a minimum viewport (about 360px) and a maximum (the grid's 2400px cap, or lower).
- **Component layer:** the static numeric scale (`--flxra-space-1…48`), chosen by size variants, plus container queries where a component's layout really does change.
- **No component reads a viewport breakpoint** for its own padding.
- **Review:** the move to fluid is reviewed with screenshots at phone, tablet and desktop widths, plus two in-between widths.

**For the user to decide:** fluid or stepped for the page layer; the min and max viewport; whether the component layer uses container queries now or from step 6.

### 3b. Column grid (pulled forward from roadmap §5)

Gutters and margins are grid values, so the grid is decided together with spacing. Moving the portfolio's sections onto it (a visible change, reviewed section by section) stays in step 5.

- **Columns: 6 / 12 (decided 2026-11-30 on the comparison page).**
  - The user first chose 4/8/12, then questioned it because thirds don't divide 4 or 8.
  - 6 below `md` and 12 from `md` up gives halves and thirds at every size. Only quarters need a fallback, and quarter → half always gives a clean 2 × 2. 4/8/12 needs a thirds fallback, which leaves a lone item (2 + 1) or stacks.
  - 12 = 2 × 6, so subgridded nesting never lands between columns. Only one breakpoint changes the column count.
  - Today's tablet layouts use 2, 4 and 6 columns (Footer, the Hero's 6, the text blocks), which a 12-column tablet grid covers and an 8-column one doesn't.
  - The cost: 41px phone columns at 360px wide, against 70px with 4 columns.
  - **Precedents:** Material 3 uses 4/8/12; Carbon 4/8/16; Bootstrap 12 everywhere with responsive spans; GOV.UK fraction-named columns that stack on phones.
- **Fluid spacing, stepped columns:** gutters and margins are fluid tokens, but the number of columns switches at breakpoints. The grid becomes the one place where breakpoints remain.
- **Margin and gutter are separate tokens**, both fluid, so the outer margin can grow faster than the gutter on large screens.
- **Named lines** (`full`, `wide`, `content`) for full-bleed and breakout sections, without wrapper elements. The content area is capped at 2400px and centred (roadmap decision 3).
- **Nesting:**
  - Layout blocks use `grid-template-columns: subgrid`, so a nested block borrows the page's columns and gutters at every breakpoint, and named lines carry through.
  - **Spans are named fractions, not column counts:**

    With 6 / 12:

    | Span | 6 | 12 |
    |---|---|---|
    | `full` | 6 | 12 |
    | `two-thirds` | 4 | 8 |
    | `half` | 3 | 6 |
    | `third` | 2 | 4 |
    | `quarter` | 3 (falls back to half, giving 2 × 2) | 3 |
    | `sixth` | 1 | 2 |

    With 4 / 8 / 12, `third` and `two-thirds` only divide 12, so they need a fallback at 4 and 8 columns.
  - **Rule 1:** layout blocks (sections, case-study blocks, the hero) subgrid and use named spans.
  - **Rule 2:** self-contained components (cards, buttons, a dialog) don't subgrid. They fill their cell and adapt with container queries.
  - **Rule 3:** a nested split is allowed only if it divides its parent's span at every breakpoint.
- **Delivered as:** grid variables in `@flxra/tokens`, a plain `grid.css`, and a `<Grid>` component in `@flxra/ui` that renders its classes (decided 2026-11-30).
- **A G-key overlay** for development, to show the columns over the page.

### 4. Typography

This stays a later step, as decided. Topic 3 should still be settled with type in mind, because the fluid method and the min/max viewport will be shared.

### Decisions (2026-11-30)

1. **Source format: DTCG JSON + Style Dictionary** (decided 2026-11-30). The user is building an iOS app, learning Swift first, and it will use Flxra. Style Dictionary is a multi-platform token compiler (web, iOS, Android) and isn't tied to Figma. DTCG is a vendor-neutral W3C community format. The JSON holds *intent* (for example `gutter: {min, max}`): web transforms turn it into `clamp()` and theme scopes, and the Swift output gets fixed or size-class values. Generating JSON *from* CSS was rejected: CSS has no type information, and its web-only parts don't translate. `@flxra/tokens` gains a build step; the shipped `tokens.css` is still a readable, committed file, so web users see no difference. Figma sync is possible later but isn't the reason.
2. **Tiers and naming:** accepted, meaning three tiers, `{category}-{role}-{variant}-{state}` names, one primitive ramp, and an `inverse` theme scope instead of `-negative`.
3. **Text colour** (decided 2026-11-30, on the comparison page):
   - Theme scopes with solid text colours. Transparency only for scrims, overlays, state layers and borders. Live `mix-blend-mode` only on purpose, for example text over imagery.
   - **One ink per theme, multiplied into each surface** (screened on dark), computed at build time into a solid value per surface scope. For a neutral ink this equals today's opacity maths exactly: black at *a*% over a surface is the same as multiplying a neutral grey into it. So today's look is kept, and coloured inks also work.
   - **Secondary text is raised to 4.5:1** (WCAG AA) on every surface in its theme, using one ink that passes on the darkest surface.
   - **Tertiary text becomes disabled text,** which WCAG exempts from contrast minimums.
   - **Role names: `fg` and `bg`** (decided 2026-11-30). Names say what a token is for, not how it's built; `fg` also matches SwiftUI's `.foregroundStyle`. Foreground covers text and icons: `fg-default` (was primary), `fg-muted` (was secondary, 4.5:1), `fg-disabled` (was tertiary), `fg-accent` (red links and actions), `fg-on-accent` (text on a red fill). Backgrounds replace "surface": `bg-default` (white-95), `bg-subtle` (pink-05), `bg-muted` (pink-10). The `inverse` scope swaps them all. The ink × surface maths is how the `fg` values are computed, documented, not named.
4. **Spacing** (decided 2026-11-30):
   - **Fluid within each column regime:** the gutter grows 16 → 24px from 360 to 767px (6 columns), then 24 → 32px from 768px to 1440px, where it stops growing (decided 2026-11-30). Both ranges meet at 24px, so only the column count changes at 768px. Stack spacing follows the same pattern: 32 → 48 → 64px.
   - **The outer margin** has the same values as the gutter but its own alias (`--flxra-space-margin`), so a developer can change one without the other.
   - The component layer uses the static scale, with size variants and container queries.
5. **Grid** (decided 2026-11-30): **6 / 12 columns.** Six below 768px, twelve from 768px up; quarters fall back to halves on phones.
   - **Padded subgrid cards** keep page alignment. Padding on a subgrid container insets only the content of its edge tracks; its inner column lines stay the page's lines. Verified in Chrome: a full-width card with padding has its right half starting exactly on page column 7 at 800, 1280 and 1920px.
   - **Both `grid.css` and `<Grid>`** (decided 2026-11-30): `grid.css` holds the rules and works without React; `<Grid>` is a typed React layer that renders the same classes.

### How 4a is run

- **A working session:** this plan, plus a comparison page:
  - on each surface: opacity (today), solid, pre-computed multiply, and live `mix-blend-mode`, each with its contrast ratio;
  - a grid and spacing preview: the real column grid over the home intro and a case-study section at phone, tablet and desktop widths, plus in-between widths, stepped vs fluid.

  This way the choices can be *seen*, not just read about.
- **Recording:** the decisions go into this plan, and "Token design" is rewritten to match.
- **Review:** the revised plan goes to Fable before 4b.

## Token design (revised after 4a, 2026-11-30)

Every CSS name is prefixed `--flxra-`. Sizes are in rem. Custom properties live outside any `@layer`, so layer order doesn't affect them.

### Source and build

- **Source:** DTCG JSON in `packages/tokens/src/` (`$value`, `$type`, `$description`), one file per category: `color.primitive`, `color.theme`, `space`, `grid`, `radius`, `z`, `motion`. The JSON stores intent, never web syntax: an ink alpha, not a hex; `{ "min": 16, "md": 24, "max": 32 }`, not `clamp()`.
- **Compiler:** Style Dictionary v4 (a devDependency, ESM config at `packages/tokens/sd.config.js`), run by the package's `build` script and by Turborepo.
- **Outputs:**
  - `tokens.css`: primitives, theme and background scopes, fluid spacing, grid variables, radius, z-index and motion.
  - `index.js` and `index.d.ts`: `motion`, `breakpoints` and `grid` for JS (GSAP, tests), with literal types in the `.d.ts`.
  - `ios/FlxraTokens.swift`: generated to prove the JSON is platform-neutral, but **not shipped** in the npm package. It becomes a Swift package when the iOS app needs it.
- **Style Dictionary extensions** (a value transform maps one token to one value, so it can't create tokens or write a `@media` block; this split was prototyped with SD 4.4.0):
  - **preprocessor `flxra/fg-on-bg`:** expands each ink × background × theme into a real token whose `$value` references the background and whose `$extensions.flxra` holds `{ ink, blend }`. These tokens also flow to JS, Swift and the contrast test.
  - **transitive transform `flxra/blend`:** computes the multiply (or screen on dark) into one solid `rgb()`.
  - **format `flxra/css`:** writes `:root`, the theme selectors, then the background selectors (in that order, see "How the scopes work"), and the fluid tokens as two `clamp()` values with the `@media (min-width: 48rem)` block. Fluid tokens pass through as an object `$value`.
  - **formats `flxra/js` and `flxra/dts`:** a plain `index.js` (`as const` is a syntax error in a `.js` file) and an `index.d.ts` with literal types, e.g. `export declare const motion: { readonly ease: { readonly out: "power2.out"; … } }`.
  - **format `flxra/swift`:** SwiftUI. The built-in `ios-swift/any.swift` emits UIKit, the invalid literal `250ms` and `[object Object]` for fluid tokens (verified).
  - SD's file header has no timestamp, so the generated files are stable for the diff check below.
- **Generated files are committed**, so `tokens.css` stays readable on GitHub and in the package. CI rebuilds and fails on `git diff --exit-code`, so the committed files can't drift from the JSON.
- **`grid.css` is hand-written**, because it's layout rules, not values. It only reads tokens.

### Colour

**Primitives** keep today's names and values, now as full colours. The rule for the numbers is the same for every hue: **the number is the strength of the hue, and 100 is pure**. `black-100` is pure black; `pink-05` is a faint pink.

```css
--flxra-color-black-100: rgb(0 0 0);
--flxra-color-black-90:  rgb(26 26 26);
--flxra-color-black-80:  rgb(51 51 51);
--flxra-color-white-100: rgb(255 255 255);
--flxra-color-white-95:  rgb(242 242 242);
--flxra-color-red-100:   rgb(199 16 16);
--flxra-color-pink-05:   rgb(252 234 227);
--flxra-color-pink-10:   rgb(250 220 209);
--flxra-color-pink-20:   rgb(245 186 163);
```

**Backgrounds (`bg`)**

| Token | Light (`:root`) | Inverse | Today |
|---|---|---|---|
| `bg-default` | white-95 | black-90 | `surface-background`, `surface-primary` (merged) / `-negative` |
| `bg-subtle` | pink-05 | black-80 | `surface-secondary` / `surface-secondary-negative` |
| `bg-muted` | pink-10 | black-80 | `surface-action-alt` (0 uses) |
| `bg-accent` | red-100 | red-100 | `surface-action` (0 uses) |
| `bg-scrim` | black-100 at 90% | same | `surface-scrim` |
| `bg-overlay` | black-100 at 75% | same | `surface-overlay` |

**Foregrounds (`fg`, text and icons): one ink per role, made solid for each background at build time.**

| Token | Ink | On default | On subtle | On muted | Inverse on default | Inverse on subtle and muted (both black-80) |
|---|---|---|---|---|---|---|
| `fg-default` | 80% | rgb(48 48 48), 11.8:1 | rgb(50 47 45), 11.4:1 | rgb(50 44 42), 10.6:1 | rgb(209 209 209), 11.4:1 | rgb(214 214 214), 8.7:1 |
| `fg-muted` | 56% light / 60% inverse | rgb(106 106 106), 4.83:1 | rgb(111 103 100), 4.74:1 | rgb(110 97 92), **4.60:1** | rgb(163 163 163), 6.9:1 | rgb(173 173 173), 5.6:1 |
| `fg-disabled` | 40% | rgb(145 145 145), 2.8:1 | rgb(151 140 136), 2.8:1 | rgb(150 132 125), 2.8:1 | rgb(118 118 118), 3.8:1 | rgb(133 133 133), 3.4:1 |
| `fg-accent` | red-100 | 5.3:1 | 5.1:1 | 4.6:1 | **2.9:1 (fails)** | **2.1:1 (fails)** |
| `fg-on-accent` | pink-05 | on `bg-accent`: 5.1:1 | | | | |

- **`fg-muted`'s ink is the lowest that reaches 4.5:1 on every light background.** `bg-muted` (pink-10) is the hardest, so it sets the ink at 56% (today 54%). On white-95 the colour moves from about rgb(111) today to rgb(106): slightly darker, a visible change.
- **The dark inks are screened** (the light-on-dark version of multiply). Inverse `fg-muted` keeps today's 60%, which already passes.
- **`fg-disabled`** is exempt from contrast minimums (WCAG 1.4.3 excludes inactive components). It keeps today's 40%.
- **`fg-overlay`** (white-100 at 80%, transparent on purpose) is for blend and overlay text that sits on no fixed background: Nav's `mix-blend-difference` text and the Cursor label. It's the one transparent `fg` token, allowed by decision 3.
- **`fg-accent` on inverse fails.** The portfolio already uses red-100 on black-90 for hover states (Footer links on case-study pages, End's related titles), at 2.91:1. It's kept for parity and listed as a known exception in the contrast test. A lighter inverse red is a later decision.
- **Where the formulas come from:** for a neutral ink, `multiply(grey, bg)` is exactly what black at that opacity over that background gives, so on its own background each value matches today's opacity text (within 1/255 for rounding).

**Borders (transparent on purpose, so they work over any background)**

| Token | Light | Inverse | Today |
|---|---|---|---|
| `border-subtle` | black-100 at 10% | white-100 at 10% | `border-secondary` |
| `border-default` | black-100 at 30% | white-100 at 30% | `border-primary` |
| `border-strong` | black-100 at 60% | white-100 at 60% | `border-tertiary` |
| `border-accent` | red-100 | red-100 | `border-action` (0 uses) |

Transparent tokens are written `color-mix(in srgb, var(--flxra-color-black-100) 30%, transparent)`. Opaque tokens are plain `var()` or `rgb()`, never `color-mix`, because `color-mix` computes to `color(srgb …)` and GSAP can't parse that (the Cursor tweens a background colour). Fable verified earlier that `color-mix` with `transparent` renders byte-identically to `rgba()`, except gradients (1/255).

**Component tokens** (added because the portfolio uses them now): `--flxra-button-bg` (transparent), `--flxra-button-bg-hover` (pink-10) and `--flxra-button-bg-active` (pink-20), from today's `surface-button*`.

**How the scopes work in CSS**

The solid `fg` value depends on the background *and* the theme. Each theme declares every combination, and a background scope picks from whichever theme is nearest:

```css
:root, [data-flxra-theme="light"] {
  --flxra-color-bg-default: var(--flxra-color-white-95);
  /* …the other bg tokens… */
  --flxra-color-fg-default-on-default: rgb(48 48 48);
  --flxra-color-fg-default-on-subtle:  rgb(50 47 45);
  /* …every fg × bg combination… */
  --flxra-color-fg-default: var(--flxra-color-fg-default-on-default);
  --flxra-color-fg-muted:   var(--flxra-color-fg-muted-on-default);
  /* … */
}
[data-flxra-theme="inverse"] {
  --flxra-color-bg-default: var(--flxra-color-black-90);
  --flxra-color-fg-default-on-default: rgb(209 209 209);
  /* …every combination, re-declared… */
  --flxra-color-fg-default: var(--flxra-color-fg-default-on-default);
  /* … */
}
/* background scopes come after the theme scopes, so an element with both attributes works */
[data-flxra-bg="subtle"] {
  --flxra-color-fg-default: var(--flxra-color-fg-default-on-subtle);
  --flxra-color-fg-muted:   var(--flxra-color-fg-muted-on-subtle);
  --flxra-color-fg-disabled: var(--flxra-color-fg-disabled-on-subtle);
}
/* the same for "default" (to reset inside a subtle area) and "muted" */

/* painting has zero specificity, so any utility wins whatever the CSS order */
:where([data-flxra-theme], [data-flxra-bg]) {
  background-color: var(--flxra-color-bg-default);
  color: var(--flxra-color-fg-default);
}
:where([data-flxra-bg="subtle"]) { background-color: var(--flxra-color-bg-subtle); }
```

- **Why the `-on-*` indirection:** a custom property inherits its *computed* value, so `var()` is resolved on the element that declares it. A theme scope must therefore re-declare `fg-default` itself, not just the `-on-*` values. A background scope then reads the `-on-*` values inherited from the *nearest* theme, so a pink card inside a dark section gets the dark values. Selectors like `[data-flxra-theme="inverse"] [data-flxra-bg="subtle"]` were rejected: they match by ancestry, not nearness, and break when themes nest.
- **Scopes paint themselves** (background and text colour), so adding the attribute is all a consumer has to do. The painting rules use `:where()`, which has zero specificity, so any utility class overrides them regardless of CSS order (Next.js doesn't guarantee order across chunks). The custom-property declarations keep normal selectors.
- **Rule order matters:** the format emits background scopes after theme scopes. That's what makes `data-flxra-theme="inverse" data-flxra-bg="subtle"` on one element resolve to the inverse subtle values (verified).
- **Verified by Fable in Chrome:** light > inverse > subtle > light > subtle > default resolves to the nearest theme at every level.
- **The `-on-*` tokens are public** but documented as advanced: they're for the rare case where text sits on a background without a scope.
- **Swift:** the same JSON becomes one colour per foreground × background × theme, e.g. `Flxra.Color.fgMuted(on: .subtle)`.

### Spacing

**Static scale** (unchanged from the baseline): `--flxra-space-{1,2,3,4,5,6,8,10,12,16,20,24,32,40,48}` = 0.25rem × n. `--flxra-space-1` changes from `4px` to `0.25rem` (mention it in the changeset; `Disclosure` uses it). Components use this scale, chosen by size variants and container queries; no component reads a viewport breakpoint for its own padding.

**Fluid page aliases.** One rule for all of them: each has three values, reached at **360px**, **768px** and **1440px** wide. It grows linearly between them and stops at 1440. The column count changes at 768, where the two ranges meet, so nothing jumps.

| Alias | 360 | 768 | 1440+ | Replaces in the portfolio |
|---|---|---|---|---|
| `--flxra-space-gutter` | 16 | 24 | 32 | `gap-`/`p-`/`px-`/`pr-`/`pl-4 md:…-6 lg:…-8` (×37) |
| `--flxra-space-margin` | 16 | 24 | 32 | page margins (same values, its own alias) |
| `--flxra-space-gutter-sm` | 8 | 16 | 24 | `px-2 md:px-4 lg:px-6` (×1) |
| `--flxra-space-stack` | 32 | 48 | 64 | `gap-y-8 md:gap-y-12 lg:gap-y-16` and `gap-8 md:gap-12 lg:gap-16` (×3) |
| `--flxra-space-section` | 128 | 160 | 192 | `pb-32 md:pb-40 lg:pb-48` (×1) |
| `--flxra-space-page-top` | 64 | 80 | 96 | `pt-16 md:pt-20 lg:pt-24` (×1) |

The user decided gutter, margin and stack; `gutter-sm`, `section` and `page-top` follow the same rule. Generated CSS, for example:

```css
:root {
  --flxra-space-gutter: clamp(1rem, 0.5588rem + 1.9608vw, 1.5rem);   /* 16 → 24px, 360 → 768 */
}
@media (min-width: 48rem) {
  :root {
    --flxra-space-gutter: clamp(1.5rem, 0.9286rem + 1.1905vw, 2rem); /* 24 → 32px, 768 → 1440 */
  }
}
```

- **A visible change, as decided:** today the `lg` value starts at 960px. Fluid values reach it at 1440, so between 768 and 1440 the spacing sits between today's steps. Reviewed with screenshots.
- **Aliases are resolved at `:root`.** Overriding `--flxra-space-4` on one section won't change `--flxra-space-gutter` there. The docs say so.
- **Swift** gets the three values as constants. The app picks by size class (compact gets `min`, regular gets `md`), since iOS has no `vw`.

### Grid

**Tokens:**
- `--flxra-grid-columns`: `6`, then `12` from `48rem`;
- `--flxra-grid-max`: `150rem` (2400px), the content cap from roadmap decision 3;
- the JS `grid` export: `{ columns: { base: 6, md: 12 }, max: "150rem" }`.

**`grid.css`** (in `@flxra/tokens`, exported as `@flxra/tokens/grid.css`, plain CSS, so it works without React):

```css
.flxra-grid {
  display: grid;
  column-gap: var(--flxra-space-gutter);
  grid-template-columns:
    [full-start] minmax(max(0px, var(--flxra-space-margin) - var(--flxra-space-gutter)), 1fr)
    [content-start] repeat(var(--flxra-grid-columns),
      minmax(0, calc((var(--flxra-grid-max) - (var(--flxra-grid-columns) - 1) * var(--flxra-space-gutter)) / var(--flxra-grid-columns))))
    [content-end] minmax(max(0px, var(--flxra-space-margin) - var(--flxra-space-gutter)), 1fr) [full-end];
}
:where(.flxra-grid, .flxra-bleed) > * { grid-column: content; }
:where(.flxra-grid) > .flxra-bleed { grid-column: full; display: grid; grid-template-columns: subgrid; }
.flxra-row { display: grid; grid-template-columns: subgrid; }
.flxra-span-half { grid-column: span 3; }
@media (min-width: 48rem) { .flxra-span-half { grid-column: span 6; } }
/* …each named span, plus .flxra-md-span-* that only applies from 48rem… */
```

- **The page frame and rows are separate.** `.flxra-grid` is the frame: margins plus the columns. Its children are rows that sit on `content`. A `.flxra-row` subgrids the columns, so its items auto-place inside the content columns and never land in a margin track.
- **A bleed is a frame, not a row.** `.flxra-bleed` spans `full` and subgrids all the tracks, including the margins, so its background reaches the edges. Its own children go back on `content`. (A bleed that was also a row put its first item in the margin track; verified, so it's split.)
- **Zero-specificity defaults:** `:where()` means a user's class beats the default placement even if it loads before `grid.css`, and the span classes still beat it too (verified).
- **Documented gotchas:**
  - numeric lines on direct children of `.flxra-grid` count the margin track, so Tailwind's `col-start-1` lands in the margin;
  - `md-start-*` is for row children only;
  - a nested `.flxra-row` needs a span, or it auto-places into one column.
- **Why the margin track is `margin − gutter`:** `column-gap` also applies between the margin tracks and the first column. Subtracting one gutter makes the visible margin exactly `--flxra-space-margin`. If the margin is set smaller than the gutter, it falls back to one gutter (the `max(0px, …)`).
- **The cap:** each column has a maximum size worked out from `--flxra-grid-max`. On wide screens the columns stop growing and the `1fr` margin tracks take the extra space, which centres the content.
- **Named spans**, per the 4a table: `full`, `two-thirds`, `half`, `third`, `quarter` (half on 6 columns) and `sixth`. A span written without a breakpoint uses the fraction of whatever column count applies. `md-` variants switch only from 48rem (for example full on phones, half from tablet up).
- **Start positions** from 48rem up: `.flxra-md-start-{1…12}`. There are no start classes below 48rem, where auto-placement is enough.
- **Padded rows:** padding on a `.flxra-row` insets only its edge tracks, so its inner lines stay on the page's columns (verified on the comparison page).
- **Named lines:** `full` and `content`. The `wide` line from 4a is dropped until a layout needs it.

**`<Grid>`** (in `@flxra/ui`, the user's decision): a thin React layer that renders `grid.css`'s classes. It has no CSS of its own, so there's one set of rules and nothing to drift.

```tsx
<Grid as="main">
  <Grid.Row as="section" className="card">
    <Grid.Item span={{ base: "full", md: "half" }}>…</Grid.Item>
    <Grid.Item span={{ base: "full", md: "half" }}>…</Grid.Item>
  </Grid.Row>
  <Grid.Row bleed>…</Grid.Row>
</Grid>
```

`<Grid.Row bleed>` renders a `.flxra-bleed` with a `.flxra-row` inside it.

- **Props:**
  - `Grid` and `Grid.Row` take `as` (a short list of layout elements) and `className`; `Grid.Row` also takes `bleed`;
  - `Grid.Item` takes `span` (a name, or `{ base, md }`) and `start` (`{ md: 1…12 }`).
- **Types:** `Span` is a union of the six names, so a wrong name is a type error, and autocomplete lists them.
- **It needs `@flxra/tokens/grid.css` imported,** like `tokens.css` already is. The README says so.
- **The G-key overlay** (`Grid.Overlay`) comes in step 5, with the portfolio's adoption of the grid.

### Radius

| Token | Value | Today |
|---|---|---|
| `--flxra-radius-xs` | 0.25rem (4px) | `rounded-[4px]` (Badge, adopted in step 6) |
| `--flxra-radius-sm` | 0.75rem (12px) | `rounded-sm` |
| `--flxra-radius-md` | 1rem (16px) | `rounded-md` |
| `--flxra-radius-lg` | 1.25rem (20px) | `rounded-lg`, `rounded-t-lg` |
| `--flxra-radius-full` | 9999px | `rounded-[1000px]` (the 112px cursor circle, which looks the same) |

### Z-index

**Global layers only.** Stacking inside a component stays as local small integers, and the docs will state that rule:
- End's panels use `z-[3]`, `z-[2]` and `z-[1]`.
- FeaturedProjects uses `z-[5]`, `z-[10]` and an inline `zIndex`.
- The view-transition `10000`/`1` values in `global.css` stay too.

| Token | Value | Used by |
|---|---|---|
| `--flxra-z-overlay` | 50 | Nav, the Cursor |

- **One token for now.** Tooltip's `z-10` and the Dialog header's `z-10` are local stacking, so they stay as plain integers under the rule above.
- **Dialog needs no token.** It opens with `showModal()`, which puts it in the browser's top layer above everything, so its `z-50` has no effect. Step 6 can remove it.
- **Nav and the cursor both stay at 50**, so their stacking doesn't change.
- **The cursor dot** uses `z-[calc(var(--flxra-z-overlay)-1)]`. This compiles to `calc(… - 1)` (verified). Keeping `z-[49]` would also work.
- **More layers** (a raised layer, a toast layer) get added when a component needs them, not ahead of time.

### Motion

**CSS variables:**

| Token | Value | Notes |
|---|---|---|
| `--flxra-duration-fast` | 250ms | Roadmap decision 2 (the Button) |
| `--flxra-duration-base` | 300ms | `duration-300` (×4) |
| `--flxra-duration-slow` | 500ms | `duration-500` |
| `--flxra-duration-slower` | 700ms | `duration-700` (Dialog, mirrored by its `CLOSE_DURATION_MS`) |
| `--flxra-ease-out` | `cubic-bezier(0.33, 1, 0.68, 1)` | ≈ GSAP `power2.out` |
| `--flxra-ease-in-out` | `cubic-bezier(0.65, 0, 0.35, 1)` | ≈ GSAP `power2.inOut` |
| `--flxra-ease-in-out-soft` | `cubic-bezier(0.45, 0, 0.55, 1)` | ≈ GSAP `power1.inOut` |
| `--flxra-ease-out-emphasis` | `cubic-bezier(0.25, 1, 0.5, 1)` | ≈ GSAP `power3.out` (SplitReveal; the Cursor's `"power3"`) |
| `--flxra-ease-out-strong` | `cubic-bezier(0.22, 1, 0.36, 1)` | ≈ GSAP `power4.out` |

**The JS export** is a new `"."` entry, `index.js` (ESM) plus `index.d.ts`, generated by Style Dictionary with literal types:

```ts
export const motion = {
  duration: { fast: 0.25, base: 0.3, slow: 0.5, slower: 0.7 }, // seconds, for GSAP
  ease: { out: "power2.out", inOut: "power2.inOut", inOutSoft: "power1.inOut", outEmphasis: "power3.out", outStrong: "power4.out" },
} as const;
export const breakpoints = { sm: "30rem", md: "48rem", lg: "60rem", xl: "80rem", xxl: "100rem" } as const;
export const grid = { columns: { base: 6, md: 12 }, max: "150rem" } as const;
```

- **GSAP keeps exact named eases.** CSS gets the closest cubic-bezier, which is an approximation. The docs will say so.
- **Choreography durations stay local in the portfolio.** These are GSAP's `1`, `2`, `0.35`, `1.25` and so on. Only the eases are swapped for `motion.ease.*`, which are the same strings, so nothing changes visually.
- **Reduced motion** is the consumer's job for GSAP, as the End work already does. CSS components handle it in step 6.


## Package changes

**`packages/tokens`:**
- **New:**
  - `src/*.tokens.json`;
  - `sd.config.js` with the preprocessor, the transform and the four formats;
  - `grid.css`;
  - generated `tokens.css`, `index.js`, `index.d.ts` and `ios/FlxraTokens.swift`;
  - a package `turbo.json` declaring those as the build's outputs (the root config only lists `dist/**`).
- **`package.json`:**
  - `"type": "module"`;
  - a `build` script, run by Turborepo before `@flxra/ui` builds;
  - `style-dictionary` as a devDependency;
  - `exports`: `"."` (`types` before `default`), `./tokens.css` and `./grid.css`;
  - `files`: `tokens.css`, `grid.css`, `index.js` and `index.d.ts` (not `src` or `ios`);
  - keep `sideEffects: ["*.css"]`.

**`packages/ui`:**
- **`Grid`**, `Grid.Row` and `Grid.Item`, exported from `index.ts`.
- **No new CSS.** The peer range moves to `@flxra/tokens: ^0.2.0`.
- **`"@flxra/tokens": "*"` in devDependencies.** A peer dependency doesn't create a Turborepo graph edge, so without it `@flxra/ui#build` doesn't wait for the tokens build (verified with `turbo run build --dry=json`).

**Changeset:** `minor`, so `0.1.0 → 0.2.0` for both packages (`fixed`). It mentions the `--flxra-space-1` unit change.

**READMEs:** the token categories, the theme and background attributes, the grid classes, `<Grid>`, and the JS import.

## Tests

- **Contrast test (new, runs in the tokens build):**
  - reads the generated, rounded values (not the raw JSON maths) and fails if `fg-default` or `fg-muted` is under 4.5:1 on any background in any theme;
  - also gates `fg-accent` on the light backgrounds and `fg-on-accent` on `bg-accent` at 4.5:1;
  - `fg-disabled` is exempt;
  - `fg-accent` on inverse is a listed exception, so a new failure can't hide among old ones.
- **Generated files are current:** CI runs the build, then `git diff --exit-code`.
- **Consumer tests** (`scripts/test-consumer.mjs`) assert:
  - `--flxra-color-fg-muted`, `--flxra-space-gutter` (with `clamp(`), `--flxra-grid-columns` and `--flxra-z-overlay` in the shipped CSS;
  - `.flxra-grid` in `grid.css`.
- **Both examples:**
  - `import { motion } from "@flxra/tokens"`;
  - render a `<Grid>` with two halves;
  - one asserts a literal type: `const e: "power2.out" = motion.ease.out`.
- **Span drift test:** every name in the `Span` type has a class in `grid.css`, and the reverse.
- **Alignment test** in headless Chrome, on the docs app's grid page: a padded full-width row's right half starts on page column 7 at 800, 1280 and 1920px (as measured on the comparison page).
- **Theme nesting test:**
  - `data-flxra-bg="subtle"` inside `data-flxra-theme="inverse"` computes the inverse values;
  - a light theme nested inside that computes the light values;
  - both attributes on one element compute the inverse subtle values.
- **attw** with `--profile esm-only --exclude-entrypoints tokens.css grid.css`, and publint `--strict`.
- **`ssr-check.mjs`** imports `@flxra/tokens` in plain Node.

## Portfolio adoption (separate PR, in the portfolio repo)

1. **Cut and vendor `0.2.0`:**
   - run `npx changeset version`, then `npm pack`;
   - copy the tarball to `vendor/flxra/` and install it with `npm install ./vendor/flxra/flxra-tokens-0.2.0.tgz`;
   - never re-pack the same version; check with `npm ci --cache "$(mktemp -d)"`.
2. **CSS:** import `@flxra/tokens/tokens.css` in `app/layout.tsx` before `./global.css`. The old `:root` triplets in `global.css` stay until commit (b), because Tailwind's `rgba(var(--black-100), .8)` still reads them. `grid.css` waits for step 5.
3. **Tailwind config:** `colors` point at the new variables under the new names (`text-fg-muted`, `bg-bg-subtle`, `border-line-default`). To avoid doubled names, Tailwind's `colors` become three groups:
   - `fg` (used with `text-`, giving `text-fg-muted`);
   - `bg` (used with `bg-`, giving `bg-bg-subtle`);
   - `line` (used with `border-`, giving `border-line-default`);
   - `button` (giving `bg-button-hover`, `bg-button-active`).

   If `bg-bg-…` reads badly, the alternative is `backgroundColor`/`textColor`/`borderColor` keys, which give `bg-subtle`, `text-muted` and `border-default`. Then QuoteBlock's `border-fg-muted` (below) needs a `borderColor` entry. **This is decided at adoption, with the user.**

   The radius, spacing-alias and `zIndex` mappings are as before.
4. **Rename usages.**
   - Old → new map (Tailwind group names, per step 3):
     - `text-primary` → `fg-default`, `text-secondary` → `fg-muted`, `text-action` → `fg-accent`, `text-on-action` → `fg-on-accent`;
     - `surface-background`/`surface-primary` → `bg-default`, `surface-secondary` → `bg-subtle`, `surface-scrim` → `bg-scrim`, `surface-overlay` → `bg-overlay`;
     - `surface-button` / `-hover` / `-active` → `button` / `button-hover` / `button-active`;
     - `border-primary` / `-secondary` / `-tertiary` → `line-default` / `line-subtle` / `line-strong`;
     - `border-text-secondary` (QuoteBlock:66) → `border-fg-muted`;
     - `global.css`'s `@layer base` `@apply text-text-primary … bg-surface-background` → the new names.
   - The `-negative` tokens are removed (they become scopes, step 5).
   - **Unused, so dropped:** `text-tertiary`, `surface-action`, `surface-action-alt`, `surface-secondary-negative`, `border-action`. (`fg-disabled`, `bg-accent`, `bg-muted` and `border-accent` exist in Flxra but aren't mapped until used.)
5. **Theme and background scopes.**
   - **Dark containers** get `data-flxra-theme="inverse"`, and their children use the plain names. The `-negative` tokens are used only in Nav, Cursor, Footer, End and Tooltip (Badge's `negative` prop is unrelated):
     - **Footer's** dark style is conditional, so the attribute is too: `data-flxra-theme={!homeStyle ? "inverse" : undefined}`;
     - **End:** the dark wrapper is inverse, and its light "Let's Connect" card (End.tsx:178) gets `data-flxra-theme="light"`, or its text resolves to rgb(209) on white;
     - **Tooltip:** its dark bubble is inverse.
   - **Nav and the Cursor label are blend or overlay text, not dark containers.** A scope would paint a background behind them. Nav is `mix-blend-difference`, and solid text changes the blend (rgb(59) → rgb(33) over white-95). The Cursor label sits over the red dot; its `bg-black` class doesn't exist today, so it's transparent, and a scope would hide the dot. They get no scope, and use a transparent token, `--flxra-color-fg-overlay` = white-100 at 80% (`color-mix`; decision 3 allows blending on purpose). The Cursor dot can take the inverse scope or a `bg` utility.
   - **Pink:** all 14 `bg-surface-secondary` uses are media placeholders with no text at rest, so they keep the `bg` utility and get no scope. `data-flxra-bg="subtle"` goes only where `fg` text sits on pink.
   - Each component is checked by hand, because the old names said *what* colour, and the new ones only work if the scope is on the right element.
6. **Spacing aliases, z-index, radius and GSAP eases:** as in the baseline (exact chains only; `motion.ease.*`; the Cursor's hex noted).
7. **Commits, each with before/after screenshots where it changes pixels:**
   - (a) the dependency and the `tokens.css` import only (zero diff);
   - (b) the Tailwind config, the renames, the scopes, and deleting the old triplets (fills within 1/255; text differs only at anti-aliased glyph edges, see Verification);
   - (c) `fg-muted` at 4.5:1 (visible: muted text slightly darker);
   - (d) fluid spacing (visible between 360–768 and 768–1440);
   - (e) z-index, radius and eases (zero diff);
   - then any one-off snaps the user approves.

## Verification

- **Flxra:**
  - `npm ci`, then `turbo run build typecheck test:consumer`, all passing;
  - the contrast test and the generated-files check are clean;
  - `npm pack --dry-run` lists only the intended files (no `src/`, no `ios/`).
- **Portfolio:**
  - `lint`, `typecheck` and `build` pass, and `npm ci` works from a clean cache;
  - **the pixel diff against production** (home, a case study, a frame page and the dialog, at phone, tablet and desktop widths) is zero for commits (a) and (e);
  - **commit (b):** fills are within 1/255. Switching text from transparent to solid changes Chrome's anti-aliasing at glyph edges (measured up to 23/255, e.g. white 60% vs rgb(163) on black-90), so the diff uses pixelmatch with anti-aliasing detection on, and each `fg` value is also checked with `getComputedStyle`;
  - **interactive states** are screenshotted too: Nav over a light and a dark section, the Cursor over a project, an open Tooltip, a Footer link hover on a case study, and the Frames overlay hover. GSAP is paused or allowed to settle first;
  - commits (c) and (d) get screenshots at 360, 600, 768, 1024, 1440 and 1920px for the user's approval;
  - one diff with the browser's default font size at 20px confirms everything scales;
  - a Vercel preview build succeeds.
- **Grep checks** (in `.tsx`, `.ts` and `.css` files): none of the old names, and none of the replaced chains, remain.

## Risks

- **Rounding and anti-aliasing:** build-time multiply rounds to whole channels (flat fills measured identical). Glyph edges anti-alias differently for solid and transparent text (up to about 25/255); handled in Verification.
- **Hover backgrounds don't re-point `fg`:** a hover that changes the background (e.g. Button's pink-10) keeps the parent's `fg` values, off by at most 6/255. Acceptable; a component can add a scope if it matters.
- **Scopes on the wrong element:** text inside a pink or dark area without the attribute gets the white-95 values. It's usually close but not right. Step 4 of adoption checks each component; the docs will show the rule.
- **Style Dictionary is a new build dependency.** Its version is pinned, and the generated output is committed, so a broken upgrade shows up as a diff, not as a silent change.
- **`rem` breakpoints with fluid anchors:** when the root font size scales, the clamps and the 48rem query scale together, so the two ranges still meet exactly at the breakpoint (at a 20px root, both give 30px at 960px). Documented, not a problem.
- **Tailwind 3 with `var()` colours:** fine without opacity modifiers, as before.
- **Breakpoints in several places** (the CSS literals, the JS export and the Tailwind `screens`): all come from the JSON except Tailwind's, which a later step can generate from the JS export.

## Review 1: the baseline (Fable, 2026-11-30)

Sound with changes, all applied above:
- **Vendored tarballs:** never re-pack the same version (verified: stale installs with a warm cache, `EINTEGRITY` with a clean one). Install with `npm install ./vendor/...`, and check with a clean-cache `npm ci`.
- **rem, not px,** for spacing and radius, matching Tailwind and today's config; `--flxra-space-1` becomes `0.25rem`.
- **Motion:** `power3.out` added (`ease.outEmphasis`), since SplitReveal and the Cursor use it.
- **Z-index:** the rationale is corrected. Dialog is in the top layer, and Tooltip and the Dialog header are local. `raised` is dropped and `overlay` covers Nav and the Cursor.
- **color-mix:** only for tokens with transparency; opaque tokens are plain `var()`, because GSAP can't parse `color(srgb …)`. Gradients interpolate differently (by 1/255), which the docs will note.
- **Smaller fixes:** the gutter count is ×37; attw runs with `--profile esm-only`; the `ssr-check` imports the tokens; a literal-type assertion guards the `.d.ts`; aliases resolve at `:root`; and the Cursor's hex colour is noted.

Verified by experiment:
- Tailwind 3.4.17 output with `var()` colours: no `--tw-*-opacity`, and the only new classes are the aliases.
- Changesets `fixed`: both packages go to `0.2.0`, with the ui peer at `^0.2.0`.
- publint and attw are clean on a mock tarball.
- color-mix renders byte-identical text, backgrounds, borders and transitions in Chrome.

## Review 2: the revised design (Fable, 2026-11-30)

Sound with changes, all applied above. Verified by experiment: scope nesting and same-element scopes, the grid template (margin, 2400px cap, centring, auto-placement), the clamp coefficients, the contrast table, and a Style Dictionary 4.4.0 prototype.

- **Nav and the Cursor label** get no scope: they're blend/overlay text. They use `fg-overlay` (transparent on purpose).
- **The scope list** is corrected (Footer conditional, End's light card, pink placeholders need no scope). Red on dark is already used for hovers and is a listed exception.
- **Parity:** solid text anti-aliases differently at glyph edges, so commit (b) uses AA-aware diffing plus `getComputedStyle`. The old triplets are deleted in (b), not (a).
- **Grid:** a bleed is a frame, not a row; the default rules use `:where()`.
- **Style Dictionary:** a preprocessor plus a transitive transform, and custom formats for CSS, JS/`.d.ts` and SwiftUI.
- **Build:** ui gets a tokens devDependency so Turborepo orders the builds.
- **Smaller fixes:** the rename map, contrast-test gates on rounded values, interactive-state screenshots, rule order, and the rem note.
