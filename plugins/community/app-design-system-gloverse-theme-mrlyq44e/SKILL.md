# App Design System — Gloverse Theme

This file is the implementation reference for recreating the visual language shown in the supplied Gloverse brand screens. The product should feel like a premium editorial brand manual translated into a functional web app: white space, near-black typography, warm neutral surfaces, yellow-gold chrome, condensed display type, and highly disciplined composition.

---

## 1. Core Direction

### Brand feeling

- Premium, editorial, graphic, and confident
- Minimal but not sterile
- Warm rather than clinical
- Fashion/brand-guideline energy rather than generic SaaS
- Strong hierarchy with oversized condensed headlines
- Quiet UI chrome so the brand typography remains dominant

### Visual principles

1. **White is the canvas.** Most screens should remain predominantly white.
2. **Ink is nearly black, never pure black.** Use a slightly warm near-black.
3. **Gold chrome is the only signature accent.** Do not introduce competing accent colors.
4. **Typography creates the drama.** Avoid decorative UI when scale, tracking, and layout can do the work.
5. **Panels are large, quiet, and rounded.** Use thin borders, not heavy shadows.
6. **Microcopy is spaced, uppercase, and precise.** Metadata should resemble a printed brand manual.

### Avoid

- Generic SaaS blue
- Glassmorphism
- Neon or rainbow gradients
- Heavy shadows
- Excessively small cards
- Dense dashboards
- Bright secondary accent colors
- Rounded-pill styling on every control
- Random font substitutions
- Distorting, outlining, rotating, or recoloring the wordmark

---

## 2. Color System

### Canonical palette

```css
:root {
  --rose-moon: #FFFFFF;
  --background: #FFFFFF;
  --surface: #FFFFFF;
  --surface-muted: #FAF7F1;
  --warm-surface: #FAF7F1;

  --ink: #1A1712;
  --ink-soft: #57524D;
  --ink-muted: #8F8982;

  --line: #E2DED8;
  --line-soft: #ECE8E3;

  --rosegold: #D4A82C;
  --gold: #D4A82C;
  --gold-dark: #A97705;
  --gold-mid: #E0B63B;
  --gold-light: #F6D978;
  --gold-highlight: #FFF0AC;

  --white: #FFFFFF;
  --black-panel: #100B09;
}
```

### Signature yellow-gold chrome

Use the chrome gradient for the wordmark accent, premium CTAs, selected brand moments, large showcase tiles, and signature visual assets.

```css
.gold-chrome {
  background: linear-gradient(
    125deg,
    #F2CE62 0%,
    #D9A61B 24%,
    #FFF0A6 48%,
    #C89508 70%,
    #F4D775 100%
  );
}
```

A more directional chrome variation may be used for large image-like surfaces:

```css
.gold-chrome-panel {
  background:
    linear-gradient(
      135deg,
      #EFCB65 0%,
      #D8A51D 28%,
      #FFF2B3 50%,
      #C9980E 72%,
      #F0CE70 100%
    );
}
```

### Usage ratio

- Canvas / white: 60%
- Ink / black: 25%
- Chrome gold: 10%
- Warm surface: 5%

### Color rules

- Never use pure `#000000` for large UI text.
- Gold should feel intentional, not decorative.
- Large gold surfaces are allowed only in branded showcase or premium states.
- Functional states may use conventional semantic colors, but keep them desaturated and secondary to the brand palette.

---

## 3. Typography System

Use four font roles exactly as shown in the visual reference.

```css
:root {
  --font-display: "Anton", "Arial Narrow", sans-serif;
  --font-body: "Syne", "Inter", sans-serif;
  --font-micro: "Inconsolata", monospace;
  --font-signature: "Caveat", cursive;
}
```

Recommended import:

```css
@import url('https://fonts.googleapis.com/css2?family=Anton&family=Caveat:wght@400;500;600&family=Inconsolata:wght@400;700&family=Syne:wght@400;500;600;700&display=swap');
```

### 3.1 Anton — display and wordmark

Use for:

- Wordmark
- Page titles
- Section titles
- Large numeric statements
- Marquees
- Key product headlines

Rules:

- Weight: 400
- Tracking: approximately `0.02em` where the design needs air
- Line-height: `0.85–0.95`
- Mostly title case or uppercase
- Never below 32px
- Never use for paragraphs, controls, form fields, or table body copy

