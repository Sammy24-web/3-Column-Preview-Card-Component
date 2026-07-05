# Three-Column Preview Card Component

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Folder Structure](#folder-structure)
- [HTML Structure](#html-structure)
- [CSS Architecture](#css-architecture)
- [Mobile-First Workflow](#mobile-first-workflow)
- [Layout System](#layout-system)
- [Responsive Design](#responsive-design)
- [Color Palette](#color-palette)
- [Typography](#typography)
- [Buttons](#buttons)
- [CSS Variables](#css-variables)
- [Accessibility](#accessibility)
- [Browser Compatibility](#browser-compatibility)
- [Performance](#performance)
- [Customization Guide](#customization-guide)
- [Best Practices Demonstrated](#best-practices-demonstrated)
- [Challenges and Solutions](#challenges-and-solutions)
- [Future Improvements](#future-improvements)
- [Lessons Learned](#lessons-learned)
- [Conclusion](#conclusion)

---

## Overview

**Three-Column Preview Card Component** is a responsive front-end UI component that presents three vehicle categories—Sedans, SUVs, and Luxury—in a visually clean, card-based layout. Each card features a distinct background color, an SVG icon, a heading, a short description, and a call-to-action button.

Built with **only HTML and CSS**, this project demonstrates a **mobile-first development workflow** using **CSS Flexbox**, **CSS Custom Properties (Variables)**, and **Google Fonts**. No JavaScript or CSS frameworks were used, relying entirely on modern CSS capabilities to create a fully responsive, accessible, and visually polished component.

This project serves as both a portfolio piece and a practical reference for front-end fundamentals—semantic markup, responsive design, component architecture, and clean, maintainable styling.

---

## Features

- **Mobile-first responsive design** — Built for small screens first, then enhanced for tablets and desktops using `min-width` media queries.
- **Semantic HTML5** — Uses `<main>`, `<article>`, `<h2>`, `<footer>`, and proper landmark regions for accessibility and SEO.
- **CSS Flexbox layout** — Powers the page centering, card layout, and vertical spacing inside each card.
- **Pure CSS styling** — Zero JavaScript, zero external CSS frameworks. Every visual effect is achieved with CSS alone.
- **CSS custom properties** — Centralized theme variables for colors, fonts, spacing, border radius, and shadows.
- **Responsive typography** — Heading sizes scale fluidly across viewports using the `clamp()` function.
- **Equal-height cards** — Flexbox ensures all three cards stretch to the same height regardless of content length.
- **Accessible buttons** — Visible focus outlines, hover transitions, active scale effects, and keyboard navigation support.
- **Hover, focus, and active states** — Buttons provide clear visual feedback for every interaction state.
- **Reusable component structure** — BEM-style naming makes the CSS modular, predictable, and easy to extend.
- **Clean, scalable codebase** — Organized CSS with clearly labeled sections and meaningful class names.

---

## Technologies Used

| Technology       | Purpose                           |
| ---------------- | --------------------------------- |
| HTML5            | Semantic page structure           |
| CSS3             | Styling and visual presentation   |
| Flexbox          | Layout system                     |
| CSS Variables    | Theme and design token management |
| Media Queries    | Responsive breakpoints            |
| Google Fonts     | Custom typography                 |

---

## Folder Structure

```
3-column-preview-card/
│
├── index.html
├── CSS
│   ├── styles.css
├── images/
│   ├── icon-sedans.svg
│   ├── icon-suvs.svg
│   ├── icon-luxury.svg
│   └── screenshot.png
└── README.md
```

| File / Folder     | Purpose                                                  |
| ----------------- | -------------------------------------------------------- |
| `index.html`      | Main HTML document with semantic markup                  |
| `styles.css`      | All component styles organized in labeled sections       |
| `images/`         | Directory containing SVG icons and project screenshot    |
| `icon-sedans.svg` | Sedan vehicle icon                                       |
| `icon-suvs.svg`   | SUV vehicle icon                                         |
| `icon-luxury.svg` | Luxury vehicle icon                                      |
| `screenshot.png`  | Project preview image for documentation                  |
| `README.md`       | Project documentation                                    |

---

## HTML Structure

The HTML follows a **semantic, accessible, and minimal** structure. Each element serves a clear purpose.

```html
<main class="card-component">
  <article class="card card--sedans">
    <img src="./images/icon-sedans.svg" alt="Sedan car icon" class="card__icon">
    <h2 class="card__title">Sedans</h2>
    <p class="card__description">Choose a sedan for its affordability...</p>
    <a href="#" class="card__button">Learn More</a>
  </article>
  <!-- Two additional <article> elements for SUVs and Luxury -->
</main>

<footer class="attribution" role="contentinfo">
  Challenge by <a href="...">Frontend Mentor</a>.
  Coded by <a href="#">Your Name Here</a>.
</footer>
```

### `<main>`

The `<main>` element wraps the card component and serves as the **primary content landmark**. It helps screen readers jump directly to the main content and improves SEO by identifying the page's core content.

### Card Container (`.card-component`)

The container is a Flexbox parent that switches between a **vertical stack on mobile** and a **horizontal row on desktop**. It handles the outer rounded corners and box shadow.

### Individual Cards (`<article class="card card--sedans">`)

Each vehicle category is wrapped in an `<article>` element, which is semantically correct for **self-contained, reusable content**. The BEM modifier (`--sedans`, `--suvs`, `--luxury`) applies the card-specific background color.

Each `<article>` is a Flexbox column container that:

- Stacks the icon, heading, description, and button vertically
- Uses `flex-grow: 1` on the description to fill available space
- Uses `margin-top: auto` on the button to keep it pinned to the bottom

### Icon (`<img class="card__icon">`)

SVG icons are embedded via `<img>` tags with explicit `width` and `height` attributes to prevent layout shifts. Descriptive `alt` text ensures screen readers convey the icon's meaning.

### Heading (`<h2 class="card__title">`)

An `<h2>` heading provides proper **document hierarchy**. The text is uppercased via CSS (`text-transform: uppercase`) rather than in the HTML, keeping content separate from presentation.

### Description (`<p class="card__description">`)

A `<p>` element holds the vehicle description. It receives `flex-grow: 1` so that longer or shorter descriptions still result in evenly-aligned buttons across all cards.

### Button (`<a class="card__button">`)

An `<a>` element with `href="#"` acts as the call-to-action. It is styled as a pill-shaped button with hover, focus, and active states. Using an anchor instead of a `<button>` is intentional—the component is a preview card, and the link would navigate to a detail page in a real application.

### Footer (`<footer class="attribution">`)

The `<footer>` uses `role="contentinfo"` (redundant but explicit) and contains the attribution required by the Frontend Mentor challenge.

---

## CSS Architecture

The stylesheet is organized into **nine clearly labeled sections** to promote maintainability, readability, and scalability.

```css
/* ========================================
   1. CSS Reset
   ======================================== */

/* ========================================
   2. CSS Variables
   ======================================== */

/* ========================================
   3. Base Styles
   ======================================== */

/* ========================================
   4. Typography
   ======================================== */

/* ========================================
   5. Layout
   ======================================== */

/* ========================================
   6. Card Component
   ======================================== */

/* ========================================
   7. Buttons
   ======================================== */

/* ========================================
   8. Utilities
   ======================================== */

/* ========================================
   9. Media Queries
   ======================================== */
```

### 1. CSS Reset

A universal reset removes default margins, paddings, and sets `box-sizing: border-box` on all elements. This creates a **consistent baseline** across browsers and prevents unexpected spacing.

```css
*,
*::before,
*::after {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}
```

### 2. CSS Variables

All design tokens are centralized in `:root`. This makes **global theme changes trivial**—update one value and it propagates everywhere.

### 3. Base Styles

Sets the body as a **flex column** centered both horizontally and vertically. Defines the background color, default font, and line height. Also includes global resets for `<img>` and `<a>` elements.

### 4. Typography

Scoped font styles for `.card__title` and `.card__description`. Keeps typography rules **isolated to the component** rather than polluting global styles.

### 5. Layout

Styles for `.card-component`—the Flexbox container that houses all three cards.

### 6. Card Component

Styles for `.card`, `.card__icon`, `.card__title`, `.card__description`, and the three modifier classes (`.card--sedans`, `.card--suvs`, `.card--luxury`).

### 7. Buttons

Complete button styling including default appearance, per-card color overrides, and all interactive states (`:hover`, `:active`, `:focus-visible`).

### 8. Utilities

Contains the `.attribution` footer styles—small, self-contained, and easy to locate.

### 9. Media Queries

Two `min-width` breakpoints progressively enhance the mobile layout for tablet (768px) and desktop (1024px) viewports.

---

## Mobile-First Workflow

### What Is Mobile-First?

**Mobile-first** means designing and writing CSS for the **smallest screen size first**, then adding styles for larger screens via `min-width` media queries. The mobile styles are the default, and tablet/desktop styles are treated as enhancements.

### Why Mobile-First?

- **Faster performance on mobile devices** — mobile styles load first, and desktop enhancements only apply when the viewport is wide enough.
- **Forces content prioritization** — you must decide what's truly important when space is limited.
- **Future-friendly** — new devices tend to be smaller, not larger.
- **Less CSS to override** — `min-width` queries add styles; `max-width` queries override them. The additive approach produces cleaner code.

### Example

```css
/* Mobile default: cards stack vertically */
.card-component {
  display: flex;
  flex-direction: column;
}

/* Desktop enhancement: cards sit in a row */
@media (min-width: 1024px) {
  .card-component {
    flex-direction: row;
  }
}
```

On mobile, the default `flex-direction: column` stacks the cards. On desktop, the media query overrides it to `row`. No `max-width` queries are used—only progressive enhancement with `min-width`.

---

## Layout System

The entire layout is powered by **CSS Flexbox**.

### Centered Page Layout

```css
body {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
}
```

The body acts as a flex container that centers its children (the card component and footer) both horizontally and vertically. `min-height: 100vh` ensures the component is always centered, even on tall screens.

### Card Container

```css
.card-component {
  display: flex;
  flex-direction: column;    /* stacked on mobile */
  width: 100%;
  max-width: 340px;
  border-radius: 0.75rem;
  overflow: hidden;
}
```

The container switches to `flex-direction: row` at 1024px, creating a three-column layout.

### Inside Each Card

```css
.card {
  display: flex;
  flex-direction: column;
  padding: 2rem;
}

.card__description {
  flex-grow: 1;     /* fills available space */
}

.card__button {
  margin-top: auto;  /* pins button to bottom */
  align-self: flex-start;
}
```

`flex-grow: 1` on the description pushes the button to the bottom. `margin-top: auto` is a safety net that also forces the button to the bottom of the flex container. Together, they ensure **buttons stay aligned regardless of description length**.

---

## Responsive Design

The component adapts across three breakpoints using only `min-width` media queries.

### Mobile (Default)

| Property          | Value                        |
| ----------------- | ---------------------------- |
| Layout            | Single column, stacked       |
| Card width        | 100% (constrained to 340px)  |
| Card padding      | 2rem                         |
| Container corners | All four rounded (12px)      |

### Tablet (768px and above)

```css
@media (min-width: 768px) {
  body {
    padding: 3rem 2rem;
  }
  .card-component {
    max-width: 600px;
  }
  .card {
    padding: 3rem;
  }
  .card__button {
    padding: 0.875rem 2.5rem;
  }
}
```

Typography and spacing increase. The container widens. Buttons receive more generous padding.

### Desktop (1024px and above)

```css
@media (min-width: 1024px) {
  .card-component {
    flex-direction: row;
    max-width: 920px;
  }
  .card {
    width: 33.333%;
    min-height: 500px;
  }
  .card__description {
    margin-bottom: 2.5rem;
  }
}
```

Cards switch to a **three-column row**. Each card is exactly one-third of the container width. A `min-height` ensures the cards match the reference design proportions. Rounded corners are handled by the container's `overflow: hidden`, which clips the outer edges naturally.

---

## Color Palette

| Color             | Hex Code   | Purpose                  |
| ----------------- | ---------- | ------------------------ |
| Page Background   | `#F2F2F2`  | Page background          |
| Sedans            | `#E38826`  | Sedan card background    |
| SUVs              | `#006970`  | SUV card background      |
| Luxury            | `#004241`  | Luxury card background   |
| Headings          | `#FFFFFF`  | Card titles              |
| Body Text         | `rgba(255, 255, 255, 0.75)` | Card descriptions |
| Button Background | `#F2F2F2`  | Default button fill      |
| Hover Border      | `#FFFFFF`  | Button border on hover   |

The card backgrounds progress from warm (orange) to cool (dark teal), creating a natural visual hierarchy. White text on these backgrounds provides **high contrast** and excellent readability. The semi-transparent body text (`0.75` opacity) creates a subtle visual distinction between headings and descriptions while maintaining readability.

---

## Typography

| Font                | Weight | Usage                  |
| ------------------- | ------ | ---------------------- |
| Big Shoulders Display | 700  | Card headings (uppercase) |
| Lexend Deca         | 400    | Body text and buttons  |

### Why Two Fonts?

**Big Shoulders Display** is a bold, condensed display face designed for headings. Its strong geometric forms give the card titles visual impact. **Lexend Deca** is a highly readable sans-serif optimized for body text. The contrast between the two fonts creates a clear **visual hierarchy**: headings demand attention, while descriptions invite reading.

### Responsive Sizing

```css
--fs-heading: clamp(1.75rem, 2.5vw + 0.5rem, 2.5rem);
--fs-body: 0.9375rem;
```

The heading uses `clamp()` to **fluidly scale** between 1.75rem and 2.5rem based on viewport width. The body text stays at a comfortable 15px (0.9375rem) for readability.

### Line Height

```css
.card__description {
  line-height: 1.7;
}
```

A generous line height of **1.7** improves readability on both small and large screens, especially for multi-sentence descriptions.

---

## Buttons

### Default Style

```css
.card__button {
  display: inline-block;
  background-color: var(--clr-button-bg);
  padding: 0.75rem 2rem;
  border: 2px solid transparent;
  border-radius: 9999px;
  cursor: pointer;
  font-family: var(--ff-body);
  font-size: 0.9375rem;
  align-self: flex-start;
  margin-top: auto;
  transition: background-color 0.3s ease, color 0.3s ease,
              border-color 0.3s ease, transform 0.2s ease;
}
```

- **Pill shape** — `border-radius: 9999px` creates fully rounded ends.
- **Large horizontal padding** — 2rem left and right provides a substantial tap target.
- **Border reserved for hover** — A transparent `2px` border prevents layout shift when the hover border appears.

### Hover Effect

```css
.card__button:hover {
  background-color: transparent;
  color: var(--clr-heading);
  border-color: var(--clr-heading);
}
```

On hover, the button's background becomes transparent, a white border appears, and the text turns white. The `0.3s ease` transition ensures the change feels smooth rather than abrupt.

### Focus State

```css
.card__button:focus-visible {
  outline: 2px solid var(--clr-heading);
  outline-offset: 3px;
}
```

`:focus-visible` shows the outline **only when the user navigates with a keyboard**, not when clicking with a mouse. This is the modern, accessible approach to focus indicators.

### Active State

```css
.card__button:active {
  transform: scale(0.97);
}
```

A subtle scale-down provides tactile feedback during click or tap interactions.

---

## CSS Variables

CSS Custom Properties (variables) centralize every design decision, making the stylesheet **easy to maintain and theme**.

```css
:root {
  /* Colors */
  --clr-background: #F2F2F2;
  --clr-sedans: #E38826;
  --clr-suvs: #006970;
  --clr-luxury: #004241;
  --clr-heading: #FFFFFF;
  --clr-body: rgba(255, 255, 255, 0.75);
  --clr-button-bg: #F2F2F2;

  /* Typography */
  --ff-heading: 'Big Shoulders Display', cursive;
  --ff-body: 'Lexend Deca', sans-serif;
  --fs-heading: clamp(1.75rem, 2.5vw + 0.5rem, 2.5rem);
  --fs-body: 0.9375rem;

  /* Border Radius */
  --radius-card: 0.75rem;
  --radius-button: 9999px;

  /* Spacing (8px system) */
  --space-4: 1rem;     /* 16px */
  --space-6: 1.5rem;   /* 24px */
  --space-8: 2rem;     /* 32px */
  --space-10: 2.5rem;  /* 40px */
  --space-12: 3rem;    /* 48px */

  /* Shadows */
  --shadow-card: 0 4px 8px rgba(0, 0, 0, 0.08);
}
```

### Benefits of CSS Variables

- **Single source of truth** — Change `--clr-sedans` and all instances update automatically.
- **Self-documenting** — `var(--ff-heading)` is more readable than repeating a font stack.
- **Scoped theming** — Variables can be overridden within specific scopes (e.g., a dark mode class).
- **Reduced repetition** — Common values like `2rem` are referenced by name (`--space-8`) rather than hard-coded.

---

## Accessibility

### Implemented Features

| Feature              | Implementation                                                           |
| -------------------- | ------------------------------------------------------------------------ |
| Semantic HTML        | `<main>`, `<article>`, `<h2>`, `<footer>` with proper landmarks          |
| Keyboard navigation  | Buttons are `<a>` elements, natively focusable and keyboard-operable     |
| Visible focus states | `:focus-visible` with high-contrast white outline                        |
| High color contrast  | White text on colored backgrounds exceeds WCAG AA contrast ratios        |
| Descriptive alt text | Each SVG icon has `alt="Sedan car icon"` etc.                            |
| Heading hierarchy    | Single `<h2>` per card, skipping `<h1>` for flexible document placement |
| Responsive typography| `clamp()` prevents text from being too small or too large                |

### Recommendations for Further Improvement

- Add `aria-label="Learn more about Sedans"` to buttons for more specific screen reader context.
- Consider adding `role="group"` or `aria-labelledby` on each card linking to its heading.
- Test with real screen readers (NVDA, VoiceOver) to validate the reading order.
- Add `prefers-reduced-motion` media query to disable transitions for vestibular motion disorders.

---

## Browser Compatibility

This project uses **widely supported HTML5 and CSS3 features** and works in all modern browsers:

| Browser    | Supported |
| ---------- | --------- |
| Chrome     | Yes       |
| Firefox    | Yes       |
| Edge       | Yes       |
| Safari     | Yes       |
| Opera      | Yes       |
| Internet Explorer | No  |

Internet Explorer is not supported because it lacks CSS Custom Properties and Flexbox `gap`. The project targets evergreen browsers that auto-update.

---

## Performance

The project is intentionally lightweight:

- **Zero JavaScript** — No JS files to download, parse, or execute.
- **Minimal HTTP requests** — One HTML file, one CSS file, three SVG icons, one Google Font stylesheet.
- **Optimized SVGs** — Icons are small, inline-readable SVGs that scale without quality loss.
- **Lightweight CSS** — Under 250 lines, no bloated framework classes.
- **Fast rendering** — Flexbox is highly performant, and no complex layout calculations are required.
- **No external dependencies** — No jQuery, Bootstrap, or utility libraries.

Total estimated page weight: **under 50 KB** (including fonts).

---

## Customization Guide

The CSS Variable system makes customization straightforward.

### Changing Card Colors

```css
:root {
  --clr-sedans: #FF5733;  /* Replace orange */
  --clr-suvs: #3357FF;    /* Replace teal */
  --clr-luxury: #33FF57;  /* Replace dark teal */
}
```

### Changing Typography

```css
:root {
  --ff-heading: 'Playfair Display', serif;
  --ff-body: 'Inter', sans-serif;
  --fs-heading: clamp(2rem, 3vw, 3rem);
  --fs-body: 1rem;
}
```

### Changing Border Radius

```css
:root {
  --radius-card: 1.5rem;   /* More rounded cards */
  --radius-button: 0.5rem; /* Square buttons */
}
```

### Changing Spacing

```css
:root {
  --space-8: 3rem;    /* Increase default card padding */
  --space-10: 3.5rem; /* Increase spacing below icons */
}
```

### Replacing Icons

Replace the SVG files in the `images/` directory and update the `src` attributes in `index.html`. Ensure new SVGs have the same `viewBox` dimensions or update the `width`/`height` in CSS.

### Changing Card Width

```css
@media (min-width: 1024px) {
  .card-component {
    max-width: 1100px; /* Wider layout */
  }
}
```

---

## Best Practices Demonstrated

- **Mobile-first development** — Default styles target small screens; media queries enhance progressively.
- **Semantic HTML** — Meaningful elements over generic `<div>` soup.
- **Responsive design** — A single component adapts seamlessly from 320px to 1440px+.
- **CSS custom properties** — Design tokens are centralized and reuseable.
- **Flexbox** — Modern, one-dimensional layout without floats or hacks.
- **Component-based architecture** — Self-contained cards with BEM naming.
- **Maintainable CSS** — Organized sections, meaningful comments, consistent naming.
- **Accessibility** — Focus states, alt text, keyboard support, semantic landmarks.
- **Separation of concerns** — Content (HTML) is separate from presentation (CSS).

---

## Challenges and Solutions

### Keeping Cards the Same Height

**Challenge:** Each card contains a different amount of description text. Without intervention, cards would have different heights, breaking the visual harmony.

**Solution:** The card container uses `display: flex` with the default `align-items: stretch`, which forces all flex items to match the tallest sibling's height. Inside each card, `flex-grow: 1` on the description paragraph fills the remaining space, pushing the button to the bottom.

```css
.card-component {
  display: flex; /* stretch by default */
}

.card {
  display: flex;
  flex-direction: column;
}

.card__description {
  flex-grow: 1;
}
```

### Aligning Buttons Consistently

**Challenge:** Without explicit positioning, buttons would float directly below their description text at varying positions within each card.

**Solution:** `margin-top: auto` on the button forces it to the bottom of its flex container. Combined with `flex-grow: 1` on the description, buttons always align perfectly regardless of description length.

### Switching from Stacked to Horizontal Layout

**Challenge:** The layout must be vertical on mobile and horizontal on desktop without duplicating HTML or using complex grid systems.

**Solution:** A single `min-width` media query changes the container's `flex-direction` from `column` to `row`. Flexbox handles the rest.

```css
.card-component {
  flex-direction: column;          /* mobile default */
}

@media (min-width: 1024px) {
  .card-component {
    flex-direction: row;           /* desktop */
  }
}
```

### Maintaining Rounded Corners Across Layouts

**Challenge:** On mobile, all four corners of the stacked cards should be rounded. On desktop, only the outer corners (left of first card, right of last card) should be rounded.

**Solution:** The container has `overflow: hidden` and `border-radius: 0.75rem`. Mobile stacking naturally rounds the top of the first card and bottom of the last. In the desktop row layout, `overflow: hidden` clips the inner corners where cards meet, leaving only the outer corners rounded—no additional code needed.

### Creating Reusable Styles

**Challenge:** Each card has a unique background color and button text color, but the structure is identical. Duplicating styles would violate DRY principles.

**Solution:** A base `.card` class handles shared styles (padding, flex behavior, icon spacing). Modifier classes (`.card--sedans`, `.card--suvs`, `.card--luxury`) apply only the specific background color. Button colors use descendant selectors (`.card--sedans .card__button`).

```css
.card {
  /* shared styles */
}

.card--sedans {
  background-color: var(--clr-sedans);
}

.card--sedans .card__button {
  color: var(--clr-sedans);
}
```

---

## Future Improvements

- **CSS animations** — Add fade-in or slide-up entrance animations when cards enter the viewport.
- **Dark mode** — Add a `prefers-color-scheme: dark` media query with a dark background and adjusted card colors.
- **CSS Grid version** — Re-implement the layout with CSS Grid for comparison and learning.
- **Theme customization** — Add a theme picker using CSS Variable scoping.
- **Additional vehicle categories** — Extend the component with more card types.
- **SCSS refactor** — Convert to SCSS for nested selectors, mixins, and partials.
- **Design token system** — Extract variables into a formal design tokens file.
- **Reusable card component library** — Generalize the pattern into a reusable `<card>` component for other projects.

---

## Lessons Learned

- **Mobile-first simplifies responsive design.** Writing mobile styles first forces you to think about content hierarchy and prevents unnecessary overrides.
- **Flexbox is powerful for component layouts.** Vertical centering, equal-height columns, and bottom-aligned buttons are trivial with Flexbox.
- **CSS Custom Properties make theming effortless.** Centralizing design tokens in variables eliminates magic numbers and makes global changes safe and fast.
- **`clamp()` is the best tool for responsive typography.** It provides fluid scaling without media query breakpoints.
- **Semantic HTML is not optional.** Proper element choices improve accessibility, SEO, and code readability.
- **Component thinking scales.** Treating each card as an independent component with BEM naming makes the code predictable and reusable.
- **Accessibility is a design concern, not an afterthought.** Focus states, alt text, and proper headings should be planned from the start.
- **Less is more.** The project achieves its goals with zero JavaScript and minimal CSS. Adding frameworks would only increase complexity without benefit.

---

## Conclusion

The **Three-Column Preview Card Component** is an excellent beginner-to-intermediate exercise in modern HTML and CSS development. It reinforces fundamental concepts—semantic markup, responsive design, Flexbox layout, CSS variables, and accessibility—within a small, self-contained project.

Despite its simplicity, this component touches on nearly every important front-end discipline: visual design, layout engineering, accessibility, performance, and maintainable code architecture. It demonstrates that **modern CSS is powerful enough to create polished, production-quality components without JavaScript or frameworks**.

For developers looking to solidify their understanding of responsive design and CSS best practices, this project provides a clean, practical reference they can study, customize, and extend.

---