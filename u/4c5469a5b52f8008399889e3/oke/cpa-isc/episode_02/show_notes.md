# Episode 2 Show Notes: Data Management — Databases, Data Warehouses, and Data Lakes

## Episode Summary

Professor Matilda Reyes walks through the three core data storage architectures tested on ISC (Information Systems and Controls): relational databases, data warehouses, and data lakes. The episode covers normalization and referential integrity in relational database design, the ETL (extract, transform, load) process for moving data into a warehouse, and master data management (MDM) for keeping core reference data consistent across systems — all grounded in why data integrity matters for financial reporting and audit data analytics.

**Gleim Study Unit:** 1.2 — Data Management
**Exam Section:** Information Systems and Controls (ISC)

## Key Takeaways

1. **Relational databases** organize data into tables using primary keys (unique row identifiers) and foreign keys (references to other tables)
2. **Normalization** reduces data redundancy within a database; **referential integrity** ensures foreign keys always reference valid, existing primary keys
3. **Data warehouses** consolidate structured data from multiple systems for historical reporting (schema-on-write, OLAP); **data lakes** store raw structured, semi-structured, and unstructured data without a predefined schema (schema-on-read)
4. **ETL (extract, transform, load)** moves and standardizes data from source systems into a warehouse; **ELT** (extract, load, transform) reverses the last two steps and is common in cloud/data lake architectures
5. **Master data management (MDM)** maintains a single, consistent, authoritative version of core business data (customers, vendors, products) across multiple systems

## Key Concepts Explained

### Relational Database Building Blocks
- **Table (Relation):** Rows (records) and columns (fields/attributes)
- **Primary Key:** Uniquely identifies each row
- **Foreign Key:** Field referencing another table's primary key, creating relationships
- **Normalization:** Structuring tables to reduce redundancy (1NF, 2NF, 3NF)
- **Referential Integrity:** Foreign key values must always correspond to an existing primary key value

### Database vs. Warehouse vs. Lake
| | Relational Database | Data Warehouse | Data Lake |
|---|---|---|---|
| **Optimized For** | OLTP (transaction processing) | OLAP (analysis/reporting) | Flexible storage of any data type |
| **Data Type** | Structured, single-source | Structured, consolidated, multi-source | Structured, semi-structured, unstructured |
| **Schema** | Defined (schema-on-write) | Defined before load (schema-on-write) | Defined at query time (schema-on-read) |
| **Use Case** | Day-to-day transaction recording | Historical reporting and analysis | Raw data storage, big data, analytics flexibility |

### ETL vs. ELT
- **ETL (Extract, Transform, Load):** Data is transformed/cleaned before loading into the warehouse — traditional model
- **ELT (Extract, Load, Transform):** Raw data is loaded first (often into a data lake); transformation happens later, closer to query time — common in modern cloud architectures

### Master Data Management (MDM)
MDM creates one authoritative version of core reference data (customers, vendors, products, chart of accounts) shared consistently across all systems that use it — preventing the same entity from appearing inconsistently (e.g., "Acme Corp" vs. "ACME Corporation") in different systems.

## Exam Tips

- **"Structured, consolidated, historical, used for reporting"** → data warehouse
- **"Raw, native format, structured and unstructured, no schema before storage"** → data lake
- Normalization = redundancy reduction **within one database**; MDM = consistency **across multiple systems** — don't conflate the two
- An "orphaned record" (foreign key with no matching primary key) is a referential integrity violation, not a normalization issue

## MCQ Practice Themes (Gleim SU 1.2)

1. Distinguishing relational database, data warehouse, and data lake by characteristics described in a scenario
2. Identifying normalization and referential integrity concepts (and violations)
3. Understanding the roles of ETL and master data management in data reliability

## References

- [AICPA CPA Exam Blueprints — ISC Section](https://www.aicpa.org/becomeacpa/cpaexam/examinationcontent.html)
- [NIST Big Data Interoperability Framework](https://www.nist.gov/programs-projects/nist-big-data-public-working-group-nbd-pwg)
- [ISACA — Data Governance and Management Resources](https://www.isaca.org/resources/data-privacy)
- [NIST Special Publication 800-53 Rev. 5 — Data Integrity Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final)
- [AICPA — Data and Analytics Resources for the Accounting Profession](https://www.aicpa.org/resources/toolkit/audit-data-analytics)

## Next Episode

**Episode 3:** Systems Development Life Cycle (SDLC) — waterfall vs. Agile methodologies, user acceptance testing, and change management controls (Gleim SU 1.3)