```css
.display-xl {
  font-family: var(--font-display);
  font-size: clamp(4rem, 8vw, 8rem);
  line-height: 0.86;
  letter-spacing: 0.01em;
}

.display-lg {
  font-family: var(--font-display);
  font-size: clamp(3rem, 5vw, 5.5rem);
  line-height: 0.9;
}

.display-md {
  font-family: var(--font-display);
  font-size: clamp(2rem, 3.5vw, 3.75rem);
  line-height: 0.95;
}
```

### 3.2 Syne — body and editorial copy

Use for:

- Product UI copy
- Long-form paragraphs
- Descriptions
- Navigation labels when not using micro type
- Buttons and form controls

Rules:

- Weight: 400–700
- Normal tracking
- Warm and readable
- Keep paragraphs comfortably wide, but not full-screen

```css
.body-lg {
  font-family: var(--font-body);
  font-size: 1.125rem;
  line-height: 1.55;
  font-weight: 400;
}

.body-md {
  font-family: var(--font-body);
  font-size: 1rem;
  line-height: 1.5;
}

.body-sm {
  font-family: var(--font-body);
  font-size: 0.875rem;
  line-height: 1.45;
}
```

### 3.3 Inconsolata — micro labels and metadata

Use for:

- Section numbers
- Eyebrows
- Metadata
- Tags
- Technical labels
- Navigation categories
- Legal and utility text

Rules:

- Weight: 400 or 700
- Always uppercase
- Tracking: `0.2em–0.3em`
- Use sparingly and at small sizes

```css
.micro-label {
  font-family: var(--font-micro);
  font-size: 0.7rem;
  font-weight: 400;
  text-transform: uppercase;
  letter-spacing: 0.24em;
  color: var(--ink-muted);
}

.micro-label-gold {
  color: var(--gold);
}
```

### 3.4 Caveat — signature accent

Use for:

- One handwritten phrase
- Signature moments
- Small editorial annotations
- Brand personality accents

Rules:

- Weight: 400
- Use only once per screen or section
- Gold chrome or ink only
- Never use for headlines, form labels, or navigation

```css
.signature {
  font-family: var(--font-signature);
  font-size: clamp(2.5rem, 5vw, 5rem);
  line-height: 1;
  color: var(--gold);
}
```

---

## 4. Wordmark

### Construction

- Base font: Anton
- Uppercase
- Warm ink base
- The signature segment may use the gold chrome gradient
- Keep the original proportions

```css
.wordmark {
  font-family: var(--font-display);
  font-size: 2rem;
  line-height: 1;
  letter-spacing: 0.01em;
  color: var(--ink);
}

.wordmark-accent {
  color: transparent;
  background: linear-gradient(120deg, #D8A61C, #FFF0A6, #B88205);
  background-clip: text;
  -webkit-background-clip: text;
}
```

### Clear space

- Minimum clear space on all sides: one cap-height of the wordmark
- Never crowd the logo against navigation, cards, or viewport edges

### Minimum size

- Digital: 24px tall minimum
- Print: 18mm minimum
- Below that size, use the heart/monogram symbol alone

### Never

- Stretch
- Recolor arbitrarily
- Outline
- Rotate
- Add shadows
- Place on noisy imagery without a clean field

---

## 5. Page Layout

### Global shell

```css
.app-shell {
  min-height: 100vh;
  background: var(--background);
  color: var(--ink);
}

.page-container {
  width: min(calc(100% - 64px), 1460px);
  margin-inline: auto;
}
```

Desktop page padding: `40–48px`

Tablet page padding: `28–32px`

Mobile page padding: `18–20px`

### Grid

- Desktop: 12 columns, 24px gutters
- Tablet: 8 columns, 20px gutters
- Mobile: 4 columns, 16px gutters

### Spacing scale

```css
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;
  --space-16: 64px;
  --space-20: 80px;
  --space-24: 96px;
  --space-30: 120px;
}
```

### Section heading anatomy

A major section heading should contain:

- Optional gold section number in micro type
- Large Anton title
- Thin full-width divider beneath
- Optional right-aligned gold microcopy

```text
05     Color System                                  WHITE · GOLD · BLACK
────────────────────────────────────────────────────────────────────────
```

---

## 6. Header and Navigation

### Desktop header

- Height: 72px
- White background
- Thin bottom border
- Wordmark left
- Centered navigation
- Gold chrome CTA right
- Optional final utility icon separated by a vertical rule

```css
.site-header {
  height: 72px;
  display: grid;
  grid-template-columns: 220px 1fr auto;
  align-items: center;
  border-bottom: 1px solid var(--line);
  background: rgba(255,255,255,0.96);
}
```

