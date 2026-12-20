---
title: Coverage Level
type: glossary
description: Service or support coverage level provided under contract
resource: glossary
tags: [okf, glossary, coverage-level, service, support, contract]
timestamp: 2026-07-28T00:00:00Z
---

# Coverage Level

## Business Definition

Coverage Level represents the service or support coverage level provided under a contract. It defines the tier of support services, response times, availability, and service commitments included in a customer's contract or service agreement.

---

## Business Meaning

Coverage Level indicates:
- Support service tier
- Response time commitments
- Service availability (hours of coverage)
- Priority for issue resolution
- Access to support resources
- Service level agreement (SLA) terms

---

## Technical Mapping

**Source Entity**: [Contract](../entities/contract.md)  
**Source Field**: coverage_level  
**Data Type**: String

---

## Synonyms

- Support Level
- Service Level
- Support Tier
- Service Tier
- SLA Level

---

## Related Concepts

- [Contract](../entities/contract.md) - Contract entity containing coverage level attribute
- [Contract Management](../domains/contract-management.md) - Domain managing contract terms

---

## Common Coverage Levels

### Standard Tiers
- **Basic Support** - Standard business hours support (8x5)
- **Standard Support** - Extended hours support (12x5 or 16x5)
- **Premium Support** - 24x7 support with faster response times
- **Enterprise Support** - 24x7 support with dedicated resources
- **Mission Critical Support** - Highest priority with guaranteed response times

### Service Characteristics by Level

**Basic Support**:
- Business hours coverage (8am-5pm, Monday-Friday)
- Standard response times
- Email and phone support
- Community resources

**Standard Support**:
- Extended hours coverage
- Faster response times
- Priority routing
- Online resources

**Premium Support**:
- 24x7 coverage
- Fast response times
- Priority escalation
- Technical account manager

**Enterprise Support**:
- 24x7 coverage
- Fastest response times
- Dedicated support engineer
- Proactive monitoring
- Executive escalation

**Mission Critical Support**:
- 24x7x365 coverage
- Immediate response
- Dedicated team
- On-site support option
- Custom SLA terms

---

## Business Rules

1. Coverage level is defined in the contract
2. Higher coverage levels command premium pricing
3. Coverage level determines support response times
4. Service availability varies by coverage level
5. Coverage level may be upgraded during contract term

---

## Impact on Business

Coverage Level affects:
- **Response Time** - How quickly support responds to issues
- **Availability** - Hours when support is available
- **Resources** - Access to specialized support resources
- **Priority** - Queue priority for issue resolution
- **Cost** - Premium for higher coverage levels

---

## Usage Context

Coverage Level is used for:
- Support ticket routing and prioritization
- SLA compliance monitoring
- Contract pricing and packaging
- Customer success planning
- Resource allocation for support teams
- Escalation path determination

---

## SLA Components by Coverage Level

- **Response Time** - Time to initial response
- **Resolution Time** - Target time to resolve issues
- **Availability** - Hours of coverage (8x5, 24x7, etc.)
- **Channels** - Available support channels (phone, email, chat)
- **Escalation** - Escalation procedures and contacts

---

## Related Metrics

- Support Ticket Volume by Coverage Level
- Response Time Compliance by Level
- Resolution Time by Level
- Customer Satisfaction by Coverage Level
- Revenue by Coverage Level

---

## Related Domains

- [Contract Management](../domains/contract-management.md) - Commercial agreements and service coverage
- [Revenue Management](../domains/revenue-management.md) - Revenue by coverage level
- [Customer Management](../domains/customer-management.md) - Customer service relationships

---

## Navigation

- [← Back to Glossary Index](./index.md)
- [View Related Entity: Contract →](../entities/contract.md)
- [View Related Domain: Contract Management →](../domains/contract-management.md)
