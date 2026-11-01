# decision-log-profile

A shareable professional profile presented as an engineering decision log. A resume lists what Jordan built; this page records why. Each major piece of work is a decision record in the same Context → Decision → Consequences format the repository uses for ADRs. It suits roles where judgment and tradeoffs matter, such as architecture, staff-level, and platform roles.

The page runs as a top bar with the theme toggle, a header sheet, key figures, a record index, the decision records, then Also built and Leadership, and Contact.

- **Header sheet:** name, the lens headline, a one-line thesis, current role, the "Read as" lens switch, and the lens summary.
- **Key figures:** six tiles in one row on desktop, three per row on tablets, two on phones.
- **Record index:** one button per record, listed in the current record order. Buttons scroll to the record without changing the page link, so the lens link stays intact.
- **Decision records:** each record has a left rail with a status chip, where the work happened, and the outcome. The body holds Context, Decision, and Consequences.
- **Also built / Leadership:** a compact line for the remaining systems work, plus the ISPrime leadership facts.

## Records

| `data-key` | Record | Status chip |
|---|---|---|
| `primehttpd` | Write our own event-driven web server | Ran in production |
| `virtualdir` | Virtualize filesystem paths in the kernel | Ran in production |
| `pipelines` | Build shared delivery pieces once (Advantive) | In use |
| `nexus-permissions` | Run AI agents local-first, default-deny | Active project |
| `nexus-tauri` | Replace Electron with Tauri | Adopted |
| `secretspec` | Add Azure Key Vault to secretspec | Merged |

Records carry no numbers, because their order changes with the lens.

The Tauri record labels its list **Reasons** instead of Consequences. The knowledge bundle documents why the change was made, not measured results.

## Lenses

The page follows the lens contract in [page_designs/README.md](../README.md). The "Read as" control switches lenses, and `#engineer`, `#architect`, and `#infrastructure` links load a lens directly.

Each lens changes the headline, the summary, the key-figure order, and the record order. Record order is the design's "selected work order". The orders live in the `LENS_ORDER` object in the page script.

## Editing rules

- Every claim must trace to `knowledge/` or a generic resume. `design.json` maps each record and section to its sources.
- Write Context as the situation, not as a criticism of what came before. Never invent a "before" state, a rejected alternative, or a measurement that the knowledge bundle doesn't document.
- Consequences must be documented effects. Where only the reasons for a decision are documented, label the list **Reasons**.
- A new record needs a `data-key`, an entry in every lens order in `LENS_ORDER`, and its sources in `design.json`.
- Colors are tokens on `:root` with matching dark-mode blocks. Save files with LF line endings.

## Publishing

Follow the publishing steps in [man-page-profile](../man-page-profile/README.md), and record every published page in `page_designs/PUBLISHED.json`.
