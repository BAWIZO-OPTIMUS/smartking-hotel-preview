# Property Photos

No real photos have been added yet — every image slot on the site currently
renders a labeled placeholder showing the exact file path it's waiting for.
Drop the client's real photos into the matching paths below (same filename,
`.jpg`/`.jpeg`/`.png`/`.webp` all work as long as the extension matches) and
they'll appear automatically, no code changes needed.

## Hero

- `hero/exterior-night.jpg` — exterior/entrance photo, night view, used full-screen on the homepage hero.

## About section

- `about/lobby.jpg` — lobby / interior, wood paneling + marble flooring.
- `about/suite-ceiling.jpg` — tray ceiling with LED mood lighting.
- `about/facade.jpg` — architectural glass façade.

## Room galleries

Each room tier has a `hero.jpg` (used on its card) plus 3 additional gallery
photos (used in the "View Gallery" modal):

- `rooms/deluxe-executive/hero.jpg`, `bed.jpg`, `bathroom.jpg`, `desk.jpg`
- `rooms/royal-king-suite/hero.jpg`, `lounge.jpg`, `bed.jpg`, `bathroom.jpg`
- `rooms/imperial-presidential/hero.jpg`, `living.jpg`, `bed.jpg`, `bathroom.jpg`

Recommended: landscape orientation, at least 1600px wide, so the hover-zoom
and vignette treatment (`.luxury-photo` in `globals.css`) looks sharp.