### Navigation labels

```css
.nav-link {
  font-family: var(--font-micro);
  font-size: 0.72rem;
  text-transform: uppercase;
  letter-spacing: 0.22em;
  color: var(--ink-soft);
}
```

### Header CTA

- Pill shape is appropriate here
- Gold chrome background
- Black uppercase Syne text
- Optional arrow
- Height: 38–44px

```css
.header-cta {
  min-height: 40px;
  padding-inline: 24px;
  border-radius: 999px;
  border: 1px solid rgba(169,119,5,.35);
  background: linear-gradient(115deg, #F2CC63, #D7A417, #F7DF89);
  color: var(--ink);
  font-family: var(--font-body);
  font-size: 0.75rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}
```

### Mobile navigation

- 64px header
- Wordmark left
- Menu icon right
- Full-screen white menu
- Large Anton links
- Gold micro labels for secondary actions

---

## 7. Panels and Cards

### Standard panel

```css
.panel {
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 18px;
  padding: 40px;
}
```

### Large typography specimen panel

- White background
- 18–20px radius
- 1px border
- 40–48px internal padding
- Header row with font name left and specs right
- Divider
- Large sample text
- Small explanatory caption beneath

### Color specimen card

A color card has two zones:

1. Upper swatch area, approximately 52% of card height
2. Lower information area with color name, token aliases, hex value, and description

```css
.color-card {
  overflow: hidden;
  border: 1px solid var(--line);
  border-radius: 18px;
  background: var(--surface);
}

.color-card__swatch {
  min-height: 165px;
  padding: 20px;
  display: flex;
  align-items: flex-end;
  justify-content: flex-end;
}
```

### Showcase tiles

Large square or portrait tiles may use:

- White
- Near-black
- Gold chrome

Place a circular seal, monogram, or restrained brand graphic in the center.

### Hover behavior

- Translate upward by 1–2px
- Slightly deepen the border
- Optional very soft shadow
- Never add glow

```css
.interactive-card {
  transition: transform 160ms ease, border-color 160ms ease, box-shadow 160ms ease;
}

.interactive-card:hover {
  transform: translateY(-2px);
  border-color: #CFC9C2;
  box-shadow: 0 10px 28px rgba(26, 23, 18, 0.06);
}
```

---

## 8. Circle Seals

Circular typography seals are a core brand device.

### Structure

- Text arranged around a circular path
- Wide letter spacing
- Small centered symbol, heart, monogram, or blank center
- May appear in ink, white, or gold
- Must maintain generous negative space

### Approved combinations

- Ink text on white
- White text on black
- Gold text on white
- Ink text on gold chrome
- White monogram on gold chrome

### Motion

Optional slow rotation:

```css
@keyframes seal-spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.circle-seal[data-animated="true"] {
  animation: seal-spin 24s linear infinite;
}

@media (prefers-reduced-motion: reduce) {
  .circle-seal[data-animated="true"] {
    animation: none;
  }
}
```

Rotation should be slow, smooth, and decorative only.

---

## 9. Buttons

### Gold primary button

Use for the single highest-value action on a screen.

```css
.button-gold {
  min-height: 46px;
  padding: 0 24px;
  border-radius: 999px;
  border: 1px solid rgba(169,119,5,.35);
  background: linear-gradient(115deg, #F1CA5F, #D3A115, #F8E18B);
  color: var(--ink);
  font-family: var(--font-body);
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
}
```

### Ink primary button

```css
.button-ink {
  min-height: 46px;
  padding: 0 22px;
  border-radius: 12px;
  border: 1px solid var(--ink);
  background: var(--ink);
  color: var(--white);
  font-family: var(--font-body);
  font-weight: 700;
}
```

### Secondary button

```css
.button-secondary {
  min-height: 46px;
  padding: 0 22px;
  border-radius: 12px;
  border: 1px solid var(--line);
  background: var(--white);
  color: var(--ink);
}
```

### Button rules

- One dominant action per section
- Pill buttons are reserved for header CTAs, filters, compact controls, and premium actions
- Product form actions may use 10–12px radius
- Minimum hit area: 44×44px
- Avoid icon-only actions unless universally understood

---

## 10. Forms

