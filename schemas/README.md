# Schemas

## Purpose

This folder contains machine-readable schemas for repository metadata, datasets, glossary entries, references, and AI retrieval records.

## Suggested Files

- `document-metadata.schema.json`
- `dataset-metadata.schema.json`
- `glossary-entry.schema.json`
- `reference-entry.schema.json`
- `image-metadata.schema.json`

## Relationships

- Templates in `templates/` should reflect these schemas.
- Datasets in `datasets/` should reference relevant schema files.
- AI prompts in `prompts/` may require schema-aware output.

## Editorial Rules

- Keep schemas backward-compatible when possible.
- Document breaking changes.
- Use clear field descriptions.
