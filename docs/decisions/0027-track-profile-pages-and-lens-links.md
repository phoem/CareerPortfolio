# ADR 0027: Track Profile Pages and Lens Links

## Status

Accepted

## Context

Jordan's published profile page supports three role lenses selected by the link. Originally a lens changed only the summary, so sending a lens-specific link did little. Making a new published page for every application would multiply pages that repeat knowledge facts, are not validated by CI, and go stale when knowledge changes. Published page URLs were also recorded per design, with no single place to find every live page.

## Decision

- Every page design supports the `engineer`, `architect`, and `infrastructure` lenses. Each lens changes the headline, the description, the order of the scale tiles, and the order of the selected-work cards, using only documented facts.
- When an application package is complete, the agent recommends the general profile page's lens link that matches the package's base resume. No new artifact is created by default.
- A job-specific page is created only when Jordan asks. Its source is stored in the application package as `PROFILE_PAGE.html`, and `APPLICATION.json` references it by registry `id`.
- `page_designs/PUBLISHED.json` is the only list of published pages. Design files and application packages point to it instead of keeping their own lists. It records each page's URL, design, source, dates, and Jordan-reported visibility.
- Upkeep is a manual process: after a meaningful knowledge change, check the registry and each design's section sources, and republish affected pages to the same URL with Jordan's approval. It is not a CI job.

## Consequences

### Positive

- a lens link meaningfully changes what a reader sees first, at no extra upkeep cost;
- the number of published pages stays small;
- every live page can be found in one file, which makes upkeep possible.

### Negative

- the registry is maintained by hand, and visibility depends on Jordan reporting sharing changes;
- upkeep relies on remembering to check the registry after knowledge changes.

## Related Decisions

- [ADR 0005: Create Targeted Application Packages](0005-create-targeted-application-packages.md)
- [ADR 0026: Store Reusable Page Designs](0026-store-reusable-page-designs.md)
