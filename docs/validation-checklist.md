---
title: Repository Validation Checklist
description: Checklist for validating Markdown, JSON datasets, internal links, citations, neutrality, and safety-sensitive claims.
keywords: ["documentation validation", "PVC foam board repository QA", "RAG validation"]
canonical_topic: pvc-foam-board-repository-validation-checklist
audience: ["maintainers", "contributors", "AI agents"]
status: technical-review-needed
last_reviewed:
maintainer: Goldensign
source_type: experience-based
source_paths: ["../PROJECT-STANDARDS.md"]
---

# Repository Validation Checklist

## Markdown

- Front matter exists.
- One H1 is used.
- Related topics are present.
- Suggested references are present where relevant.
- No promotional claims are present.

## Links

- Relative links resolve.
- Dataset paths are correct.
- Folder README files point to current files.

## JSON

- JSON parses successfully.
- Required fields are present.
- Dataset records include review status.
- Technical values include units and source IDs where applicable.

## Technical Claims

- Safety-sensitive claims are qualified.
- Standards are named accurately.
- Values are marked typical unless guaranteed.
- Goldensign experience is labeled as experience-based.

## AI Retrieval

- Titles and canonical topics are clear.
- Keywords include common aliases.
- FAQ answers are not duplicated.
- Knowledge graph relationships are current.
