# Tokens (roadmap step 4)

Fill `@flxra/tokens` with the portfolio's foundations: colour, spacing, radius, z-index and motion. Then make the portfolio consume them.

Drafted 2026-11-30. Reviewed by Fable the same day: sound, with changes, all applied (see the end).

**Revised 2026-11-30: evaluate before porting.** The portfolio's token system dates from its first version. Some of its patterns may be outdated or non-standard, for example text colours made with opacity. So the step now has two phases:
- **4a. Evaluate:** compare today's system with current practice and settle the decisions in "Phase 4a" below. The user decides each one.
- **4b. Implement:** build the tokens to match those decisions, then adopt them in the portfolio.

The "Token design" section below is the **baseline**, a faithful port of today's system. It's revised once 4a's decisions are made, and goes to Fable again before 4b starts.

The parity rule changes too. Anything that only renames or moves values must be pixel-identical. Anything a 4a decision changes on purpose (solid text colours, fluid spacing) is a **visible change**: it gets before/after screenshots and is approved in its own commit, as §5's grid work will be.

**Units:** every size is in **rem**, as Tailwind and the portfolio's config are today. The px values in this plan are only for reading; they assume the default 16px root size. px values would stop scaling for people who set a larger browser font size.

**Context:** Flxra is being built privately before it's published (see `setup-plan.md` → "Building before publishing"). This step cuts internal version `0.2.0` and doesn't publish. The portfolio installs a vendored tarball.

## Scope

**In:** colour (primitives and semantic tokens), spacing (a numeric scale plus responsive aliases), radius, z-index layers, and motion (CSS variables plus a JS export for GSAP).

**Out, with reasons:**
- **Type** (sizes, line heights, families) gets its own step.
  - The portfolio's sizes go through `fluid-tailwind`, which computes `clamp()` from literal rem values in the Tailwind config and can't read `var()`.
  - Surt and PP Editorial Old are commercial fonts and can't be shipped in a public package.
  - Both need decisions of their own.
- **The column grid** is step 5.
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
- **Delivered as:** grid variables in `@flxra/tokens`, plus either a `grid.css` or a `<Grid>` component; which one is decided in 4b.
- **A G-key overlay** for development, to show the columns over the page.

### 4. Typography

This stays a later step, as decided. Topic 3 should still be settled with type in mind, because the fluid method and the min/max viewport will be shared.

### Decisions so far (2026-11-30)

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
   - Still open: `grid.css` vs `<Grid>`.

### How 4a is run

- **A working session:** this plan, plus a comparison page:
  - on each surface: opacity (today), solid, pre-computed multiply, and live `mix-blend-mode`, each with its contrast ratio;
  - a grid and spacing preview: the real column grid over the home intro and a case-study section at phone, tablet and desktop widths, plus in-between widths, stepped vs fluid.

  This way the choices can be *seen*, not just read about.
- **Recording:** the decisions go into this plan, and "Token design" is rewritten to match.
- **Review:** the revised plan goes to Fable before 4b.

## Token design (baseline: a faithful port of today's system, revised after 4a)

Every name is prefixed `--flxra-`, as the roadmap decided. Everything lives in `tokens.css` under `:root`, outside any `@layer`. Custom properties aren't affected by layer order, so the Tailwind-unlayered problem doesn't apply here.

### Colour

**Primitives** are full colours, so anyone can use them directly:

```css
--flxra-black-100: rgb(0 0 0);
--flxra-black-90:  rgb(26 26 26);
--flxra-black-80:  rgb(51 51 51);
--flxra-white-100: rgb(255 255 255);
--flxra-white-95:  rgb(242 242 242);
--flxra-red-100:   rgb(199 16 16);
--flxra-pink-05:   rgb(252 234 227);
--flxra-pink-10:   rgb(250 220 209);
--flxra-pink-20:   rgb(245 186 163);
```

**Semantic tokens** are the 28 colours in today's Tailwind config, all of them used, with the same names:
- `--flxra-text-{primary, secondary, tertiary, primary-negative, …, action, on-action}`
- `--flxra-surface-{background, primary, …, button-active}`
- `--flxra-border-{…}`

Where a token has transparency, it's built from the primitive:

```css
--flxra-text-primary: color-mix(in srgb, var(--flxra-black-100) 80%, transparent);
--flxra-surface-primary: var(--flxra-white-95);
```

