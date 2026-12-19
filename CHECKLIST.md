# Task 5 Audit Checklist

## A. Before audit
- [ ] Publish Task 1 portfolio so it has a live URL.
- [ ] Open the live URL in Google Chrome.
- [ ] Press F12 to open DevTools.
- [ ] Open the Lighthouse tab.
- [ ] Choose **Mobile**.
- [ ] Select Performance, Accessibility, Best Practices and SEO.
- [ ] Click **Analyze page load** / **Generate report**.
- [ ] Save a screenshot showing the four actual scores.
- [ ] Record at least six real issues from Lighthouse and/or WAVE.

## B. Fix your portfolio
- [ ] Resize images to the display size needed.
- [ ] Compress large images; consider WebP.
- [ ] Add correct `width` and `height` attributes to images.
- [ ] Add `loading="lazy"` to below-the-fold images (not necessarily the main hero image).
- [ ] Improve text/background contrast where flagged.
- [ ] Add a meaningful page `<title>`.
- [ ] Add a concise `<meta name="description">`.
- [ ] Add useful `alt` text to informative images; use empty alt for decorative images.
- [ ] Ensure form controls have labels, and links/buttons have meaningful names.

## C. After audit
- [ ] Re-run Lighthouse on the same live URL.
- [ ] Keep the setting on **Mobile**.
- [ ] Save a screenshot of the new scores.
- [ ] Compare before and after scores.
- [ ] Test keyboard navigation with Tab, Shift+Tab, Enter and Space.
- [ ] Run the live portfolio through WAVE: https://wave.webaim.org/
- [ ] Record actual WAVE errors, contrast errors and alerts.
- [ ] Explain at least six actual issues and their fixes.
- [ ] Mention anything that remains unresolved.

## D. Submit
- [ ] Add the report to a public GitHub repository README, OR
- [ ] Put the report and screenshots in Google Docs.
- [ ] If using Google Docs, set General access to **Anyone with the link** and role to **Viewer**.
- [ ] Include the Task 1 GitHub repository and live portfolio links.
