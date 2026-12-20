# Overall Validation Summary

| Metric | Score (%) |
|---------|-----------|
| Overall Validation Score | 91 |
| Accuracy Score | 88 |
| Efficiency Score | 89 |
| Completeness Score | 96 |
| Overall Status | PASS WITH WARNINGS |

# Completeness Assessment

| Severity | Area | Issue | Recommendation |
|----------|------|-------|----------------|
| Low | Input Validation | All required source artifacts were readable and available, including the OSI Semantic Model and the OKF Knowledge Bundle documents reviewed. | No action required. |
| Low | Object Coverage | All 8 datasets from the OSI Semantic Model are represented as entities in the OKF bundle, and all 7 source relationships are represented. | No action required. |
| Low | Metadata Coverage | All reviewed OKF documents contain YAML frontmatter with required metadata fields such as title, type, description, resource, tags, and timestamp. | No action required. |
| Medium | Attribute Coverage | The source OSI Semantic Model defines dataset fields comprehensively, but the bundle does not provide an explicit field-by-field mapping table per dataset to prove one-to-one coverage in a machine-verifiable way. | Add structured field mapping tables in each entity document to explicitly enumerate every source field and its OKF representation. |
| Medium | Mapping Coverage | The bundle documents source tables, join columns, and measure formulas, but it does not include a consolidated source-to-bundle mapping matrix across datasets, fields, relationships, and metrics. | Add a dedicated mapping matrix document or structured sections in existing documents to make downstream validation and lineage checks deterministic. |
| Low | Rule Coverage | Business rules are broadly documented for entities and measures, covering core concepts such as keys, renewal logic, and monetary conventions. | No action required. |

# Accuracy Assessment

| Severity | Area | Issue | Recommendation |
|----------|------|-------|----------------|
| Low | Metadata Accuracy | Core bundle metadata aligns well with the source model, including version 0.1, model scope, source schema, and primary grain. | No action required. |
| High | Technical Accuracy | The Booking Transaction entity states "Booking amount = (quantity × unit_list_price_usd) × (1 - discount_pct)" even though that derivation is not defined in the source OSI Semantic Model. | Remove the derived formula or label it explicitly as an inferred business rule only if such logic exists in the source artifact. |
| High | Technical Accuracy | The Total TCV USD measure states "TCV = ACV × contract term in years" even though this formula is not explicitly defined in the source OSI Semantic Model. | Replace the formula statement with a source-aligned definition limited to the provided OSI description unless an authoritative source explicitly defines the relationship. |
| Medium | Business Definition Accuracy | The Revenue Management domain states "Booking amount represents recognized revenue at booking time," but the source model describes booked sales amount and does not explicitly define revenue recognition policy. | Reword the statement to align with the source description of booked sales amount and avoid accounting interpretation not present in the OSI model. |
| Medium | Business Definition Accuracy | Several documents introduce example classifications and business value sets, such as additional partner types, offer types, account tiers, coverage levels, and sales roles, beyond those explicitly listed in the OSI Semantic Model. | Mark such values as illustrative examples sourced from business conventions, or remove them where strict source fidelity is required. |
| Medium | Naming Convention Consistency | The bundle uses the label "Average Discount Pct" whereas the source metric name is "average_discount_pct" and the description uses "fractional percentage"; abbreviation is understandable but slightly reduces semantic precision. | Prefer display labels that preserve the source business term more directly, such as "Average Discount Percentage," while retaining the source metric identifier in metadata. |
| Low | Duplicate Detection | No duplicate entity, relationship, measure, or glossary documents were observed in the reviewed bundle. | No action required. |

# Efficiency Assessment

| Severity | Area | Issue | Recommendation |
|----------|------|-------|----------------|
| Low | Structural Efficiency | The bundle is well organized into domains, entities, relationships, measures, and glossary sections, supporting clear navigation and reuse. | No action required. |
| Medium | Redundant Documentation | Similar business descriptions, business rules, and analytical use cases are repeated across multiple domain, entity, relationship, and measure documents. | Centralize repeated canonical content in summary or reference sections and keep child documents focused on document-specific details. |
| Medium | Repeated Definitions | Definitions for concepts such as ACV, TCV, renewal, and route to market appear in both glossary files and related entity/domain/measure documents, increasing maintenance overhead. | Keep the glossary as the canonical definition source and shorten repeated definitions elsewhere to cross-references. |
| Medium | Unnecessary Complexity | Multiple documents include extensive illustrative hierarchies, enumerations, and narrative sections not required to represent the source semantic model. | Trim non-source explanatory content where downstream agents require compact, source-faithful knowledge artifacts. |
| Low | Reusability | Cross-linking and modular separation are strong, making the bundle reusable by downstream agents. | No action required. |
| Medium | Optimization Opportunities | The absence of a machine-readable consolidated mapping view means downstream validators must traverse many files to verify the same source coverage. | Add a compact cross-artifact mapping table to reduce repeated parsing effort and improve automated validation efficiency. |