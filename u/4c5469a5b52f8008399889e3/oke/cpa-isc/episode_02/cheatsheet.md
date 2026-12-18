# Episode 2 Cheat Sheet: Databases, Data Warehouses, and Data Lakes

## Three Storage Architectures — Know Cold

| Architecture | Optimized For | Data Type | Schema | Memory Cue |
|-------------|---------------|-----------|--------|------------|
| **Relational Database** | OLTP (transactions) | Structured, single-source | Schema-on-write | **One system, one schema** |
| **Data Warehouse** | OLAP (analysis) | Structured, multi-source, historical | Schema-on-write (before load) | **Many systems, structured, planned** |
| **Data Lake** | Flexible storage | Structured + semi-structured + unstructured | Schema-on-read (at query time) | **Raw dump, figure it out later** |

> **Mnemonic:** "Database = **D**oes transactions. Warehouse = **W**ell-organized history. Lake = **L**oose, raw, later."

## Relational Database Essentials

| Term | Definition |
|------|-----------|
| **Table (Relation)** | Rows (records) + columns (fields) |
| **Primary Key** | Uniquely identifies each row — no duplicates allowed |
| **Foreign Key** | Field referencing another table's primary key |
| **Normalization** | Reduces redundancy within a database (1NF, 2NF, 3NF) |
| **Referential Integrity** | Foreign keys must always match an existing primary key — no "orphaned records" |

## ETL vs. ELT

| Process | Order | Common In |
|---------|-------|-----------|
| **ETL** (Extract, Transform, Load) | Transform before loading | Traditional data warehousing |
| **ELT** (Extract, Load, Transform) | Transform after loading | Modern cloud / data lake architectures |

## Master Data Management (MDM) vs. Normalization

| | Normalization | Master Data Management (MDM) |
|---|---------------|-------------------------------|
| **Scope** | Within one database | Across multiple systems |
| **Goal** | Reduce redundancy in table design | Single, consistent, authoritative version of core data |
| **Example Fix** | Splitting repeated customer info into its own table | Making sure "Acme Corp" is spelled the same in every system |

## Exam Traps to Avoid

1. **"Data lake requires a predefined schema"** → WRONG. Data lakes use schema-on-read; warehouses use schema-on-write
2. **Normalization and MDM treated as the same thing** → WRONG. Normalization = within one database; MDM = across systems
3. **"Orphaned record" called a normalization issue** → WRONG. That's a referential integrity violation
4. **Data warehouse described as storing unstructured data like images/video** → WRONG. That's a data lake's role
5. **ETL and ELT treated as identical** → WRONG. Order of transform vs. load is reversed

## Key Acronyms

| Acronym | Full Name |
|---------|-----------|
| ETL | Extract, Transform, Load |
| ELT | Extract, Load, Transform |
| OLTP | Online Transaction Processing |
| OLAP | Online Analytical Processing |
| MDM | Master Data Management |
| 1NF / 2NF / 3NF | First / Second / Third Normal Form |
| JSON | JavaScript Object Notation |
| XML | Extensible Markup Language |
| IoT | Internet of Things |

## Homework: Gleim SU 1.2 MCQ Focus Areas

1. Distinguish relational database, data warehouse, and data lake by scenario characteristics
2. Identify normalization and referential integrity concepts and violations
3. Explain the roles of ETL and master data management in data reliability
