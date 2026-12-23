# App privacy policies

Public privacy-policy pages for the app stores, served by GitHub Pages. This repo is **public on purpose**: store listings need a public privacy-policy URL. Nothing private belongs here: no code, keys, user data or beta reports.

| Page | Source of truth |
| --- | --- |
| `marelle/index.html`, `marelle/consumer-health-data/index.html` | `docs/legal/*.en.md` in the private Marelle repo. Change those first, then build the pages with release-kit/legal and copy them here |
| `set-and-plate/index.html` | `release/privacy-policy.html` in the private Set & Plate repo. Update it first, then sync this page and its revision dates. |

Adding an app: make `<app>/index.html` (copy Marelle's), link it from `index.html`.

Plain HTML and one stylesheet, no build step. `.nojekyll` stops GitHub from running Jekyll on it.
