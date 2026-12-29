# assemblium-issue-evidence

Screenshots and small test pages for bug reports on
https://github.com/abedelez/assemblium

Each folder holds the images of one report and the HTML files that make them.

| Folder | Report |
|---|---|
| issue-5-svg-css | Inline SVG: CSS fill and stroke rules are ignored |
| issue-2-persian | Persian text: letter joining, ZWNJ, digits, direction |
| pr-persian-shaping | Before and after screenshots for the Persian shaping fix |

Each image compares Assemblium 0.10.1 with Google Chrome 159 on Ubuntu 26.04.
The test pages hold no personal data.

- rtl-direction: before and after screenshots for the dir / direction / text-align change

- issue-rtl-columns: grid and flex row order in an RTL page

- pr-rtl-columns: before and after screenshots for the RTL grid and flex row order fix

- issue-rtl-blocks: fixed-width block position in an RTL page

- pr-rtl-blocks: before and after screenshots for the RTL fixed-width block fix

- issue-grid-tracks, pr-grid-tracks: grid track sizes (fr and fixed tracks)

- pr-svg-css-paint: SVG fill/stroke from style rules (issue 5)

- issue-animation: CSS, SMIL and Web Animations on SVG and HTML

- issue-fontface: @font-face applies one font to all text

- pr-font-face: after the per-family @font-face change

- issue-emoji: emoji and colour fonts are not drawn

- pr-emoji: after the colour emoji change
- issue-forms: form controls (password, checkbox, select, textarea, sizing, new types) and RTL/mixed text in inputs, compared with Chrome 159
- issue-font-shorthand: @font-face family set by the font shorthand (before, after, Chrome 159)
- issue-arabic-gsub: Persian text in a web font that joins letters with GSUB (Lalezar) falls back to the default font
- issue-ext-font-face: @font-face in a linked stylesheet is not loaded; relative font URLs are resolved against the page (own test pages)
- issue-implied-body: pages without html/head/body tags: the body CSS rule is not applied (before, after, Chrome); own test pages
- issue-bidi-plaintext-lang: unicode-bidi:plaintext, dir=auto and :lang() (before, after, Chrome); own test pages with a block link inside a heading
- issue-unicode-range: @font-face unicode-range ignored, faces after the eighth dropped (before, after, Chrome); own test page using DejaVu fonts
- issue-system-fonts: installed fonts by family name, family lists, generic families (before, after, Chrome); own test page
- issue-layout-flex-column/: own reduced page; compare.png shows before, after and Chrome.
- issue-layout-100vh/: own reduced page; compare.png shows before, after and Chrome.
- issue-layout-img-box/: own reduced page; compare.png shows before, after and Chrome.
- issue-layout-jpeg-progressive/: own reduced page; compare.png shows before, after and Chrome.
- issue-layout-grid-min/: own reduced page; compare.png shows before, after and Chrome.
- issue-layout-aspect-ratio/: own reduced page; compare.png shows before, after and Chrome.
- issue-layout-abs-bottom/: own reduced page; compare.png shows before, after and Chrome.
- issue-layout-grid-stretch/: own reduced page; compare.png shows before, after and Chrome.
