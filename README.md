# viebBook website

Source of the public viebBook page, served with GitHub Pages at https://viebcollectiev.github.io/viebBook-site/.

viebBook is a reader and study app for your school textbooks on Mac, Windows and Android: read offline, solve
exercises, take notes, and learn with flash cards and mock exams.

Mac and Android installers are published in [viebBook-updates](https://github.com/the-shoemaker/viebBook-updates/releases),
the Windows setup in [viebBook-Updater-W11](https://github.com/AbbadonTRD/viebBook-Updater-W11/releases).
The application source is not part of this repository.

## The site

Plain HTML, CSS and one small script in `site/`, no framework and no build:

- `site/index.html`, `site/style.css`, `site/site.js`: the main page
- `site/design-journey/`: the design journeys for macOS and Windows, one self-contained page each
- `site/shots/`: real screenshots of the apps; `site/icons/`: Ionicons (MIT) used as masks

Open `site/index.html` in a browser, or serve the folder (`python3 -m http.server -d site`). Pushing to `main`
publishes `site/` through `.github/workflows/pages.yml`. Before adding anything, read [NEVER.md](NEVER.md).
