# Mishel Bila — portfolio site

Single-page portfolio at **mishel-bila-portfolio.vercel.app**, deployed from this repo
(branch `main`). Vercel rebuilds on every push — no deploy step to run.

Everything lives in **`index.html`**: markup, CSS and JS in one file. Content data is
embedded there as three JS arrays — `SERIES` (photography), `ART` (drawings),
`PROJECTS` (design). Images sit in `photos/`, `art/`, `design/`.

## Who this is for

Mishel is a Ukrainian student applying to US art and design schools (UX/interaction
design first, graphic design second). The site is both an application portfolio and
the thing she shows people who ask what she does.

**She writes her own text.** Claude fixes grammar, translates her dictated Ukrainian
and cuts for length — it does not generate content, essays, project descriptions or
personal statements. MICA bans AI-written application text; MCAD caps AI-assisted
works at three. Do not add "process notes" crediting AI unless she asks: a starting
prompt is not authorship.

## Image pipeline

Never commit camera originals. Process with PIL:

- full size: longest side ≤ 2000 px, JPEG quality 88, progressive, optimized
- thumbnail: longest side ≤ 960 px (1200 for design), quality 84 → `<dir>/thumb/<name>.jpg`
- always `ImageOps.exif_transpose()` before resizing
- record real `w` and `h` in the data entry; the justified layouts need the ratio

## Layout conventions

These were tuned against Mishel's own mockups. Keep them consistent across sections.

| | value |
|---|---|
| Section left indent | 24 px |
| Heading → paragraph gap | `clamp(72px, 12vw, 200px)` in Design and About; `clamp(56px, 8.3vw, 160px)` in Photography; 48 px in Art |
| Paragraph size | 17 px everywhere |
| Design intro measure | starts ≈45% of viewport width, right edge = right edge of the project cards |
| About text column | 560 px, lead starts ≈28% |

Headings and their paragraphs align on the **first line of glyphs**, not on the box.
Large display type overshoots its box, so the text column carries a small negative
`margin-top` (−12 px in Design, −10 px in About). Re-measure if the type size changes.

Long lines are the recurring complaint: cap every body measure. `text-wrap: balance`
on the Photography intro prevents a stranded two-word last line at any width.

## Case pages

Three renderers in `index.html`: `renderCase` (Lumière, with the identity switcher),
`renderSections` (Mellow Beans, Witness, fold) and `renderGeneric` (Teplo).

A project with `"layout": "split"` renders each single-image section as a `.crow` —
text column beside the image, sides alternating down the page. The section label sits
**above** its paragraph, not beside it. Sections with two or more images fall back to
`.cblock` plus a two-column `.cshots` grid. fold uses this.

`"pairNext": true` on a single-image section interlocks it with the next one (`.cpair`):
text over image on the left, image over text on the right. fold uses it for Logo + Packaging
and Menu + Instagram.

`links` is optional; `coverFit: "screens"` fits a tall cover whole instead of cropping.

## Before pushing

Render and measure — don't eyeball it. Headless Chromium with Playwright, load
`index.html?static` (that disables the scroll animations), then check:

- no page errors, no images with `naturalWidth === 0`
- the numbers above, measured from `getBoundingClientRect()`
- screenshots at 1920, 1440 and 1280

Then commit and push to `main`.
