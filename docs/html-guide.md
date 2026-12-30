HTML Complete Guide

A comprehensive beginner-to-advanced guide to HTML5.

1. What is HTML?

HTML stands for HyperText Markup Language.

It is used to create the structure of web pages. HTML defines headings, paragraphs, images, links, tables, forms and other web content.

2. Basic HTML Document

Every HTML5 document should have a standard structure.

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Website</title>
</head>
<body>
    <h1>Hello World!</h1>
    <p>Welcome to my website.</p>
</body>
</html>

3. HTML Headings

HTML provides six heading levels.

<h1>Main Heading</h1>
<h2>Sub Heading</h2>
<h3>Heading Three</h3>
<h4>Heading Four</h4>
<h5>Heading Five</h5>
<h6>Heading Six</h6>

4. Paragraphs and Text Formatting

<p>This is a paragraph.</p>
<strong>Important text</strong>
<em>Emphasized text</em>
<mark>Highlighted text</mark>
<del>Deleted text</del>
<sub>Subscript</sub>
<sup>Superscript</sup>

5. HTML Links

<a href="https://github.com">
    Visit GitHub
</a>

Open an external link in a new tab:

<a href="https://github.com" target="_blank" rel="noopener noreferrer">
    Visit GitHub
</a>

6. HTML Images

<img
    src="images/photo.jpg"
    alt="A descriptive image"
    width="300"
>

Always provide meaningful alternative text.

7. HTML Lists

Unordered List

<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>

Ordered List

<ol>
    <li>Learn HTML</li>
    <li>Learn CSS</li>
    <li>Learn JavaScript</li>
</ol>

8. HTML Tables

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Technology</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Alex</td>
            <td>HTML</td>
        </tr>
        <tr>
            <td>Sam</td>
            <td>CSS</td>
        </tr>
    </tbody>
</table>

9. HTML Forms

<form action="/submit" method="post">
    <label for="name">Your Name:</label>

    <input
        type="text"
        id="name"
        name="name"
        required
    >

    <button type="submit">Submit</button>
</form>

Note: A real form needs a suitable server endpoint to process submissions.

10. Semantic HTML5

Semantic elements describe the meaning and structure of content.

Common elements:

- header
- nav
- main
- section
- article
- aside
- footer

Example:

<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main>
    <section>
        <h2>Welcome</h2>
        <p>Explore our website.</p>
    </section>
</main>

<footer>
    <p>Copyright 2026</p>
</footer>

11. HTML Multimedia

Audio

<audio controls>
    <source src="audio.mp3" type="audio/mpeg">
    Your browser does not support audio.
</audio>

Video

<video controls width="500">
    <source src="video.mp4" type="video/mp4">
    Your browser does not support video.
</video>

12. HTML Best Practices

1. Always declare the HTML5 doctype.
2. Set the document language.
3. Use semantic HTML elements.
4. Keep code properly indented.
5. Add descriptive image alt text.
6. Use unique IDs.
7. Associate form labels with inputs.
8. Maintain a logical heading hierarchy.
9. Use accessible link text.
10. Validate your HTML code.

13. Useful Resources

- MDN HTML: https://developer.mozilla.org/en-US/docs/Web/HTML
- HTML Living Standard: https://html.spec.whatwg.org/
- W3Schools: https://www.w3schools.com/html/

---

Web Development Toolkit

Learn • Build • Practice • Improve
