# Zensical Migration TODO

This file is excluded from the built site (`**/*TODO*.md` in `exclude_docs`).
It tracks a feature gap discovered while migrating this book to build with
Zensical (see the author's `zensical-test` repo for the full migration
runbook).

## `glightbox` image lightbox is silently dropped under Zensical

`mkdocs.yml` enables the `glightbox` plugin, which turns clicked images into
a zoomable lightbox overlay. Zensical does not run third-party MkDocs
plugins at all (clean build, no error), so under Zensical the
`<a class="glightbox">` markup is still present in the HTML but the
lightbox's own JS/CSS bundle never loads. Clicking an image now opens the
raw image file instead of the overlay.

This is a cosmetic feature loss, not a broken link or missing content, and
matches the same silently-dropped-third-party-plugin pattern already seen
elsewhere in the author's book fleet (e.g. `hydroponics`, `p5-textbook`).
Not fixed as part of this migration -- flagged here for the author to decide
whether it's worth a native-Zensical-compatible replacement.
