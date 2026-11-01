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

- `design.json` — name, description, format, fonts, the sections and their knowledge sources, and any published instances;
- `template.html` — the reference page;
- `README.md` — layout, features, editing rules, and publishing steps.

Available designs:

- `man-page-profile` — one-page professional profile typeset as a FreeBSD man page, with engineer, architect, and infrastructure lens views.
- `man-page-profile-no-history` — the same profile with History replaced by a Leadership section and a VirtualDir deep-dive. Repository default.

## Rules

- Page designs control presentation only. Every factual claim must come from `knowledge/` or a canonical generic resume, following the same evidence rules as resumes.
- Pages are not built or validated by CI. They are published manually through the Claude Artifact tool.
- Published pages are private by default. Sharing is Jordan's decision.
