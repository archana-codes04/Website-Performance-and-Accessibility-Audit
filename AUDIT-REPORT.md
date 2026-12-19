# Website Performance and Accessibility Audit — Task 5

## 1. Project details

- **Student name:** [Your name]
- **Portfolio repository:** [Paste your Task 1 GitHub repository URL]
- **Live portfolio URL:** [Paste your published portfolio URL]
- **Audit date:** [Date]
- **Browser/device setting:** Google Chrome Lighthouse — Mobile
- **Auditor:** [Your name]

## 2. Lighthouse results — before fixes

I ran Lighthouse on my live Task 1 portfolio using the **Mobile** setting.

| Category | Before score | Screenshot filename |
|---|---:|---|
| Performance | [actual score]/100 | `before-lighthouse.png` |
| Accessibility | [actual score]/100 | `before-lighthouse.png` |
| Best Practices | [actual score]/100 | `before-lighthouse.png` |
| SEO | [actual score]/100 | `before-lighthouse.png` |

**Before screenshot:** [Insert or link your actual Lighthouse screenshot here.]

## 3. Issues found

Write at least six issues that Lighthouse or WAVE actually reported. Replace the examples below with your own findings.

| No. | Actual issue found | What it means in my own words | How I fixed it |
|---:|---|---|---|
| 1 | [Issue from report] | [Explain simply] | [Your fix, or Not fixed] |
| 2 | [Issue from report] | [Explain simply] | [Your fix, or Not fixed] |
| 3 | [Issue from report] | [Explain simply] | [Your fix, or Not fixed] |
| 4 | [Issue from report] | [Explain simply] | [Your fix, or Not fixed] |
| 5 | [Issue from report] | [Explain simply] | [Your fix, or Not fixed] |
| 6 | [Issue from report] | [Explain simply] | [Your fix, or Not fixed] |

Possible areas to check (only report them if they really apply):
- Images are larger than needed or use an inefficient format.
- Images do not have explicit `width` and `height`.
- Off-screen images are not lazy-loaded.
- Text and background colours have insufficient contrast.
- The page is missing a useful title or meta description.
- Links or buttons do not have clear accessible names.
- Form fields do not have associated labels.
- Heading levels are skipped or used in an unclear order.

## 4. Fixes applied

Describe the changes you actually made to your Task 1 portfolio.

### Image optimisation
- Original image(s): [Describe]
- Changes made: [Resized/compressed/converted to WebP, if done]
- Result: [Describe]

### Image dimensions and lazy loading
Example of what I changed:
```html
<img src="images/project.webp"
     alt="Screenshot of my project"
     width="640"
     height="400"
     loading="lazy">
```
Explain where you applied this: [Your explanation]

### Contrast and accessibility
- Colour or contrast change: [Describe]
- Labels / accessible names / heading changes: [Describe]
- Keyboard navigation changes: [Describe]

### SEO metadata
Example (customise the title and description for your own portfolio):
```html
<title>Your Name | Student Portfolio</title>
<meta name="description" content="A short, accurate description of your portfolio and projects.">
```

## 5. Lighthouse results — after fixes

Run Lighthouse again using the **same Mobile setting**.

| Category | Before | After | Difference |
|---|---:|---:|---:|
| Performance | [score] | [score] | [after minus before] |
| Accessibility | [score] | [score] | [after minus before] |
| Best Practices | [score] | [score] | [after minus before] |
| SEO | [score] | [score] | [after minus before] |

**After screenshot:** [Insert or link your actual Lighthouse screenshot here.]

## 6. Keyboard navigation test

- [ ] I can move through interactive items using Tab.
- [ ] I can see which item currently has keyboard focus.
- [ ] I can activate links and buttons using the keyboard (Enter/Space as appropriate).
- [ ] The focus order is logical.
- [ ] I can use the page without relying only on a mouse.

**What I observed:** [Write your actual test result.]

## 7. WAVE accessibility test

- **Website tested:** [Live portfolio URL]
- **Date tested:** [Date]
- **Errors:** [Actual number]
- **Contrast errors:** [Actual number]
- **Alerts:** [Actual number]
- **Main findings and changes:** [Explain]

**WAVE screenshot:** [Insert or link your actual WAVE screenshot here.]

## 8. Remaining issues and limitations

[Be honest. List anything you could not fix and why. If there are no known remaining issues, say what you tested to reach that conclusion.]

## 9. Conclusion

[Write 3–5 sentences describing what you learned, what improved, and what you would improve next.]

## 10. Submission links

- **GitHub repository:** [Paste public repository URL]
- **Live portfolio:** [Paste live portfolio URL]
- **Google Docs report (if using Docs):** [Paste view-only share link]

---
*All scores, findings and screenshots in this report must come from my own website and actual tests.*