```css
.field-label {
  display: block;
  margin-bottom: 8px;
  font-family: var(--font-micro);
  font-size: 0.72rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.16em;
  color: var(--ink-soft);
}

.input {
  width: 100%;
  min-height: 50px;
  padding-inline: 16px;
  border: 1px solid var(--line);
  border-radius: 12px;
  background: var(--white);
  color: var(--ink);
  font-family: var(--font-body);
}

.input:focus {
  outline: none;
  border-color: var(--gold);
  box-shadow: 0 0 0 3px rgba(212,168,44,.13);
}
```

Use warm-surface field groups for complex forms. Keep fields visually quiet and spacious.

---

## 11. Tables and Data Views

- White background
- Thin horizontal dividers
- Minimal vertical borders
- Anton only for major totals or section metrics
- Inconsolata uppercase for column labels
- Syne for values and descriptions
- Selected rows use `#FFF8E6`

```css
.table-head {
  font-family: var(--font-micro);
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  color: var(--ink-muted);
}
```

---

## 12. Status, Tags, and Metadata

### Metadata row

```css
.meta-row {
  display: flex;
  gap: 18px;
  align-items: center;
  font-family: var(--font-micro);
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.18em;
  color: var(--ink-muted);
}
```

Use centered dots as separators where appropriate:

```text
WHITE · GOLD · BLACK · EVERY GLOVERSE VOICE
```

### Badges

Badges should be compact, mostly neutral, and use micro typography. Use pale gold only for premium or selected states.

---

## 13. Motion

### Approved motion

- Slow circle-seal rotation
- 1–2px card lift
- Soft underline expansion on nav hover
- Gold chrome shimmer used rarely
- Gentle marquee for branded content

### Timing

```css
:root {
  --ease-standard: cubic-bezier(.2,.8,.2,1);
  --duration-fast: 140ms;
  --duration-normal: 220ms;
  --duration-slow: 500ms;
}
```

Do not animate large parts of the interface continuously.

---

## 14. Responsive Behavior

### Desktop

- Preserve wide editorial spacing
- Use multi-column card grids
- Keep major headings oversized
- Header navigation remains visible

### Tablet

- Reduce page margins
- Collapse 4-card rows to 2 columns
- Keep typography specimen cards full width

### Mobile

- Single-column layout
- Header becomes menu-based
- Display headlines remain bold but avoid clipping
- Reduce card padding from 40px to 24px
- Circular seals scale proportionally
- Avoid horizontal scrolling except intentional carousels

```css
@media (max-width: 720px) {
  .page-container {
    width: min(calc(100% - 36px), 100%);
  }

  .panel {
    padding: 24px;
    border-radius: 16px;
  }
}
```

---

## 15. Accessibility

- Maintain WCAG AA contrast for all functional copy
- Do not place small gold text on white unless contrast is sufficient
- Use visible focus rings
- Respect `prefers-reduced-motion`
- Do not rely on gold alone to communicate state
- Minimum touch target: 44×44px
- Body text should not fall below 14px
- Preserve semantic heading order even when visual sizes differ

---

## 16. Tailwind Token Example

```js
export default {
  theme: {
    extend: {
      colors: {
        canvas: '#FFFFFF',
        ink: '#1A1712',
        muted: '#8F8982',
        line: '#E2DED8',
        surface: '#FAF7F1',
        gold: '#D4A82C',
        goldDark: '#A97705',
        blackPanel: '#100B09',
      },
      fontFamily: {
        display: ['Anton', 'Arial Narrow', 'sans-serif'],
        body: ['Syne', 'Inter', 'sans-serif'],
        micro: ['Inconsolata', 'monospace'],
        signature: ['Caveat', 'cursive'],
      },
      borderRadius: {
        panel: '18px',
        control: '12px',
      },
      letterSpacing: {
        micro: '0.22em',
      },
    },
  },
};
```

---

## 17. Implementation Checklist

Before shipping a screen, verify:

- The screen is predominantly white or warm neutral
- There is only one signature accent: yellow-gold chrome
- Main headings use Anton
- Body copy uses Syne
- Micro labels use uppercase Inconsolata with wide tracking
- Caveat appears only as a rare signature accent
- Large sections are divided by thin neutral rules
- Cards use 1px borders and 16–20px radii
- Gold is not overused
- The wordmark has sufficient clear space
- No wordmark distortion, outline, rotation, or arbitrary recoloring is present
- Motion is slow and restrained
- Mobile layouts preserve hierarchy and negative space

This design system should make the application feel like a living Gloverse brand book rather than a conventional dashboard.

## Provenance

Formalized by Open Design from candidate 31a416b7-f042-48f5-aa19-1a184185ff9d.
