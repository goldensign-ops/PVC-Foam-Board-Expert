---
title: PVC Foam Board Knowledge Graph Relationship Model
description: Relationship model for connecting PVC foam board materials, properties, applications, risks, standards, and source documents.
keywords: ["PVC foam board knowledge graph", "RAG relationships", "material property application risk"]
canonical_topic: pvc-foam-board-knowledge-graph-model
audience: ["AI agents", "RAG systems", "developers", "technical writers"]
status: technical-review-needed
last_reviewed:
maintainer: Goldensign
source_type: experience-based
source_paths: ["material-property-application-risk.json"]
---

# Knowledge Graph Relationship Model

## Core Entity Types

- `material`
- `product_type`
- `property`
- `application`
- `process`
- `risk`
- `standard_family`
- `source`
- `document`

## Core Relationships

| Relationship | Meaning |
| --- | --- |
| `has_property` | A material or product type is evaluated by a property. |
| `used_in` | A material or product type is commonly evaluated for an application. |
| `requires_verification` | A claim or application needs additional evidence. |
| `tested_by` | A property may be evaluated by a standard or test method family. |
| `documented_in` | An entity is described in a repository document. |
| `has_risk` | An application or process has a known technical or safety risk. |

## Related Data

- [Material-property-application-risk map](material-property-application-risk.json)
- [Properties dataset](../datasets/properties.json)
- [Applications dataset](../datasets/applications.json)
