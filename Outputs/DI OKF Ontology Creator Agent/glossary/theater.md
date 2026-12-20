---
title: Theater
type: glossary
description: Intermediate sales territory grouping within a geographic region
resource: glossary
tags: [okf, glossary, theater, geography, territory, region]
timestamp: 2026-07-28T00:00:00Z
---

# Theater

## Business Definition

A Theater is an intermediate sales territory grouping within a geographic region. It represents a mid-level geographic organizational unit that sits between high-level regions and detailed country-level territories, used for sales management and performance reporting.

---

## Business Meaning

Theater provides:
- Intermediate geographic aggregation level
- Sales territory management structure
- Regional sales leadership alignment
- Performance measurement granularity
- Quota allocation framework

---

## Technical Mapping

**Source Entity**: [Geography](../entities/geography.md)  
**Source Field**: theater  
**Data Type**: String

---

## Synonyms

- Sub-Region
- Territory Group
- Geographic Theater
- Sales Theater
- Regional Theater

---

## Related Concepts

- [Geography](../entities/geography.md) - Geography entity containing theater attribute
- [Geography Management](../domains/geography-management.md) - Domain managing geographic territories

---

## Geographic Hierarchy

```
Region (High-Level)
└── Theater (Intermediate)
    └── Country (Detailed)
```

**Example**:
```
Americas (Region)
├── North America (Theater)
│   ├── United States
│   └── Canada
└── Latin America (Theater)
    ├── Brazil
    └── Mexico
```

---

## Business Rules

1. Theater is an intermediate grouping within a region
2. Multiple countries typically belong to a single theater
3. Theater boundaries are defined by sales organization structure
4. Theater assignments may change based on organizational needs
5. Theater is used for sales management and reporting

---

## Common Theater Examples

### Americas Region
- North America
- Latin America
- Caribbean

### EMEA Region
- Western Europe
- Eastern Europe
- Middle East
- Africa

### APJC Region
- Japan
- Greater China
- Southeast Asia
- Australia/New Zealand
- India

---

## Usage Context

Theater is used for:
- Sales territory management
- Regional sales leadership structure
- Performance reporting and analysis
- Quota allocation and planning
- Sales resource allocation
- Regional strategy development

---

## Theater vs Region vs Country

- **Region** - Highest level geographic grouping (Americas, EMEA, APJC)
- **Theater** - Intermediate grouping within region (North America, Western Europe)
- **Country** - Detailed geographic level (United States, Germany)

---

## Related Domains

- [Geography Management](../domains/geography-management.md) - Geographic territory management
- [Sales Analytics](../domains/sales-analytics.md) - Performance by theater
- [Sales Operations](../domains/sales-operations.md) - Theater-based sales organization

---

## Navigation

- [← Back to Glossary Index](./index.md)
- [View Related Entity: Geography →](../entities/geography.md)
- [View Related Domain: Geography Management →](../domains/geography-management.md)
