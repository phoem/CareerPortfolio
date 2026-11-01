# Page Designs

The `page_designs/` directory stores reusable designs for shareable web pages, such as profile pages published as Claude artifacts.

These are separate from `designs/`, which controls DOCX and PDF resume rendering. In this repository "artifacts" also refers to generated DOCX and PDF files, so web-page templates use the name *page designs* to avoid confusion.

## Default design

`page_designs/default.json` selects the design to use when a new page is requested without naming one.

```json
{
  "design": "man-page-profile-no-history"
}
```

The default must name an existing directory under `page_designs/`. An unknown design name is an error; don't silently substitute another design. To change the default, edit this file.

## Designs

Each design lives in `page_designs/<design-name>/` and contains:

- `design.json` — name, description, format, fonts, lenses, the sections and their knowledge sources, and a pointer to the published pages registry;
- `template.html` — the reference page;
- `README.md` — layout, features, editing rules, and publishing steps.

Available designs:

- `man-page-profile` — one-page professional profile typeset as a FreeBSD man page, with engineer, architect, and infrastructure lens views.
- `man-page-profile-no-history` — the same profile with History replaced by a Leadership section and a VirtualDir deep-dive. Repository default.
- `decision-log-profile` — profile presented as an engineering decision log, with key work written as Context, Decision, and Consequences records.

## Lens contract

Every profile design, current and future, supports three role lenses selected by the page link:

| Lens | Link suffix | Generic resume |
|---|---|---|
| `engineer` | `#engineer` | Senior Software Engineer |
| `architect` (default) | `#architect` | Software Architect |
| `infrastructure` | `#infrastructure` | Backend / Infrastructure Engineer |

Opening `<page-url>#<lens>` loads that lens directly, and the viewer can switch lenses on the page. Each lens must change:

1. **Headline** — the line under the name;
2. **Description** — the summary, based on the matching generic resume;
3. **Scale order** — which scale tiles lead;
4. **Selected work order** — which project cards lead.

Lenses change emphasis and order only. Every lens draws on the same documented facts, and no lens may add a claim the others couldn't make. A design records its lenses in `design.json` under `lenses` and `lens_changes`. A design with no lenses must say so in its README.

## Published pages registry

`page_designs/PUBLISHED.json` is the only list of published pages. Other files point to it rather than keeping their own lists: each `design.json` has a `published_pages` pointer, and a job-specific page is referenced from its application package by registry `id`.

Each entry records:

- `id` — stable identifier, such as `general-profile` or `<company>-<posting>`;
- `url` — the claude.ai artifact link;
- `design` — the page design it was built from;
- `purpose` — what the page is for;
- `application` — the application package path for a job-specific page, otherwise `null`;
- `source` — the repository file the page is published from;
- `published`, `last_republished`, `last_verified` — dates;
- `visibility` — `private`, `shared`, or `unknown`.

Artifacts are private when published, and only Jordan can change sharing, so only Jordan can confirm visibility. New entries start as `private`; set `shared` when Jordan confirms the page has been shared. The public URLs are the entries marked `shared`.

## Job-specific pages

Job-specific pages are made only when Jordan asks for one. See step 22 of `docs/workflows/RESUME_WORKFLOW.md`.

- Start from a copy of the default design's `template.html` (or a design Jordan names) and save it in the application package as `PROFILE_PAGE.html`.
- Tailor emphasis to the posting using only documented facts, and set the default lens to match the package's base resume.
- Publish it, add a registry entry with `application` set to the package path, and add `"profile_page": "<registry id>"` to the package's `APPLICATION.json`.

## Upkeep

When a knowledge concept changes in a way that could affect what a published page says:

1. Open `PUBLISHED.json` and, for each page, check its design's `sections` in `design.json` for the changed concept.
2. For each page that uses it, compare the page's text with the updated concept.
3. If the page is now wrong or out of date, fix its `source` file and republish to the **same URL**, so links that were already sent show the corrected page. A republish from a later session reads the artifact first and passes its URL. Jordan approves each republish.
4. Update `last_republished` and `last_verified` in the registry. If no change was needed, update only `last_verified`.

Upkeep is a manual process, not a CI job. Nothing republishes automatically.

## Rules

- Page designs control presentation only. Every factual claim must come from `knowledge/` or a canonical generic resume, following the same evidence rules as resumes.
- Pages are not built or validated by CI. They are published manually through the Claude Artifact tool.
- Published pages are private by default. Sharing is Jordan's decision.
