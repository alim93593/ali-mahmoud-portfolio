# Ali Mahmoud, Flutter Developer: portfolio

Live site: https://alim93593.github.io/ali-mahmoud-portfolio/

A plain static site. There is no build step and no framework: open `index.html` in a browser to preview it, or edit it directly.

## Files

- `index.html`: the whole page (HTML, CSS and JavaScript). Text is written twice, in `data-en` and `data-ar` attributes, for the English and Arabic toggle.
- `assets/`: icons, `og-image.jpg` (link preview), the CV PDF, `fonts/` (self-hosted Cairo and Space Grotesk) and `projects/` (project card and slideshow images).
- `Ali Mahmoud - Flutter Developer.docx` and `.pdf`: the CV. The PDF in `assets/` is the copy the site links to. Keep all three in sync when the CV changes.
- `robots.txt` and `sitemap.xml`.

## Updating

- To add a project, copy an `<article class="project">` card in `index.html` and add its slides to the `showcases` object in the script at the bottom.
- Do not add screenshots that show customer or player names, phone numbers or emails.
- Project images are WebP, about 1000 px wide for cards, kept near 100 KB or less.
