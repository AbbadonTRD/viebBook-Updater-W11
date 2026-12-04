# Things the viebBook site will never do

Taken from the first version of this page (Next.js, until 30.11.2026), which looked nothing like the app. Check a new
section against this list before it goes live.

## Look

- **No colour the app doesn't have.** No green-tinted night ground (`#0a0f0d`), no mint highlights (`#8fd3a8`), no cream
  buttons. The site uses the app's own tokens: canvas, panel, text, muted text and the indigo accent.
- **No gradient text.** The old headline faded from cream to mint to blue («Lernen, das sich leicht anfühlt.»).
- **No grid paper.** No 64 px line grid masked behind the page.
- **No glow.** No blurred radial halo behind the product, no glowing «Für Mac laden» button.
- **No fake app window.** Never draw a pretend viebBook with traffic-light dots, grey placeholder bars and an invented
  «CHF 4'492.80». Show real screenshots.
- **No bento grid.** No mosaic of equally rounded, equally ringed tiles in six sizes. Group like the app's settings:
  one card, rows with hairline dividers.
- **No decoration posing as content.** No highlighter swatches «+ Haftnotiz», no fake QR code from a pattern of squares,
  no «5.25» grade without a context, no pills reading «Hell», «Dunkel», «125 %» that do nothing.
- **No numbered circles on a gradient rail** for things that aren't steps.
- **No `rounded-3xl` on everything**, no `ring-1 ring-white/10` on every block.
- **No marketing claim the app doesn't make.** The dashboard stays factual, and so does the site: no «Bereit für die
  nächste Prüfung?», no taglines like «Lernen, das sich leicht anfühlt.».
- **No metal on the main page.** The metal look (lamp light, graphite and silver) belongs to viebBook for Windows. The
  Mac follows macOS. The main page uses what all platforms share.

## Build

- **No framework for a static page.** The page has no state worth React. Next.js 16, Tailwind and a build step for one
  page, plus Google Fonts fetched at build time, are more moving parts than content.
- **No web fonts.** The system font is the app's font on every platform.
- **Never Inter.** No Inter, Inter Tight, Inter Display or any other Inter cut: not as the font, not in a fallback
  stack.
- **No hidden platform.** Every download the app has is on the page (Mac, Windows, Android), each linking to its own
  release channel.
