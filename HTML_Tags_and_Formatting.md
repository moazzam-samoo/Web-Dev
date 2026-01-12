# Important HTML Tags and Formatting Elements

This document lists the most important and commonly used HTML tags, along with HTML formatting elements, their usage, and examples.

## Important HTML Tags

HTML (HyperText Markup Language) uses tags to structure web pages. Below is a list of essential tags categorized by their purpose.

### Document Structure
- `<html>`: Defines the root of an HTML document.
- `<head>`: Contains meta-information about the document, such as title, styles, and scripts.
- `<body>`: Contains the visible content of the web page.
- `<title>`: Sets the title of the document, displayed in the browser tab.
- `<meta>`: Provides metadata about the document, like charset, description, or viewport settings.
- `<link>`: Links external resources, such as CSS stylesheets.
- `<script>`: Embeds or references JavaScript code.

### Headings
- `<h1>` to `<h6>`: Define headings, with `<h1>` being the most important and `<h6>` the least.

### Text Content
- `<p>`: Defines a paragraph.
- `<br>`: Inserts a line break.
- `<hr>`: Creates a horizontal rule (line) to separate content.

### Links and Images
- `<a>`: Creates hyperlinks to other pages or resources.
- `<img>`: Embeds images.

### Lists
- `<ul>`: Defines an unordered (bulleted) list.
- `<ol>`: Defines an ordered (numbered) list.
- `<li>`: Defines a list item.

### Tables
- `<table>`: Defines a table.
- `<tr>`: Defines a table row.
- `<td>`: Defines a table cell (data).
- `<th>`: Defines a table header cell.

### Forms
- `<form>`: Defines an HTML form for user input.
- `<input>`: Defines an input field (text, password, checkbox, etc.).
- `<textarea>`: Defines a multi-line text input.
- `<select>`: Defines a drop-down list.
- `<option>`: Defines an option in a select list.
- `<button>`: Defines a clickable button.

### Divisions and Semantics
- `<div>`: Defines a division or section in the document (block-level).
- `<span>`: Defines a section in the document (inline).
- `<header>`: Defines a header section.
- `<nav>`: Defines navigation links.
- `<main>`: Defines the main content.
- `<section>`: Defines a section in the document.
- `<article>`: Defines an article.
- `<aside>`: Defines content aside from the main content.
- `<footer>`: Defines a footer section.

### Other Common Tags
- `<strong>`: Defines important text (bold).
- `<em>`: Defines emphasized text (italic).
- `<blockquote>`: Defines a block quotation.
- `<code>`: Defines inline code.
- `<pre>`: Defines preformatted text.

## HTML Formatting Elements

Formatting elements are used to style text without using CSS. They are mostly inline elements. Below is a list with usage and examples.

### Bold and Strong
- `<b>`: Makes text bold. Usage: For stylistic bold text.
  Example: `<p>This is <b>bold</b> text.</p>`
- `<strong>`: Makes text bold and indicates importance. Usage: For important text.
  Example: `<p>This is <strong>important</strong> text.</p>`

### Italic and Emphasis
- `<i>`: Makes text italic. Usage: For stylistic italic text.
  Example: `<p>This is <i>italic</i> text.</p>`
- `<em>`: Makes text italic and indicates emphasis. Usage: For emphasized text.
  Example: `<p>This is <em>emphasized</em> text.</p>`

### Underline
- `<u>`: Underlines text. Usage: For underlined text (though not recommended for links).
  Example: `<p>This is <u>underlined</u> text.</p>`

### Strikethrough and Deletion
- `<s>`: Strikes through text. Usage: For text that is no longer accurate.
  Example: `<p>This is <s>strikethrough</s> text.</p>`
- `<del>`: Indicates deleted text. Usage: For text that has been removed.
  Example: `<p>This is <del>deleted</del> text.</p>`

### Insertion
- `<ins>`: Indicates inserted text. Usage: For text that has been added.
  Example: `<p>This is <ins>inserted</ins> text.</p>`

### Highlighting
- `<mark>`: Highlights text. Usage: For highlighted or marked text.
  Example: `<p>This is <mark>highlighted</mark> text.</p>`

### Superscript and Subscript
- `<sup>`: Defines superscript text. Usage: For footnotes or exponents.
  Example: `<p>E = mc<sup>2</sup></p>`
- `<sub>`: Defines subscript text. Usage: For chemical formulas or indices.
  Example: `<p>H<sub>2</sub>O</p>`

### Small Text
- `<small>`: Defines smaller text. Usage: For fine print or side comments.
  Example: `<p>This is <small>small</small> text.</p>`

### Code and Preformatted
- `<code>`: Defines inline code. Usage: For code snippets within text.
  Example: `<p>Use the <code>console.log()</code> function.</p>`
- `<pre>`: Defines preformatted text. Usage: For preserving whitespace and formatting.
  Example: 
  ```
  <pre>
  This is
  preformatted
  text.
  </pre>
  ```

### Quotations
- `<q>`: Defines a short inline quotation. Usage: For short quotes.
  Example: `<p>As Shakespeare said, <q>To be or not to be</q>.</p>`
- `<blockquote>`: Defines a block quotation. Usage: For longer quotes.
  Example: 
  ```
  <blockquote>
  This is a long quotation that spans multiple lines.
  </blockquote>
  ```

### Abbreviations and Citations
- `<abbr>`: Defines an abbreviation. Usage: For abbreviations with optional title.
  Example: `<p><abbr title="HyperText Markup Language">HTML</abbr> is great.</p>`
- `<cite>`: Defines a citation. Usage: For referencing a creative work.
  Example: `<p><cite>The Great Gatsby</cite> is a classic novel.</p>`

### Time
- `<time>`: Defines a date/time. Usage: For machine-readable dates.
  Example: `<p>The event is on <time datetime="2023-12-25">Christmas Day</time>.</p>`

### Keyboard Input
- `<kbd>`: Defines keyboard input. Usage: For representing user input.
  Example: `<p>Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to copy.</p>`

### Sample Output
- `<samp>`: Defines sample output from a computer program. Usage: For program output.
  Example: `<p>The output is <samp>Hello World</samp>.</p>`

### Variables
- `<var>`: Defines a variable. Usage: For mathematical or programming variables.
  Example: `<p>The formula is <var>x</var> + <var>y</var>.</p>`

### Bidirectional Text
- `<bdi>`: Isolates text for bidirectional formatting. Usage: For text with unknown direction.
  Example: `<p>User name: <bdi>اسم</bdi></p>`
- `<bdo>`: Overrides text direction. Usage: To force text direction.
  Example: `<p><bdo dir="rtl">This text is right-to-left.</bdo></p>`

### Ruby Annotations (for East Asian typography)
- `<ruby>`: Defines ruby annotations. Usage: For pronunciation guides.
  Example: `<ruby>漢 <rt>Kan</rt> 字 <rt>Ji</rt></ruby>`

Note: Some formatting elements like `<b>`, `<i>`, `<u>`, `<s>` are presentational and it's better to use CSS for styling. Semantic elements like `<strong>`, `<em>` are preferred for accessibility.</content>
<parameter name="filePath">c:\Users\Moazzam Samoo\Desktop\Web (Pratical)\HTML_Tags_and_Formatting.md