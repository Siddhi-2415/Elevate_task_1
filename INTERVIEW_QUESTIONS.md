# Task 1 — Interview Questions & Answers

Below are concise, interview-ready answers to all 10 questions listed in the Task 1 PDF.

---

### 1. What is semantic HTML?
Semantic HTML uses tags that clearly describe the **meaning and role** of the content to both the browser and developers (for example: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`), rather than generic containers like `<div>` or `<span>`. It improves accessibility (screen readers), SEO, and code readability.

---

### 2. How does CSS Flexbox differ from Grid?
- **CSS Flexbox** is **one-dimensional**: it lays out items in a single direction at a time—either a row or a column (great for navbars, button groups, and aligning items inside a card).
- **CSS Grid** is **two-dimensional**: it handles both rows and columns simultaneously (great for overall page layouts, multi-column card grids, and complex alignments).

---

### 3. What are media queries?
Media queries (`@media`) are CSS rules that apply styles conditionally based on device or viewport characteristics such as screen width, height, orientation, or user preferences (e.g., `@media (max-width: 680px) { ... }`). They are the core mechanism behind responsive web design.

---

### 4. How do you make a website responsive?
- Include `<meta name="viewport" content="width=device-width, initial-scale=1.0" />` in `<head>`.
- Use fluid/relative units (`%`, `rem`, `em`, `vw`, `fr`, `clamp()`, `min()`).
- Build flexible layouts with **Flexbox** and **CSS Grid**.
- Apply **media queries** at appropriate breakpoints to reflow columns, adjust spacing, and collapse navigation on smaller screens.
- Make media responsive (e.g., `max-width: 100%; height: auto;`).

---

### 5. Explain the box model.
Every HTML element is rendered as a rectangular box composed of four layers from inside out:
1. **Content**: The text, image, or child content (`width` / `height`).
2. **Padding**: Transparent space between the content and the border.
3. **Border**: The line wrapping the padding and content.
4. **Margin**: Transparent outer space separating the element from neighboring elements.

*(Using `box-sizing: border-box;` makes `width` and `height` include padding and border, which simplifies layout sizing.)*

---

### 6. What is the difference between classes and IDs in CSS?
- **Class (`.classname`)**: Reusable across multiple elements on a page; one element can have multiple classes. Has lower CSS specificity (`0,1,0`).
- **ID (`#idname`)**: Must be unique to a single element per HTML document. Has higher specificity (`1,0,0`) and is also used as a fragment anchor (`#section-id`) or JavaScript/label hook.

---

### 7. How can you optimize CSS for performance?
- Minify CSS files for production and enable compression (gzip/Brotli).
- Remove unused CSS rules and avoid overly deep/complex descendant selectors.
- Avoid `@import` chains inside CSS (prefer `<link>` in HTML).
- Prefer GPU-friendly properties (`transform`, `opacity`) for animations instead of layout-triggering properties (`width`, `top`, `left`).
- Reuse shared utility/component styles and CSS variables to reduce duplication.

---

### 8. What is the difference between relative and absolute positioning?
- **`position: relative`**: Keeps the element in the normal document flow, and offsets (`top`, `right`, `bottom`, `left`) shift it relative to its own original position. It also creates a positioning context for `absolute` children.
- **`position: absolute`**: Removes the element from the normal document flow (other elements ignore its space) and positions it relative to its nearest positioned ancestor (any ancestor with `position` other than `static`), or the initial containing block if none exists.

---

### 9. How does the `z-index` property work?
`z-index` controls the **stacking order** (front-to-back along the z-axis) of positioned elements (`relative`, `absolute`, `fixed`, `sticky`) or flex/grid items. Higher `z-index` values appear in front of lower ones within the same **stacking context**.

---

### 10. What is the difference between padding and margin?
- **Padding** is the space **inside** an element's border (between content and border). It shares the element's background and is included in the clickable area.
- **Margin** is the space **outside** an element's border (between the element and adjacent elements). It is always transparent, does not collapse into the element's background, and vertical margins between adjacent block elements can collapse.
