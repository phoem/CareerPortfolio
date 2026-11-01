# ADR 0026: Store Reusable Page Designs

## Status

Accepted

## Context

Jordan uses shareable web pages, such as a professional profile published as a Claude artifact, alongside resumes. These pages take real design work and are worth reusing. `designs/` holds DOCX and PDF resume rendering settings that the generator consumes, and "artifacts" already refers to generated DOCX, PDF, and ATS outputs in this repository.

## Decision

Store reusable web-page designs under `page_designs/<design-name>/`. Each design contains `design.json` metadata, a `template.html` reference page, and a `README.md` describing layout, features, editing rules, and publishing steps.

Use the name `page_designs` rather than `artifact_designs` so web-page templates are not confused with generated resume artifacts.

Page designs follow the same factual rules as resumes: claims must come from `knowledge/` or a canonical generic resume. `design.json` maps each page section to its knowledge sources so facts can be re-verified. Pages are published manually and are outside the CI build and ATS validation workflows.

## Consequences

### Positive

- preserves designed pages for future variants instead of leaving them only in temporary files;
- keeps resume rendering settings and web-page templates apart;
- makes the knowledge sources behind each page section explicit.

### Negative

- reference pages contain factual content, so they can drift from the knowledge bundle and need re-checking before reuse;
- published instances are tracked by hand in `design.json`.

## Related Decisions

- [ADR 0003: Record Knowledge Before Generating Artifacts](0003-knowledge-before-artifacts.md)
- [ADR 0006: Store Only Confirmed Knowledge](0006-store-only-confirmed-knowledge.md)
- [ADR 0016: Support Selectable Resume Designs](0016-support-selectable-resume-designs.md)
