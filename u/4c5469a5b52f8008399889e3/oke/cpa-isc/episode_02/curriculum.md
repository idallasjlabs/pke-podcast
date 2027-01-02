---
topic: "CPA ISC — Information Systems and Controls"
episode: 2
bloom_levels: [remember, understand, apply, analyze, evaluate]
prerequisites: ["Episode 1: Information Systems — Components and Architecture"]
channel: oke
exam: CPA
section: ISC
gleim_unit: "1.2"
coverage_type: overview
exam_weight_pct: 100
created: 2026-07-11
---

# Episode 2 Curriculum: Data Management — Databases, Data Warehouses, and Data Lakes

## Episode Overview
**Title:** "CPA ISC Episode 2: Data Management — Databases, Data Warehouses, and Data Lakes"
**Duration:** 20-25 minutes
**Series:** ISC Information Systems & Data Management (Series 1 of 6, Episode 2 of 4)
**Target Audience:** CPA candidate studying with Gleim CPA Review, ISC Discipline section
**Gleim Study Unit:** 1.2 — Data Management
**Exam Section:** Information Systems and Controls (ISC)

## Prerequisites
- Episode 1: The five components of an information system (hardware, software, data, people, processes)
- Understanding of TPS, MIS, and DSS as consumers/producers of data

## Learning Objectives (Bloom's Taxonomy)

### Remember (Knowledge)
- **LO1:** Distinguish relational databases from data warehouses and data lakes

### Understand (Comprehension)
- **LO2:** Explain normalization and referential integrity in relational database design
- **LO4:** Explain how master data management supports data consistency across systems

### Apply (Application)
- **LO3:** Identify the role of ETL (extract, transform, load) processes in data warehousing

### Analyze (Analysis)
- Analyze a scenario to determine whether a relational database, data warehouse, or data lake is the appropriate storage architecture

### Evaluate (Evaluation)
- Assess whether a described data architecture adequately maintains data integrity and consistency for financial reporting purposes

## Episode Arc Structure

### 1. Hook (3-4 minutes)
**Opening Scenario:** "Where Does All This Data Actually Live?"
- Callback to Episode 1: information systems produce data, but where is it stored, and how is it organized so it stays trustworthy?
- Frame the central tension: transactional systems need fast, structured, accurate storage; analytics needs to combine data from many sources, including messy, unstructured data
- Preview: today we cover three storage models — relational databases, data warehouses, and data lakes — plus how data gets moved between them (ETL) and kept consistent (master data management)

### 2. Foundation (5-6 minutes)
**Relational Databases: Tables, Normalization, Referential Integrity**
- Define a relational database: data organized into tables (relations) made up of rows (records/tuples) and columns (fields/attributes)
- Primary key: uniquely identifies each row in a table
- Foreign key: a field in one table that references the primary key of another table, creating relationships between tables
- Normalization: the process of organizing data to reduce redundancy and improve data integrity, typically described through normal forms (1NF, 2NF, 3NF)
- Referential integrity: a rule ensuring that foreign key values always correspond to an existing primary key — you can't reference a customer that doesn't exist
- Why this matters for financial reporting: normalized, referentially-intact databases reduce the risk of inconsistent or orphaned data (e.g., an invoice pointing to a deleted customer record)

