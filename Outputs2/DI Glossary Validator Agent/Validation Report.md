# Overall Validation Summary

| Metric | Score (%) |
|---------|-----------|
| Overall Validation Score | 71 |
| Accuracy Score | 74 |
| Efficiency Score | 78 |
| Completeness Score | 60 |
| Overall Status | PASS WITH WARNINGS |

# Completeness Assessment

| Severity | Area | Issue | Recommendation |
|----------|------|-------|----------------|
| High | Input Validation | Business domain context file `Inputs/Sales.txt` was not available, so business terminology provenance is incomplete and domain-specific contextual validation could not be fully performed. | Provide the missing business domain context file and rerun validation to confirm glossary terms and definitions against approved business source context. |
| High | Documentation Coverage | No source-authored business glossary input from the DI Glossary Creator Agent was provided as a standalone artifact; the supplied glossary states definitions were inferred from schema metadata and profiling results. | Supply the original generated glossary artifact from the DI Glossary Creator Agent with explicit source lineage for business terms and definitions. |
| Medium | Metadata Coverage | The supplied glossary does not document table-level or column-level relationship mappings beyond foreign-key-style references embedded in definitions. | Add explicit glossary mapping sections for table relationships and semantic associations to improve downstream semantic model generation. |
| Medium | Rule Coverage | Business rules, derivation rules, validation rules, and calculation rules are not documented for measures such as `discount_pct`, `booking_amount_usd`, `acv_usd`, `tcv_usd`, and indicator field `is_renewal`. | Add formal business rule definitions, allowed value logic, and measure derivation guidance for fact measures and indicators. |
| Medium | Documentation Coverage | Allowed values or controlled vocabularies are not formally documented in the glossary for enumerated attributes such as `booking_type`, `auto_renew_flag`, `segment`, `partner_type`, and `offer_type`, despite profiling showing limited domains. | Add approved value sets and code meanings for enumerated business attributes to strengthen glossary completeness. |
| Medium | Mapping Coverage | Crosswalks between business categories and schema objects are incomplete for categories such as `Pricing` and `Revenue`, which appear only at column level and not as explicit domain objects. | Add category-to-object mapping documentation showing how each business domain is represented across tables and measures. |
| Low | Attribute Coverage | Nullable foreign keys in `fact_bookings` are described as links to dimensions, but optionality semantics are not documented. | Document whether each nullable foreign key is truly optional, conditionally required, or expected to be fully populated in production. |

# Accuracy Assessment

| Severity | Area | Issue | Recommendation |
|----------|------|-------|----------------|
| High | Business Definition Accuracy | The glossary explicitly states business terminology and definitions were inferred because the business context file was missing; inferred definitions cannot be fully validated against authoritative business language. | Validate all inferred business terms and definitions against approved sales domain documentation and business steward signoff. |
| High | Metadata Accuracy | `discount_pct` is defined as a percentage or decimal fraction, but profiling values range from `0.11` to `0.28`, indicating decimal fraction representation rather than mixed semantics. | Clarify the definition to state one representation only and document expected scale, format, and examples. |
| Medium | Technical Accuracy | `date_key` in `dim_date` is described as a numeric surrogate key, but observed values follow an intelligible `YYYYMMDD` date pattern rather than an arbitrary surrogate. | Revise the definition to reflect that the key is a smart date key encoded as calendar date if that is the intended design. |
| Medium | Relationship Accuracy | `fact_bookings.geography_key` links to the geography dimension, but profiling shows only one distinct geography key across all booking records, limiting evidence that the relationship supports broad geographic analysis as defined. | Confirm whether the sample data is intentionally limited or whether geography population is incomplete relative to the modeled business meaning. |
| Medium | Naming Convention Consistency | Measure names `booking_amount_usd`, `acv_usd`, and `tcv_usd` consistently use currency suffixes, while `discount_pct` uses a percent suffix although profiled values are stored as decimal fractions, creating naming-to-value ambiguity. | Align naming conventions with stored representation or document the convention explicitly in the glossary. |
| Medium | Duplicate Detection | `customer_key`, `product_key`, `partner_key`, `contract_key`, and similar business terms are reused across dimensions and fact as both entity identifiers and foreign keys, but the glossary does not distinguish canonical term definitions from reused reference terms. | Introduce canonical business term governance with reference usage notes for reused key terms across subject areas. |
| Low | Business Definition Accuracy | `is_renewal` is defined only as an indicator, while the related `booking_type` column already captures `New` and `Renewal`; the semantic distinction between the two attributes is not clearly defined. | Clarify whether `is_renewal` is a derived flag from `booking_type` or an independent business indicator with separate governance. |
| Low | Technical Accuracy | `order_line_number` has only one observed value in profiling, so its current business usefulness as a line discriminator is not evidenced by the supplied data sample. | Confirm whether the sample is intentionally single-line-per-order or whether additional line-level diversity exists in source data. |

# Efficiency Assessment

| Severity | Area | Issue | Recommendation |
|----------|------|-------|----------------|
| Medium | Repeated Definitions | Many foreign key column definitions in `fact_bookings` restate a repetitive "Foreign key linking the booking to the ... dimension" pattern, which is semantically correct but repetitive for governance maintenance. | Standardize reusable relationship definition templates or inheritance rules in metadata tooling to reduce manual duplication. |
| Medium | Redundant Metadata | Surrogate key business terms and definitions are repeated across nearly every dimension with only object name substitution. | Use governed metadata patterns for common key definitions and apply object-specific qualifiers only where needed. |
| Medium | Structural Efficiency | Business categories are assigned at column level, but no higher-level taxonomy or reusable domain hierarchy is provided, causing repeated category labels and weaker semantic reuse. | Introduce a controlled business domain taxonomy with reusable identifiers for categories such as Customers, Products, Revenue, Pricing, and Geography. |
| Low | Duplicate Documentation | Several table definitions follow an identical "Reference table containing ... used to analyze bookings by ..." structure, which is consistent but formulaic and may indicate templated duplication without source-specific nuance. | Retain the template but enrich table definitions with distinguishing business context where available. |
| Low | Optimization Opportunities | The glossary omits explicit reference to controlled value sets already discoverable from profiling outputs, resulting in repeated downstream interpretation effort. | Incorporate governed code-set references once and reuse them across glossary, validation, and semantic modeling stages. |
| Low | Unnecessary Complexity | Separate business categories for `Bookings`, `Pricing`, and `Revenue` appear only within one fact table and may increase semantic fragmentation without documented hierarchy. | Document whether these are peer domains or subdomains under a broader sales bookings domain to improve maintainability. |