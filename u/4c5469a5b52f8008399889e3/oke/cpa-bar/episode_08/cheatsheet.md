# Episode 8 Cheat Sheet: Activity-Based Costing and Overhead Allocation

## The Cost Hierarchy — Know Cold

| Level | Varies With | Example | Memory Cue |
|-------|-------------|---------|------------|
| **Unit-level** | Each unit produced | Machining | **1 unit = 1 dose of cost** |
| **Batch-level** | Number of batches | Setups | **1 batch = 1 dose, no matter the batch size** |
| **Product-level** | Existence of the product line | Engineering support | **1 product line = 1 dose, forever** |
| **Facility-level** | Nothing product-specific | Plant management, property taxes | **Whole plant, no clean driver** |

> **Memory trick:** "U-B-P-F: Unit, Batch, Product, Facility — the further up, the less it has to do with any single unit made."

## Formula Reference Table

| Formula | Equation |
|---------|----------|
| Traditional overhead rate | Total overhead ÷ Total allocation base (e.g., total DLH) |
| Traditional overhead applied to a product | Product's allocation base usage × Traditional rate |
| ABC activity rate | Activity cost pool total ÷ Total cost driver volume |
| ABC overhead allocated to a product (per activity) | Product's driver quantity × Activity rate |
| Total ABC overhead for a product | Sum of that product's allocated cost across all activity pools |
| Reconciliation check | Total overhead under traditional = Total overhead under ABC (same $, different distribution) |

## Worked Example Quick Reference

### Traditional Costing (single rate, DLH = Direct Labor Hours)
| | Standard (8,000 units) | Custom (2,000 units) |
|---|---|---|
| DLH used | 20,000 | 5,000 |
| Overhead applied ($20/DLH) | $400,000 | $100,000 |
| **Overhead/unit** | **$50.00** | **$50.00** |

### ABC Rates
| Pool | Total Cost | Driver Volume | Rate |
|------|-----------|----------------|------|
| Setups (batch) | $150,000 | 100 setups | $1,500/setup |
| Machining (unit) | $250,000 | 50,000 MH | $5/MH |
| Engineering (product) | $100,000 | 2,000 eng. hrs | $50/eng. hr |

### ABC Allocation
| | Standard | Custom |
|---|---|---|
| Setups (20 / 80) | $30,000 | $120,000 |
| Machining (42,000 / 8,000 MH) | $210,000 | $40,000 |
| Engineering (400 / 1,600 hrs) | $20,000 | $80,000 |
| **Total ABC OH** | **$260,000** | **$240,000** |
| **Overhead/unit** | **$32.50** | **$120.00** |

**Distortion under traditional costing:** Standard over-costed by $17.50/unit; Custom under-costed by $70.00/unit.

## Mnemonics

- **"ABC slices the same pie differently"** — total overhead never changes between traditional and ABC; only the distribution does
- **"High volume gets over-costed, low volume/high complexity gets under-costed"** — the typical traditional-costing distortion pattern
- **"Ask what causes it, not how big it is"** — the cost hierarchy classification rule

## Exam Traps to Avoid

1. **Classifying setup costs as unit-level** → WRONG. Setups are batch-level — cost doesn't depend on units per batch
2. **Allocating a product's overhead using another product's driver quantity** → WRONG. Always use *that specific product's* driver usage
3. **Assuming ABC changes total overhead** → WRONG. ABC only changes the distribution across products, not the total dollar amount
4. **Classifying a cost by dollar size instead of cause** → WRONG. A large facility-level cost is still facility-level; classification depends on what drives it
5. **Assuming ABC is always worth implementing** → WRONG. It's most useful when overhead is a large share of cost and products have diverse consumption patterns — not a universal upgrade

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| BAR | Business Analysis and Reporting |
| ABC | Activity-Based Costing |
| DLH | Direct Labor Hours |
| MH | Machine Hours |

## Homework: Gleim SU 2.4 MCQ Focus Areas

1. Classify costs into the cost hierarchy (unit, batch, product, facility level)
2. Compute ABC rates (cost pool ÷ driver volume) and allocate overhead to a specific product
3. Compare ABC results to traditional costing and explain the direction/cause of distortion
4. Identify when ABC provides the most decision-useful information
