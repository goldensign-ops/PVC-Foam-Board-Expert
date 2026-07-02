# Project Standards

This document defines repository-wide standards for naming, Markdown structure, internal links, metadata, templates, version control, and folder maintenance.

## Naming Conventions

- Use lowercase kebab-case for files and folders.
- Use descriptive names over abbreviations.
- Use `.md` for documentation and `.json` for schemas.
- Use `.csv` for simple tabular datasets and `.jsonl` for retrieval chunks when needed.
- Avoid dates in article file names unless the file is a dated report.

Examples:

```text
materials/density-and-formulation.md
comparisons/pvc-foam-board-vs-acrylic.md
quality-control/thickness-tolerance-inspection.md
```

## Markdown Conventions

Each knowledge article should include:

- Metadata block.
- One H1 title.
- Short summary.
- Defined scope.
- Main technical sections.
- Practical limitations.
- Internal links.
- References.
- Review status.
- Source IDs when specific values or claims are used.
- Confidence level for dataset-derived statements.

Use sentence case for headings unless a proper noun requires capitalization. Prefer tables for comparison logic and short lists for retrieval clarity.

## Internal Linking Strategy

Use relative links. Link from:

- Application documents to relevant material properties and quality-control methods.
- Comparison documents to material definitions, application documents, and references.
- Manufacturing documents to quality-control documents.
- Dataset metadata to source documents and schema files.
- Glossary terms to canonical articles.

Every major article should link to:

- At least one glossary entry when terms are specialized.
- At least one relevant folder-level document.
- References or source notes where available.

## SEO Metadata Standards

SEO metadata must support discovery without keyword stuffing.

Recommended metadata fields:

```yaml
title:
description:
keywords:
canonical_topic:
audience:
status:
last_reviewed:
maintainer:
source_type:
```

Rules:

- Keep descriptions under 160 characters when possible.
- Use natural phrases such as "PVC foam board density" rather than repeated keyword strings.
- Do not use promotional wording.
- Include aliases only when technically relevant.
- Use search-intent language naturally; do not repeat keywords mechanically.

## Document Templates

Use the templates in `templates/`:

- `article-template.md`
- `comparison-template.md`
- `case-study-template.md`
- `dataset-metadata-template.md`
- `image-metadata-template.md`

Do not create long-form articles without starting from the appropriate template.

## Version Control Strategy

- Keep changes small and reviewable.
- Separate framework changes from technical content additions.
- Use clear commit messages.
- Record major schema changes in the schema file description.
- Do not rewrite reviewed technical conclusions without explaining why.

Suggested branch names:

```text
docs/add-density-foundation
schema/update-document-metadata
dataset/add-density-reference-table
```

## Folder Maintenance Rules

Each top-level folder must contain a `README.md` with:

- Purpose.
- Suggested files.
- Relationship to other folders.
- Editorial rules.

When adding a new document:

- Confirm it belongs in the selected folder.
- Add or update internal links.
- Add relevant glossary entries if needed.
- Update references if new sources are used.
- Update datasets only when values are structured and sourceable.

## Review Status

Use one of the following status values:

- `draft`
- `technical-review-needed`
- `reviewed`
- `deprecated`

No AI agent should treat a `draft` document as final technical guidance.

## Dataset Standards

Machine-readable datasets should include:

- `schema`
- `review_status`
- `source_ids`
- `confidence`
- `last_verified`
- `items`

Technical-value records should include units and source IDs. Dataset values without verification should remain marked as indicative or technical-review-needed.