- **Why `color-mix`:** the primitive stays the single source of truth. `color-mix(in srgb, X p%, transparent)` gives the same colour as `rgba(X, p)`, because mixing with `transparent` works on premultiplied values.
- **The alternative** is to keep today's `"0, 0, 0"` RGB triplets with `rgb(var(--x) / .8)`. That's a Tailwind-era workaround: the primitives can't be used as colours on their own.
- **Opaque semantic tokens are a plain `var(--primitive)`**, never `color-mix(… 100% …)`. `color-mix` computes to `color(srgb … / a)`, which GSAP can't parse. Cursor tweens the dot's `backgroundColor` starting from `surface-primary-negative`, which is opaque and must stay `rgb()`. So `color-mix` is used only for the 14 tokens with transparency.
- **Verified by experiment** (Fable, headless Chrome at DPR 1 and 2, all 14 transparent tokens on light and dark backgrounds): text, solid backgrounds, borders and transition midpoints render byte-identically to `rgba()`. **Gradients can differ by 1/255**, because non-legacy colours interpolate in Oklab. The portfolio has no gradients; the docs will mention it.
- **The pixel diff is the final check.** If anything differs, fall back to literal `rgb(0 0 0 / 0.8)` values with a comment naming the primitive.
- **Tailwind opacity modifiers aren't used** (`bg-x/50` appears 0 times), so `var()` colours lose nothing.

### Spacing

**A numeric scale on a 4px base** keeps the existing proof token `--flxra-space-1` valid, which `Disclosure` uses:
- `--flxra-space-{1,2,3,4,5,6,8,10,12,16,20,24,32,40,48}` = 0.25rem × n, the same steps and units as Tailwind's default scale. `--flxra-space-1` changes from `4px` to `0.25rem`. That affects `Disclosure`; mention it in the changeset.
- The portfolio doesn't map these, because Tailwind's defaults already match.

**Responsive aliases**, as in roadmap §4. Each one references the numeric scale and switches at `48rem` (md) and `60rem` (lg):

| Alias | base / md / lg | Replaces in the portfolio |
|---|---|---|
| `--flxra-space-gutter-sm` | 8 / 16 / 24 | `px-2 md:px-4 lg:px-6` (×1) |
| `--flxra-space-gutter` | 16 / 24 / 32 | `gap-`/`p-`/`px-`/`pr-`/`pl-4 md:…-6 lg:…-8` (×37: gap 16, p 11, px 5, pr 3, pl 2) |
| `--flxra-space-stack` | 32 / 48 / 64 | `gap-y-8 md:gap-y-12 lg:gap-y-16`, `gap-8 md:gap-12 lg:gap-16` (×3) |
| `--flxra-space-section` | 128 / 160 / 192 | `pb-32 md:pb-40 lg:pb-48` (×1) |
| `--flxra-space-page-top` | 64 / 80 / 96 | `pt-16 md:pt-20 lg:pt-24` (×1) |

- **Aliases are resolved at `:root`.** Overriding `--flxra-space-4` on one section won't change `--flxra-space-gutter` inside it, because nested `var()` values are worked out where the alias is defined. The docs will say so.
- **Breakpoints in plain CSS:** custom properties can't be used inside `@media`, so `tokens.css` writes `48rem` and `60rem` as literals. They're also exported from JS (below), so a consumer can read them.
- **Only exact chain matches are replaced.** Every other responsive combination stays as literal Tailwind classes; there are 25 different chains in all.
- **The accidental one-offs stay untouched in the parity commit:**
  - `p-4 md:p-6 lg:p-4 xl:p-8`
  - `gap-16 / gap-12 / gap-8 / gap-2 md:gap-6 lg:gap-8`

  Each one becomes a separate commit only if the user decides to snap it to a token, with before/after screenshots.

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

**The JS export** is a new `"."` entry: a hand-written `index.js` (ESM) plus `index.d.ts`, with no build step:

```ts
export const motion = {
  duration: { fast: 0.25, base: 0.3, slow: 0.5, slower: 0.7 }, // seconds, for GSAP
  ease: { out: "power2.out", inOut: "power2.inOut", inOutSoft: "power1.inOut", outEmphasis: "power3.out", outStrong: "power4.out" },
} as const;
export const breakpoints = { sm: "30rem", md: "48rem", lg: "60rem", xl: "80rem", xxl: "100rem" } as const;
```

- **GSAP keeps exact named eases.** CSS gets the closest cubic-bezier, which is an approximation. The docs will say so.
- **Choreography durations stay local in the portfolio.** These are GSAP's `1`, `2`, `0.35`, `1.25` and so on. Only the eases are swapped for `motion.ease.*`, which are the same strings, so nothing changes visually.
- **Reduced motion** is the consumer's job for GSAP, as the End work already does. CSS components handle it in step 6.

## Package changes (`packages/tokens`)

- **`tokens.css`:** everything above, grouped by category, with one comment per group.
- **`package.json`:**
  - add `"."` to `exports` (`types` before `default`), and add `index.js` and `index.d.ts` to `files`;
  - set `"type": "module"`;
  - keep `sideEffects: ["*.css"]`.
- **Changeset:** a `minor` change, so `0.1.0 → 0.2.0`. Because the versions are `fixed`, `@flxra/ui` also becomes `0.2.0`, and its peer range moves to `^0.2.0`.
- **`README.md`:** an overview of the token categories and the JS import.

## Tests (`scripts/test-consumer.mjs`, examples)

