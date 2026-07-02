# Dataset Index

This file will list structured datasets used by the repository.

## Planned Datasets

| Dataset | Format | Purpose | Status |
| --- | --- | --- | --- |
| `glossary-terms.csv` | CSV | Controlled terminology and aliases. | planned |
| `comparison-criteria.csv` | CSV | Standard criteria for material comparisons. | planned |
| `quality-control-fields.csv` | CSV | Inspection fields and measurement names. | planned |
| `source-inventory.csv` | CSV | Machine-readable source inventory. | planned |
| `seo-topic-map.csv` | CSV | Query and topic clusters derived from search performance exports. | planned |
| `products.json` | JSON | Product type taxonomy. | active |
| `materials.json` | JSON | Material comparison entities. | active |
| `applications.json` | JSON | Application taxonomy and selection focus. | active |
| `densities.json` | JSON | Indicative density selection bands. | active |
| `faq.json` | JSON | Structured 210-item FAQ dataset. | active |
| `properties.json` | JSON | Property definitions and document links. | active |
| `comparison.json` | JSON | Comparison guide index. | active |
| `glossary-data.json` | JSON | Controlled glossary data. | active |
| `keyword-mapping.json` | JSON | SEO and retrieval keyword map. | active |
| `../knowledge-graph/material-property-application-risk.json` | JSON | Material-property-application-risk graph. | active |

## Required Dataset Fields

Active JSON datasets should include:

- `schema`
- `review_status`
- `source_ids`
- `confidence`
- `last_verified`
- `items` or graph-specific `nodes` and `edges`

Technical values must preserve units and source IDs. Indicative values should not be treated as guaranteed specifications.

## Dataset Rules

- Every dataset requires metadata.
- Values must include units when applicable.
- Technical values must include source and review status.
- SEO datasets should not be treated as technical sources.
