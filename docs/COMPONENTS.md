# Public Components

Below are the user-visible components present in `doc1.html`. Each section includes a brief description and usage example.

## Heading block (`<h1>`–`<h6>`) 
Use semantic headings to structure content. Lower numbers indicate higher importance.

```html
<h1>Heading 1</h1>
<h2>Heading 2</h2>
<h3>Heading 3</h3>
<h4>Heading 4</h4>
<h5>Heading 5</h5>
<h6>Heading 6</h6>
```

- Usage: Use a single `<h1>` per page. Nest headings in order without skipping levels where possible.

## Text styling
Inline text emphasis and decoration.

```html
This is <b>bold</b>, this is <i>italic</i>, and this is <u>underlined</u>.
<strike>Deprecated strike-through</strike>
```

- Notes: Prefer CSS (`font-weight`, `font-style`, `text-decoration`) over presentational tags in production.

## Font declaration (deprecated)
The page demonstrates `<font color="..." face="...">` which is deprecated.

```html
<font color="blue" face="Times New Roman">Example text</font>
```

- Recommendation: Use CSS instead:

```html
<span style="color: blue; font-family: 'Times New Roman', serif;">Example text</span>
```

## Layout block (`<div>`, `<p>`, `<span>`)
Structural grouping for content.

```html
<div>
  <p>This is a paragraph. <span>Inline subsection</span></p>
  <p>This is another paragraph.</p>
</div>
```

- Usage: Use `<div>` for block-level grouping, `<p>` for paragraphs, `<span>` for inline grouping.

## Link (`<a>`) 
External link opening in a new tab.

```html
<a href="https://www.youtube.com/" target="_blank">Click Here</a>
```

- Accessibility: Include descriptive link text. Consider `rel="noopener noreferrer"` when using `target="_blank"`.

## Image (`<img>`) 
Displays an image with dimensions and alternate text.

```html
<img src="sheldon365.jpg" align="right" width="200" height="200" alt="sheldon">
```

- Usage: Replace `src` with a valid path. Provide meaningful `alt` text. Avoid `align`; prefer CSS (e.g., `float: right;`).

## Horizontal rule (`<hr>`) 
Visible separator line.

```html
<hr color="cyan" size="20" width="850">
```

- Recommendation: Use CSS to control color, thickness, and width for modern layouts.