- **New assertions** in the shipped and bundled CSS: `--flxra-space-gutter`, `--flxra-text-primary` and `--flxra-z-overlay`, in place of only `--flxra-space-1`.
- **Both examples** `import { motion } from "@flxra/tokens"` and render `motion.ease.out`. This proves that the JS entry and its types resolve in Next (with `tsc`) and in Vite (with `skipLibCheck: false`).
- **attw** also runs on the tokens tarball, now that it ships JS, with `--profile esm-only --exclude-entrypoints tokens.css`. Without that profile it flags the CommonJS import path, which this package deliberately doesn't support. Fable checked publint `--strict` and attw on a mock tarball: both clean.
- **`ssr-check.mjs`** imports `@flxra/tokens` in plain Node.
- **One example asserts a literal type**, `const e: "power2.out" = motion.ease.out`, so the hand-written `.d.ts` can't drift from the `.js`.

## Portfolio adoption (separate PR, in the portfolio repo)

1. **Cut the internal version:** after the Flxra PR merges, run `npx changeset version` in a Flxra PR (`0.2.0` with a CHANGELOG). Then `npm pack` in `packages/tokens`.
2. **Vendor the tarball:** copy it to `portfolio/vendor/flxra/flxra-tokens-0.2.0.tgz` and run `npm install ./vendor/flxra/flxra-tokens-0.2.0.tgz`. That adds the `file:` dependency and the lockfile integrity hash.
   - **Never overwrite a `.tgz` under the same version.** Any change means a new changeset, a new version and a new file.
   - Fable verified what happens if you re-pack changed contents as the same version: with a warm npm cache, `npm ci` silently installs the *old* contents, because the integrity hash is the cache key. With a clean cache, which is what Vercel has, both `npm ci` and `npm install` fail with `EINTEGRITY`.
   - **Check:** `npm ci --cache "$(mktemp -d)"`.
3. **CSS:** import `@flxra/tokens/tokens.css` in `app/layout.tsx` before `./global.css`, and delete the `:root` primitives from `global.css`.
4. **`tailwind.config.ts`:**
   - `colors.*` → `var(--flxra-*)`;
   - `borderRadius` → vars, plus `xs` and `full`;
   - `extend.spacing`: `gutter-sm`, `gutter`, `stack`, `section`, `page-top`;
   - `extend.zIndex`: `overlay`.
5. **Swap the exact spacing chains** for the aliases (`p-gutter`, `gap-gutter`, …).
6. **Swap in the tokens in the layout components:**
   - Nav and Cursor get `z-overlay` (the cursor dot keeps `z-[49]` or an arbitrary `calc`);
   - Cursor gets `rounded-full`.
7. **Swap GSAP eases** for `motion.ease.*`. That includes SplitReveal's `power3.out` and the Cursor's `"power3"` → `motion.ease.outEmphasis`; GSAP treats `"power3"` as `power3.out`, so nothing changes visually.
   - **Also swap the Cursor's hex `#C71010`** (`Cursor.tsx:40`, the same colour as `red-100`). Use `getComputedStyle` on `--flxra-red-100` or a JS colour export if one is added; otherwise leave it with a comment. The grep check below won't find it, because it looks for variable names, not hex values.
8. **Commits:**
   - (a) the dependency and the CSS variables;
   - (b) the Tailwind config;
   - (c) the spacing aliases;
   - (d) z-index and radius;
   - (e) eases;
   - then any one-off snaps the user approves, one commit each.

## Verification

- **Flxra:**
  - `npm ci`, `turbo run typecheck build` and `test:consumer` pass;
  - `npm pack --dry-run` in `packages/tokens` lists `tokens.css`, `index.js`, `index.d.ts`, `package.json`, `README.md`, `LICENSE` and `CHANGELOG.md`.
- **Portfolio:**
  - `lint`, `typecheck` and `build` pass, and `npm ci` works from a clean clone, so Vercel can resolve the `file:` tarball;
  - the headless-Chrome pixel diff against production at the usual scroll positions (home, one case study, a frame page, the dialog) at phone, tablet and desktop widths shows **zero diff**;
  - one extra diff with the browser's default font size at 20px, to confirm everything still scales with it (rem);
  - `npm ci --cache "$(mktemp -d)"` succeeds;
  - a Vercel preview build succeeds.
- **Grep checks:**
  - none of the old `--black-*`/`--pink-*`/`--red-*`/`--white-*` names are left;
  - none of the replaced chains remain.

## Risks

- **`color-mix` rendering:** expected to be identical. If the diff shows sub-pixel colour differences, fall back to literal `rgb(… / a)` (defined above).
- **Tailwind 3 with `var()` colours:** the utilities output the raw value. That's fine because no opacity modifiers are used. If one is added later, it won't work without `<alpha-value>`. This is noted in the config.
- **Vendored tarball upkeep:** each new internal version means re-packing and committing a binary (about 2 kB). That's fine at this size.
- **Breakpoints in two places** (`tokens.css` literals and the Tailwind `screens`): they must stay equal. The JS `breakpoints` export is the documented source, and a later step could generate the Tailwind `screens` from it.

## Review (Fable, 2026-11-30)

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
