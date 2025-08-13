# Usage

## View locally
Open the HTML file directly in your browser:

```bash
# On Linux
xdg-open doc1.html

# On macOS
open doc1.html

# On Windows (PowerShell)
start doc1.html
```

Or serve a local static site and browse to it:

```bash
# From the repository root
python3 -m http.server 8080
# Then open http://localhost:8080/doc1.html
```

## Customize the page

### Change headings and text
Edit the content between the tags in `doc1.html`.

### Replace the image
- Put your image in the repository (e.g., `assets/photo.jpg`).
- Update the `src` attribute:

```html
<img src="assets/photo.jpg" width="200" height="200" alt="A description of the photo">
```

### Add styles (recommended)
Create `styles.css` and link it in the `<head>`:

```html
<link rel="stylesheet" href="styles.css">
```

Example CSS:

```css
body { background: #e6ffe6; }
h1 { color: #134e4a; }
img.right { float: right; border-radius: 8px; }
```

### Add JavaScript (optional)
Create `script.js` and include it before `</body>`:

```html
<script src="script.js"></script>
```

Example script:

```js
document.addEventListener('DOMContentLoaded', () => {
  console.log('Page loaded');
});
```