# Dreamoda Design Tokens

Design tokens for **Dreamoda** — "Turn your taste into a fashion business." Extracted from the Dreamoda landing page so the same visual system can be reused across product surfaces (web, artifacts, marketing pages).

## System at a glance

- **Mood**: pearl-lilac soft luxury. Light, airy pearl backgrounds with a purple → lilac → rose brand gradient and a single gold premium accent.
- **Rhythm**: 8px spacing grid; 64px between page zones; mobile-first shell capped at 480px.
- **Type**: [Fraunces](https://fonts.google.com/specimen/Fraunces) (serif) for headings and emphasis — italic for gradient-clipped words — and [Outfit](https://fonts.google.com/specimen/Outfit) (sans) for everything else, on a ~1.25 modular scale from a 16px base.
- **Elevation**: purple-tinted soft shadows, never gray. Cards use `--shadow-card`; CTAs get the heavier lilac `--shadow-cta`.
- **Motion**: slow ambient loops (3–4s floats, glow, twinkle), quick UI feedback (180ms press, 320ms slide, 600ms reveal). All decorative motion is disabled under `prefers-reduced-motion`.
- **Accessibility**: 44px minimum touch targets, visible focus rings (`3px solid ink`, 3px offset), text opacity steps (`ink` → `ink-70` → `ink-50`) instead of new grays.

## Files

| File | Purpose |
| --- | --- |
| `tokens.css` | Drop-in CSS custom properties (`:root` scope). |
| `tokens.json` | [W3C Design Tokens Community Group](https://design-tokens.github.io/community-group/format/) format, for Style Dictionary / Figma Tokens / other pipelines. |

## Usage

```css
@import "./tokens.css";

.card {
  background: var(--white);
  border: 1px solid var(--line-soft);
  border-radius: var(--r-card);
  padding: var(--gap-card);
  box-shadow: var(--shadow-card);
}

.cta {
  background: var(--grad);
  color: var(--white);
  min-height: var(--cta-h);
  border-radius: var(--r-pill);
  box-shadow: var(--shadow-cta);
  letter-spacing: var(--ls-cta);
}
```

### Key conventions

- **Gradient text**: apply `--grad` (or `--grad-text-on-night` on dark surfaces) with `background-clip: text`, in italic Fraunces.
- **Dark surfaces**: the "night" gradient (`--grad-night`) with `--on-night` text and `--blush` icon accents — reserved for the category-proof moment.
- **Glass surfaces**: pair a `--glass-*` background with the matching `--blur-*` backdrop-filter and a `--line-faint` hairline.
- **Gold** is reserved for the Dream Space ownership moment (crown icon, `--grad-gold-well`); don't spread it across the page.
