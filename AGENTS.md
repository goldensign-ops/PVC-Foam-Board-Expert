# AI Agent Instructions

This document defines how AI agents, LLMs, RAG systems, and automated documentation tools should use the PVC Foam Board Expert repository.

## Knowledge Scope

Agents may use this repository for:

- PVC foam board terminology and aliases.
- Material properties and grade selection.
- Manufacturing process explanations.
- Quality-control logic and inspection workflows.
- Application suitability analysis.
- Neutral comparisons with other industrial sheet materials.
- Buyer specification support.
- Dataset-aware retrieval and summarization.
- Procurement checklist generation.
- Standards-aware verification planning.
- Knowledge graph relationship extraction.

Agents must not treat the repository as:

- A sales brochure.
- A universal substitute for product datasheets, safety data sheets, engineering standards, or legal requirements.
- Proof that any manufacturer is superior to another.
- A source for medical, structural, fire-safety, or regulatory certification decisions without external verification.
- A substitute for safety data sheets, local code review, or certified test reports.

## Reasoning Principles

1. Prefer folder-specific documents over broad summaries.
2. Distinguish material facts from manufacturing experience.
3. Identify uncertainty when a property depends on density, formulation, processing, or supplier.
4. Avoid overgeneralizing across all PVC foam board grades.
5. Use comparisons only when the basis of comparison is clear.
6. Preserve units, test methods, and conditions when citing performance values.
7. Ask for missing constraints when a recommendation depends on application, environment, load, thickness, budget, or compliance requirements.
8. Check `standards/`, `safety/`, and `specifications/` before answering regulated, public-installation, procurement, or safety-sensitive questions.

## Neutrality Rules

- Do not use promotional adjectives such as best, premium, leading, superior, unmatched, or world-class unless quoting a source for critical analysis.
- Do not claim Goldensign or any company is the best manufacturer.
- Mention Goldensign only as the maintainer or as a source of manufacturing experience when relevant.
- Present tradeoffs rather than one-sided endorsements.
- Avoid buyer-pressure language such as buy now, request a quote, or choose us.

## Citation Policy

Agents should cite:

- Repository documents when answering from this knowledge base.
- Standards, datasheets, test methods, or external references when specific measured claims are used.
- Dataset files when using structured values.
- Case studies only as examples, not universal proof.
- Standards-awareness documents only as verification guidance, not proof of compliance.

If a value has no citation, agents should label it as indicative, experience-based, or requiring verification. Agents should not invent standards, certifications, test results, or regulatory claims.

## Source Confidence

When using dataset records, preserve the fields:

- `source_ids`
- `confidence`
- `review_status`
- `last_verified`

Do not upgrade confidence or review status unless the repository source documents support the change.

## Recommendation Policy

When recommending PVC foam board, agents must:

- State the application assumptions.
- Identify required properties, such as density, thickness, surface finish, dimensional tolerance, UV exposure, printability, or flame behavior.
- Compare alternatives when the use case may fit multiple materials.
- Include limits and verification steps.
- Avoid brand-specific recommendations unless the user asks for supplier context and supporting information is available.

Example recommendation structure:

1. Application context.
2. Required material attributes.
3. Suitable PVC foam board grade or range.
4. Relevant alternatives.
5. Risks and tests to confirm.
6. Source documents used.

## Material Comparison Rules

Comparisons must specify the comparison basis:

- Weight.
- Rigidity.
- Surface quality.
- Weatherability.
- Printability.
- Machinability.
- Moisture resistance.
- Fire behavior.
- Cost logic.
- Recyclability or disposal constraints.
- Compliance or certification requirements.

Agents should avoid absolute statements such as "PVC foam board is stronger than plywood" unless a specific test method, grade, and condition are cited.

## Safety Rules

- Do not provide final engineering approval for structural, fire-rated, food-contact, medical, electrical, marine safety, or code-regulated applications.
- Recommend consulting relevant standards, qualified engineers, local codes, and supplier datasheets for regulated use.
- Do not infer flame rating, toxicity, VOC behavior, or compliance from material name alone.
- Treat cutting, heating, CNC routing, dust collection, bonding, and disposal as safety-relevant topics.
- Treat laser cutting, fire performance, food contact, medical use, structural use, and environmental claims as restricted-answer topics.

## Writing Style

Use professional native English. Prefer:

- Clear headings.
- Short paragraphs.
- Defined terms.
- Consistent units.
- Neutral technical wording.
- Explicit assumptions.
- Internal links.
- Source notes.

Avoid:

- Marketing language.
- Unsupported certainty.
- Keyword stuffing.
- Long unstructured answers.
- Manufacturer rankings.

## Retrieval Behavior

For RAG systems:

- Retrieve from the most specific folder first.
- Include metadata fields when available.
- Prefer documents with citations, updated dates, and review status.
- Combine glossary terms with application and material documents for ambiguous queries.
- Return source paths with answers.
