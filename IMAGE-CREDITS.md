# Skill Manager landing page - image credits, licences and compression log

Every image on this page is a real, freely reusable photo found through the [Openverse](https://openverse.org/) API with the filter `license=cc0` on 16 December 2026. All are recorded as **CC0 1.0 Universal**, a public-domain dedication. Attribution is not legally required for CC0; it is given here and in the page footer anyway.

Licence text: https://creativecommons.org/publicdomain/zero/1.0/

The files are stored locally in `assets/` and served with the page, so nothing hotlinks a third-party server. The hero is a typographic masthead with a small illustrative mark, labelled as not a logo or product image. The three photos sit in secondary slots (the situation, four jobs and Project Brain chapters) where they genuinely fit. The annotated plan panel is labelled as an illustration, not a product screenshot or interface capture.

| File | Subject / title | Creator | Licence | Source page |
| --- | --- | --- | --- | --- |
| `assets/library.webp` | Berkeley Heights NJ public library books and shelves | Tomwsulcer | CC0 1.0 | https://commons.wikimedia.org/w/index.php?curid=19973223 |
| `assets/tools.webp` | Systainer toolbox | Paul Sladen | CC0 1.0 | https://commons.wikimedia.org/w/index.php?curid=71110709 |
| `assets/notebook.webp` | Person writing in a notebook | Rawpixel (creator not listed in Openverse) | CC0 1.0 | https://www.rawpixel.com/image/3283992/free-photo-image-writing-write-pencil |

## Compression log (16 December 2026)

All three files were re-encoded to WebP with Pillow 13, quality 82, method 6, capped at 1200x800. Every final file is below 200 KB.

| File | Before | After | Reduction |
| --- | --- | --- | --- |
| `library.webp` (was .jpg) | 294,782 B, 1295x769 | 114,370 B, 1200x713 | 61.2% |
| `tools.webp` (was .jpg) | 3,157,634 B, 3456x2304 | 62,608 B, 1200x800 | 98.0% |
| `notebook.webp` | 147,148 B, 1024x683 | 25,348 B, 1024x683 | 82.8% |

Removed from `assets/` because the new page no longer references them: `workspace.webp` (385,160 B, former hero visual), `puzzle.jpg` (3,141,699 B), `keys.jpg` (617,415 B).

## Fonts

Bundled locally in `assets/fonts/`, obtained through Fontsource and licensed under the SIL Open Font License 1.1:

- IBM Plex Sans (400, 600)
- IBM Plex Mono (400, 500)

## Checks

- Openverse API returned `license: "cc0"` for each record at download time (16 December 2026).
- Each file was downloaded from the source host and saved locally; each is a real photograph, not an icon or a placeholder.
- No image carries a person's endorsement, rating, user count or product claim.

## Honesty rules kept on the page

- No price, payment, launch promise, testimonial or invented number.
- Provider states are limited to what the 1.4.0 release notes verify; unverified versions are called out.
- No product screenshot. The CSS registry diagram and the plan block are labelled as illustrations.
- No sign-up or contact field, so nothing is sent or stored by the page.
