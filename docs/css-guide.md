CSS Complete Guide

A comprehensive beginner-to-advanced guide to CSS3.

1. What is CSS?

CSS stands for Cascading Style Sheets.

CSS is used to style and design HTML documents. It controls colors, fonts, layouts, spacing, animations, responsiveness and visual appearance.

2. Ways to Add CSS

There are three main ways to add CSS.

Inline CSS

<p style="color: blue;">Hello World</p>

Internal CSS

<style>
  p {
    color: blue;
    font-size: 18px;
  }
</style>

External CSS

HTML:

<link rel="stylesheet" href="style.css">

CSS:

p {
  color: blue;
  font-size: 18px;
}

External CSS is generally recommended for maintainable projects.

3. CSS Syntax

selector {
    property: value;
}

Example:

h1 {
    color: purple;
    font-size: 36px;
    text-align: center;
}

4. CSS Selectors

Element Selector

p {
    color: black;
}

Class Selector

.card {
    background-color: white;
}

ID Selector

#header {
    background-color: navy;
}

Universal Selector

* {
    box-sizing: border-box;
}

Group Selector

h1, h2, h3 {
    font-family: Arial, sans-serif;
}

Descendant Selector

.container p {
    color: gray;
}

5. Colors and Backgrounds

.box {
    color: #ffffff;
    background-color: #2563eb;
    background-image: linear-gradient(
        135deg,
        #2563eb,
        #9333ea
    );
}

CSS supports:

- Named Colors
- HEX Colors
- RGB
- RGBA
- HSL
- HSLA
- Gradients

6. CSS Typography

.text {
    font-family: Arial, sans-serif;
    font-size: 18px;
    font-weight: 600;
    font-style: normal;
    line-height: 1.6;
    letter-spacing: 1px;
    text-align: center;
    text-transform: uppercase;
    text-decoration: none;
}

7. CSS Box Model

Every element is represented by four main layers:

1. Content
2. Padding
3. Border
4. Margin

Example:

.box {
    width: 300px;
    padding: 20px;
    border: 2px solid black;
    margin: 20px;
    box-sizing: border-box;
}

Using "box-sizing: border-box" makes width and height calculations easier.

8. CSS Display Properties

.block {
    display: block;
}

.inline {
    display: inline;
}

.inline-block {
    display: inline-block;
}

.hidden {
    display: none;
}

.flex {
    display: flex;
}

.grid {
    display: grid;
}

9. CSS Positioning

CSS provides several positioning methods.

.static {
    position: static;
}

.relative {
    position: relative;
}

.absolute {
    position: absolute;
}

.fixed {
    position: fixed;
}

.sticky {
    position: sticky;
    top: 0;
}

10. CSS Flexbox

Flexbox is used to create flexible one-dimensional layouts.

.container {
    display: flex;
    flex-direction: row;
    justify-content: center;
    align-items: center;
    flex-wrap: wrap;
    gap: 20px;
}

Useful Flexbox properties:

- flex-direction
- justify-content
- align-items
- align-content
- flex-wrap
- flex-grow
- flex-shrink
- flex-basis
- gap

11. CSS Grid

CSS Grid is a powerful two-dimensional layout system.

.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

Responsive Grid:

.container {
    display: grid;
    grid-template-columns:
        repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}

12. CSS Borders and Shadows

.card {
    border: 1px solid #dddddd;
    border-radius: 12px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

13. CSS Transitions

Transitions create smooth changes between CSS property values.

.button {
    background-color: blue;
    color: white;
    transition: background-color 0.3s ease;
}

.button:hover {
    background-color: purple;
}

14. CSS Animations

@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(20px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.box {
    animation: fadeIn 1s ease-in-out;
}

15. CSS Responsive Design

Media queries allow layouts to adapt to different screen sizes.

.container {
    width: 90%;
    margin: auto;
}

@media (max-width: 768px) {
    .container {
        width: 95%;
    }
}

@media (max-width: 480px) {
    h1 {
        font-size: 24px;
    }
}

Use flexible layouts and responsive images for better mobile experiences.

16. CSS Variables

CSS custom properties make styles easier to maintain.

:root {
    --primary-color: #2563eb;
    --text-color: #222222;
    --spacing: 16px;
}

.button {
    background-color: var(--primary-color);
    padding: var(--spacing);
    color: white;
}

17. CSS Pseudo-Classes

button:hover {
    background-color: blue;
}

input:focus {
    outline: 2px solid blue;
}

li:first-child {
    font-weight: bold;
}

li:last-child {
    color: red;
}

18. CSS Pseudo-Elements

.title::before {
    content: "★ ";
}

.title::after {
    content: " ★";
}

p::first-letter {
    font-size: 30px;
}

19. CSS Best Practices

1. Use external stylesheets.
2. Prefer reusable CSS classes.
3. Use meaningful class names.
4. Avoid unnecessary specificity.
5. Use CSS variables for repeated values.
6. Build responsive layouts.
7. Use Flexbox and Grid appropriately.
8. Maintain consistent spacing.
9. Respect reduced-motion preferences.
10. Test designs across browsers and devices.
11. Maintain accessible color contrast.
12. Organize styles into logical sections.

20. Useful CSS Resources

- MDN CSS: https://developer.mozilla.org/en-US/docs/Web/CSS
- CSS Tricks: https://css-tricks.com/
- W3Schools CSS: https://www.w3schools.com/css/
- Flexbox Guide: https://css-tricks.com/snippets/css/a-guide-to-flexbox/
- Grid Guide: https://css-tricks.com/snippets/css/complete-guide-grid/

---

Web Development Toolkit

Learn • Build • Practice • Improve
