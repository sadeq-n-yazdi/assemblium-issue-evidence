# issue-ext-font-face

Test pages for an Assemblium problem: `@font-face` rules in a linked stylesheet are not loaded,
and relative font URLs are resolved against the page and not against the stylesheet.

Files:

- `site/sub/page.html` links `/assets/site.css`.
- `site/assets/site.css` has `@font-face` with `src: url(demo.ttf)`.
- `demo.ttf` is not in this repository. Copy any TrueType font to `site/assets/demo.ttf`
  (I used DejaVuSerif.ttf from the dejavu fonts package).

Run: `cd site && python3 -m http.server 8000 --bind 127.0.0.1`, then open
`http://127.0.0.1:8000/sub/page.html`.

Image: `comparison.png` (Assemblium without the fix, with the fix, and Chrome 159).
