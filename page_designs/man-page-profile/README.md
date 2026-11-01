# man-page-profile

A shareable one-page professional profile, published as a Claude artifact and typeset as a FreeBSD man page. A `NEWMAN(1)` header and footer frame it. Section names (Name, Synopsis, Description, Scale, Featured, Selected work, Currently, History, Tools, See also) sit in a left margin column, and the body is indented beside them. On narrow screens the layout stacks to one column.

`template.html` is the published reference instance, not a blank skeleton. Because every page in this repository describes Jordan, start a new variant from a copy of it and change only what the new purpose needs.

## Features

- **Role lenses.** The Synopsis line `newman [--engineer | --architect | --infrastructure]` switches lenses, following the lens contract in [page_designs/README.md](../README.md). Each lens changes the headline, the Description summary, the order of the scale tiles, and the order of the Selected work cards. Headlines and summaries are elements marked `data-lens-show`. The orders are set in the `LENS_ORDER` object in the page script, using each tile's and card's `data-key`. Each lens has its own link, such as `<artifact-url>#infrastructure`. The default lens is `architect`.
- **Scale tiles.** Six tiles in a 3×2 grid (2×3 on phones). Keep the count a multiple of 6 or change the grid.
- **Featured diagram.** An inline SVG of the PrimeHTTPD process architecture. It uses theme tokens only, so it works in light and dark.
- **History timeline.** Generated from the `roles` array in the page script on a 2000–2027 axis. Roles with `lead: true` are drawn in the accent color.
- **Theme toggle.** The page follows the viewer's light/dark setting by default. A small pill in the top-right of the header switches themes by setting `data-theme` on the root element. The choice is remembered per viewer in `localStorage`, and the page still works if storage is blocked.
- **Contact block.** Email and phone are shown as selectable text with copy buttons, because `mailto:` and `tel:` links are unreliable inside artifacts.

## Editing rules

- Every claim must trace to `knowledge/` or a generic resume. `design.json` maps each section to its sources. If a fact exists only in a resume, add it to the knowledge bundle before putting it on the page.
- Keep approximate figures approximate, and keep the scale note under the tiles accurate.
- Follow each concept's Evidence Quality limits. For example: PrimeHTTPD was built before nginx was released, not "first"; "up to 10 people led"; the 750,000 DDoS figure is an upper bound for one attack.
- Colors are tokens defined on `:root` with matching dark-mode blocks. Don't add literal colors to component rules.
- Save files with LF line endings.

## Publishing

1. Copy `template.html` to a working file and edit it.
2. Publish it with the Claude Artifact tool. Pass `icon: "terminal"` on the first publish.
3. Published artifacts are private until shared from the page's Share menu.
4. Record each published page in `page_designs/PUBLISHED.json`, the only list of published pages.
5. If the reference instance changes, copy the updated page back into `template.html`.
