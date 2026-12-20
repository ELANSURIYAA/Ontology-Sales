# Overall Validation Summary

| Metric | Score (%) |
|---------|-----------|
| Overall Validation Score | 94 |
| Accuracy Score | 90 |
| Efficiency Score | 95 |
| Completeness Score | 96 |
| Overall Status | PASS WITH WARNINGS |

# Completeness Assessment

| Severity | Area | Issue | Recommendation |
|----------|------|-------|----------------|
| Medium | Input Validation | No entity document was available for the `geographies` dataset in the source model naming style; the bundle represents it as `Geographies`, which is readable and complete but introduces a transformed label relative to source naming. | Maintain an explicit source-to-bundle naming map in the bundle or entity metadata to make transformed labels traceable to source dataset names. |
| Low | Documentation Coverage | The bundle does not include a dedicated entity-level document for the `version` metadata from the source YAML, and version is only surfaced in root and summary metadata. | Add a concise provenance or model metadata section in one canonical document that explicitly lists source version and model-level metadata. |
| Low | Mapping Coverage | Some source semantic flags such as `dimension.is_time` are not explicitly reproduced as structured field-level mappings in the entity documents, though the date/time semantics are described narratively. | Add field-level mapping rows for semantic flags such as time designation to improve downstream automated traceability. |

# Accuracy Assessment

| Severity | Area | Issue | Recommendation |
|----------|------|-------|----------------|
| Medium | Naming Convention Consistency | The source dataset name `sales_representatives` is rendered as the human-readable title `Sales Representatives`, while technical names are preserved elsewhere; this is acceptable for documentation but the bundle does not consistently expose the exact source dataset identifier in relationship narratives. | Include both business title and exact source dataset name in all relationship and entity metadata blocks for exact traceability. |
| Medium | Technical Accuracy | `measures/index.md` summarizes formulas using shortened expressions such as `SUM(amount) / SUM(quantity)` and `SUM(amount) / COUNT(booking_id)` instead of the exact source expressions with fully qualified field names and `NULLIF` safeguards. | Align summary formulas exactly with source metric expressions to avoid ambiguity and preserve defensive calculation logic. |
| Low | Business Definition Accuracy | The glossary entry for `Net New Business` describes net new as including both new customer acquisition and expansion, while the source metric logic only distinguishes `is_renewal = 0` versus `1` and does not explicitly define expansion separately. | Narrow the glossary wording to match the source model exactly, unless expansion logic is explicitly modeled in source artifacts. |
| Low | Business Definition Accuracy | Several business rules in entity documents, such as financial consistency equations and uniqueness expectations, are reasonable derivations but are not explicitly stated in the source semantic model. | Mark inferred business rules as derived assumptions or remove any rule not directly supported by source inputs. |

# Efficiency Assessment

| Severity | Area | Issue | Recommendation |
|----------|------|-------|----------------|
| Low | Duplicate Documentation | Repeated explanatory text appears across multiple entity, relationship, and measure documents for standard navigation, dimensional analysis, and business-use-case phrasing. | Consolidate repeated guidance into reusable template sections or shared index references while keeping document-level essentials. |
| Low | Redundant Metadata | Source table, source system, and navigation metadata are repeated across nearly every document, increasing maintenance effort when source changes occur. | Centralize common provenance metadata in index documents and keep leaf documents focused on concept-specific deltas. |
| Low | Structural Efficiency | The bundle uses both `metrics.md` and `measures/index.md` to present overlapping catalogs of measures. | Reduce overlap by making one document the canonical catalog and the other a lightweight navigational overview. |
| Low | Optimization Opportunities | Relationship and measure documents include extensive analytical SQL examples that are useful for readers but not required to represent the source semantic model, increasing bundle size and maintenance overhead. | Keep one or two representative examples per concept or move verbose examples to optional implementation guidance documents. |