### 3. Deep Dive (8-9 minutes)
**From Databases to Warehouses to Lakes**
- Relational databases are optimized for transaction processing (OLTP — online transaction processing): fast, structured, single-source
- Data warehouses: large, centralized repositories that consolidate structured data from multiple operational systems (multiple TPS sources) for reporting and analysis (OLAP — online analytical processing); organized by subject area, historical, read-optimized
- Data lakes: repositories that store vast amounts of raw data in its native format — structured, semi-structured (JSON, XML), and unstructured (text, images, sensor data) — without requiring a predefined schema before storage ("schema-on-read" vs. a warehouse's "schema-on-write")
- ETL (extract, transform, load): the process of extracting data from source systems, transforming it into a consistent format, and loading it into a data warehouse; contrast briefly with ELT (extract, load, transform), common in modern cloud data lake architectures
- Master data management (MDM): the discipline of creating a single, consistent, authoritative source of core business data (customers, vendors, products, chart of accounts) that's shared consistently across multiple systems, preventing the same customer from having three different spellings of their name in three different systems
- Why the CPA cares: data warehouses and lakes are increasingly where auditors perform data analytics; understanding whether data has been properly transformed, validated, and reconciled back to source systems is essential to trusting the output of any analysis run against it

### 4. Application (4-5 minutes)
**MCQ Walkthrough and Exam Strategy**
- Walk through an MCQ distinguishing a data warehouse from a data lake
- Walk through an MCQ on referential integrity and normalization
- Common wrong-answer traps: assuming a data lake requires a predefined schema (it doesn't — that's the warehouse); confusing normalization (organizing within one database) with master data management (consistency across systems)
- Exam tip: "structured, consolidated, historical, used for reporting" = data warehouse; "raw, native format, structured and unstructured, schema-on-read" = data lake

### 5. Synthesis (2-3 minutes)
**Bringing It All Together**
- Relational databases use tables, keys, normalization, and referential integrity to keep transactional data accurate and consistent
- Data warehouses consolidate structured data for analysis; data lakes store raw data of any type without a predefined schema
- ETL moves and transforms data from source systems into a warehouse; master data management keeps core reference data consistent everywhere it's used
- Preview: Episode 3 covers the systems development life cycle (SDLC) — how systems (including databases) get built, tested, and deployed, mapping to Gleim Study Unit 1.3
- Gleim MCQ call-to-action: Study Unit 1.2 MCQs focusing on database vs. warehouse vs. lake distinctions, normalization/referential integrity, and the role of ETL

## Key Concepts

1. **Relational Database** — Data organized into related tables of rows and columns, using primary and foreign keys to establish relationships
2. **Primary Key** — A field (or combination of fields) that uniquely identifies each row in a database table
3. **Foreign Key** — A field in one table that references the primary key in another table, establishing a relationship between the two
4. **Normalization** — The process of structuring a relational database to minimize data redundancy and dependency, typically through normal forms (1NF, 2NF, 3NF)
5. **Referential Integrity** — A database rule ensuring that foreign key values always correspond to a valid, existing primary key value
6. **Data Warehouse** — A centralized, structured repository consolidating data from multiple systems for historical reporting and analysis (OLAP)
7. **Data Lake** — A repository storing raw data — structured, semi-structured, and unstructured — in its native format, without requiring a schema at the time of storage (schema-on-read)
8. **ETL (Extract, Transform, Load)** — The process of extracting data from source systems, transforming it into a consistent format, and loading it into a target system such as a data warehouse
9. **Online Transaction Processing (OLTP)** — Database systems optimized for fast, structured, day-to-day transaction processing
10. **Online Analytical Processing (OLAP)** — Systems optimized for complex queries and analysis across large, historical, consolidated datasets
11. **Master Data Management (MDM)** — The discipline and set of processes for creating a single, consistent, authoritative version of core business data shared across systems

## Skill Progression Pathway

### Entry Level (Prerequisites)
- Understands the five components of an information system and the TPS/MIS/DSS hierarchy from Episode 1

### Exit Level (After This Episode)
- Can distinguish a relational database, data warehouse, and data lake by structure and purpose
- Can explain normalization and referential integrity and why they matter for data accuracy
- Can describe the role of ETL in moving data into a warehouse
- Can explain how master data management keeps data consistent across systems

### Short-Term (After Gleim SU 1.2 MCQs)
- Can answer MCQs on database vs. warehouse vs. lake with 75%+ accuracy
- Can identify normalization/referential integrity violations in a scenario
- Can apply ETL concepts to a data integration scenario

## Free Reference Resources

1. **AICPA CPA Exam Blueprints — ISC Section**
   - https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html
   - Official content specification, including the data management topic area

2. **NIST Big Data Interoperability Framework**
   - https://www.nist.gov/programs-projects/nist-big-data-public-working-group-nbd-pwg
   - Federal reference architecture distinguishing structured, semi-structured, and unstructured data handling

3. **ISACA — Data Governance and Management Resources**
   - https://www.isaca.org/resources/data-privacy
   - Governance perspective on master data management and data integrity controls

4. **NIST Special Publication 800-53 Rev. 5 — Data Integrity Controls**
   - https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final
   - Reference for integrity-related control families applicable to database and data warehouse environments

5. **AICPA — Data and Analytics Resources for the Accounting Profession**
   - https://www.aicpa.org/resources/toolkit/audit-data-analytics
   - AICPA guidance on the growing role of data analytics in the audit, relevant to warehouse/lake use cases

## Assessment Checkpoints

### Knowledge Check (Remember/Understand)
- Can you distinguish a relational database, a data warehouse, and a data lake?
- What is referential integrity, and why does it matter?
- What does ETL stand for, and what does each step do?

### Application Check (Apply/Analyze)
- Given a scenario describing raw sensor data stored without a predefined schema, is that a database, warehouse, or lake?
- How would poor master data management create risk in a company with multiple ERP (enterprise resource planning) instances?

### Exam Readiness Check (Evaluate)
- Can you eliminate wrong answers that describe a data lake as requiring a predefined schema?
- Can you distinguish normalization (within one database) from master data management (across systems)?

## CPA Exam MCQ Themes for Gleim SU 1.2
1. **Database vs. warehouse vs. lake** — Matching the storage architecture to the described characteristics
2. **Normalization and referential integrity** — Identifying violations or benefits in a scenario
3. **ETL and master data management** — Role of each in maintaining consistent, reliable data
