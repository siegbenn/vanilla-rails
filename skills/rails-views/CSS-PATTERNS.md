# Modern CSS Patterns

> Synthesized from: "Modern CSS Patterns in Campfire" (Jason Zimdars)

## The Philosophy

Campfire was built with vanilla CSS — fully `#nobuild` without compiling or preprocessors. Uses the latest web platform features available in evergreen browsers.

## Colors with oklch()

`oklch()` offers access to wider color spaces and greatly improves developer ergonomics. LCH stands for Lightness (0%-100%), Chroma (0-0.5), Hue (0-360deg).

```css
:root {
  /* Define pure LCH values */
  --lch-gray: 96% 0.005 96;
  --lch-gray-dark: 92% 0.005 96;
  --lch-gray-darker: 75% 0.005 96;

  --lch-blue: 54% 0.23 255;
  --lch-blue-light: 95% 0.03 255;
  --lch-blue-dark: 80% 0.08 255;

  /* Wrap in oklch() for abstract custom properties */
  --color-border: oklch(var(--lch-gray));
  --color-border-dark: oklch(var(--lch-gray-dark));
  --color-link: oklch(var(--lch-blue));
  --color-selected: oklch(var(--lch-blue-light));

  /* Alpha transparency variants are trivial */
  --color-link-50: oklch(var(--lch-blue) / 0.5);
}
```

You can read the values without a color picker. Same hue and chroma with different lightness = obviously related colors with different weights.

## Custom Properties as Mini APIs

### Fallback Values Instead of Declarations

Instead of declaring variables at the top and using them below:

```css
/* ❌ Verbose boilerplate */
.btn {
  --btn-color: var(--color-text);
  color: var(--btn-color);
}

/* ✅ Inline with fallbacks */
.btn {
  color: var(--btn-color, var(--color-text));
  background-color: var(--btn-background, var(--color-text-reversed));
  border: var(--btn-border-size, 1px) solid var(--btn-border-color, var(--color-border));
  border-radius: var(--btn-border-radius, 2em);
  padding: var(--btn-padding, 0.5em 1.1em);
}
```

`--btn-color` is optional. If set, the rule uses it; if not, it falls back. Tighter, all defaults inline.

### Variants via Custom Property Overrides

```css
.btn--reversed {
  --btn-background: var(--color-text);
}

.btn--negative {
  --btn-background: var(--color-negative);
}

:is(.btn--reversed, .btn--negative) {
  --btn-color: var(--color-text-reversed);
}

.btn--borderless {
  --btn-border-size: 0;
}
```

### Shared Values for Layout Coordination

```css
:root {
  --btn-size: 2.65em;
}

body {
  --footer-height: calc(var(--block-space) + var(--btn-size) + var(--block-space));
  grid-template-rows: 1fr var(--footer-height);
}
```

No magic numbers — the footer height derives from the button size and spacing.

## :has() Selector

### Replace Server-Side Conditionals

Instead of:
```erb
<% if @room.memberships.unread.any? %>
  <!-- render the dot -->
<% end %>
```

Use pure CSS:
```css
#sidebar:where(:not([open]):has(.unread))::after {
  --size: 1em;
  aspect-ratio: 1;
  background-color: var(--color-negative);
  block-size: var(--size);
  border-radius: calc(var(--size) * 2);
  content: "";
  position: absolute;
}
```

### Query Across Turbo Frame Boundaries

When a toggle button in a Turbo Frame controls the visual state of its parent row:

```css
.membership-item:has(.btn.invisible) {
  opacity: 0.5;
}
```

No JavaScript needed. Works even when the button updates via Turbo.

### Count-Based Layouts

Adjust layout based on number of child elements:

```css
/* Four avatars (default) */
.avatar__group {
  --avatar-size: 2.5ch;
  display: grid;
  grid-template-columns: 1fr 1fr;
}

/* Two avatars */
.avatar__group:where(:has(> :last-child:nth-child(2))) {
  --avatar-size: 3.5ch;
}

/* Three avatars */
.avatar__group:where(:has(> :last-child:nth-child(3))) {
  /* adjust layout for three */
}
```

## Responsive Design

### Zero Viewport Media Queries

Campfire has a single breakpoint based on content, not device:

```css
@media (max-width: 100ch) {
  /* Sidebar collapses to menu */
}
```

Using characters (ch) as the unit ensures correct behavior regardless of device — it responds to the type, not the viewport. Layout adapts if you enlarge font size past a certain point too.

### Input Capability Queries

Don't assume viewport width = device type. Query actual capabilities:

```css
/* Devices with hover capability (mouse/trackpad) */
@media (any-hover: hover) and (pointer: fine) {
  /* Reveal button only on hover */
}

/* Touch-only devices */
@media (any-hover: none) and (pointer: coarse) {
  /* Show button always */
}
```

This is magical with iPad Pro: docked on Magic Keyboard (trackpad detected) → hover behavior. Lift it off → touch behavior appears immediately.

## CSS Nesting

Native CSS nesting, no preprocessor needed:

```css
.btn {
  /* base styles */

  &:hover {
    /* hover styles */
  }

  &--reversed {
    /* variant */
  }
}
```

## Key Principles

1. **Vanilla CSS** — no Sass, no PostCSS, no Tailwind, no build step
2. **oklch()** — readable, adjustable colors without shifting hue
3. **Custom properties as APIs** — fallback values, variant overrides, coordinated layout
4. **:has()** — replace server-side conditionals and JavaScript state management with CSS
5. **Content-based breakpoints** — `ch` units, not device pixel widths
6. **Capability queries** — `any-hover` and `pointer`, not viewport width
7. **No magic numbers** — derive values from custom properties with `calc()`
