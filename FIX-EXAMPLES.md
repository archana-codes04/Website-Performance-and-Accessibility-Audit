# Common Fix Examples

Use only the examples that match issues found on your own website.

## 1. Image dimensions and lazy loading
```html
<img
  src="images/project-preview.webp"
  alt="Preview of my weather dashboard project"
  width="640"
  height="400"
  loading="lazy">
```
Use meaningful alt text for informative images. For purely decorative images, use `alt=""`. Consider not lazy-loading a large image that is immediately visible at the top of the page.

## 2. Page title and meta description
Place these inside the `<head>` element and customise the text:
```html
<title>Your Name | Portfolio</title>
<meta name="description" content="Student portfolio featuring web development projects, skills and contact information.">
```

## 3. Image format and compression
- Keep an original copy of each image before editing.
- Resize images to a sensible display resolution.
- Export photographs as compressed WebP where practical.
- Update the image `src` to the new file path.
- Check that the image still looks clear on desktop and mobile.

## 4. Visible keyboard focus
```css
a:focus-visible,
button:focus-visible,
input:focus-visible,
select:focus-visible,
textarea:focus-visible {
  outline: 3px solid #2457c5;
  outline-offset: 3px;
}
```

## 5. Readable contrast
Choose text and background colours with sufficient contrast. Re-test the changed page with Lighthouse and WAVE. Do not assume a colour pair passes without checking it.

## 6. Form labels
```html
<label for="email">Email address</label>
<input id="email" name="email" type="email" autocomplete="email">
```

## 7. Semantic page structure
Use a clear heading hierarchy and semantic elements where appropriate:
```html
<header>...</header>
<nav aria-label="Main navigation">...</nav>
<main>
  <h1>Page heading</h1>
  <section aria-labelledby="projects-heading">
    <h2 id="projects-heading">Projects</h2>
  </section>
</main>
<footer>...</footer>
```

Remember: these are examples, not claims that your portfolio has these exact problems. Verify each change with your own audit.
