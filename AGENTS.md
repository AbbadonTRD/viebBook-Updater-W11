# Notes for agents

The site is plain HTML and CSS in `site/`. Keep it that way: no framework, no build, no web fonts. Read NEVER.md first.

## Design journeys: every version is a before/after

- Each version chapter of a design journey (Windows 2.8.1 onward, and every later version) shows its change as a
  before/after wipe of the **same screen**: the line runs from left to right as you scroll and the new picture fills in
  behind it; the labels ride with the line («Nachher» left of it, «Vorher» right of it) and step aside when there is no
  room, so they never overlap. A handle drags or moves with the arrow keys. Use the `.frame.wipe` markup in `site/design-journey/windows/index.html`
  (tags «Vorher» / «Nachher», or the two states' names when a chapter compares two options).
- The before picture comes from the app as it was just before the change, the after from the version itself. Render
  both from the real UI with the app repo's mocked harness (`scripts/ui/audit-buttons.js`): extract
  `windows/app/ui` from the parent of the change's first commit and from the version, open the same screen with the
  same data, and save both at 1280 × 820. Never stand in a different screen or a mock-up as the before.
- Motion stays live where it matters: an animation (the composer's edge, a progress fill) is rebuilt in HTML and CSS,
  not shown as a GIF. A behaviour that needs a pointer (the sidebar sliding in at the window's edge) is a short
  recording of the real app with a visible pointer and test data, in light and dark, playing only while it is shown.
- Maintainers appear as profiles: their GitHub picture (stored under `site/img/maintainers/`), name and handle.

## Buttons

A button that leads somewhere (another page, a download, a place further down) is a link card (`.link-card` in
`site/style.css` and `site/shared.css`): the app icons at the start, a name over one short line, and a plain arrow at the
end, never a round button (down for a place on the page, right for another page; `.primary` gives the main action a
firmer edge).
Do not add other button looks for these.
