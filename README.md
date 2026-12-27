# Dipak Thorat

**Data Engineer · Azure & AWS** &nbsp; | &nbsp; **SQL · Python · PySpark · Databricks · Delta Lake** &nbsp; | &nbsp; [LinkedIn](https://www.linkedin.com/in/dipak-thorat-12aug91/)

I build **SQL and PySpark pipelines** that keep banking, retail and payroll reports accurate when files arrive twice, jobs fail or transactions change after close.

**Six projects · 160 local tests passed on 28 December 2026 · 100,000 synthetic rows in the retail SQL benchmark**

[Start with a failed retail load](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/blob/main/src/recovery.py) · [Inspect a late banking correction](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/blob/main/PROJECT_FLOW.md#release-controls) · [Trace a Delta replay](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse/blob/main/PROJECT_FLOW.md#release-controls)

> **Can a ledger balance and still be wrong?** In my [Teradata reconciliation test](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering/blob/main/tests/test_etl.py#L44), I added one cent to one transaction and subtracted one cent from another. The total stayed at **30,582.25**. Comparing individual records flagged **both errors**.

[Azure projects](#azure-projects) · [AWS projects](#aws-projects) · [Performance and reliability](#performance-and-reliability) · [Technical skills](#technical-skills)

## Azure projects

| Project | Engineering decision | GitHub Actions |
|---|---|---|
| **[Azure Banking Data Lakehouse](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse)**<br>[Walkthrough](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/blob/main/PROJECT_FLOW.md) · [Code](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/blob/main/sql/customer_history.sql) | **Preserve customer history.** I use a slowly changing dimension (SCD Type 2) to match each transaction to the segment active on its business date. When an earlier change arrives late, I rebuild the date ranges and update the affected fact records. | [![Pipeline checks](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/actions/workflows/ci.yml) |
| **[Azure Retail Data Migration](https://github.com/thoratdataengineer-gif/azure-retail-data-migration)**<br>[Walkthrough](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/blob/main/PROJECT_FLOW.md) · [Code](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/blob/main/notebooks/lake.py) | **Make retries safe.** The pipeline rereads a 48-hour window to capture late sales. A Delta merge keeps the newest version of each sale, and the checkpoint advances only after record counts and amounts reconcile. | [![Pipeline checks](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/actions/workflows/ci.yml) |
| **[Teradata to Azure Synapse](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering)**<br>[Walkthrough](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering/blob/main/PROJECT_FLOW.md) · [Code](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering/blob/main/src/reconcile.py) | **Reconcile the migration at two levels.** The Synapse procedure checks keys and compares staged facts against a version ledger before publishing both tables together. An independent Python check compares transaction IDs, accounts, dates, types and amounts to catch errors that totals miss. | [![Pipeline checks](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering/actions/workflows/ci.yml) |

## AWS projects

| Project | Engineering decision | GitHub Actions |
|---|---|---|
| **[AWS Databricks Lakehouse](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse)**<br>[Walkthrough](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse/blob/main/PROJECT_FLOW.md) · [Code](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse/blob/main/lakehouse.py) | **Separate file ingestion from transaction updates.** Auto Loader tracks files. A Delta merge uses modification time and sequence to select the latest debit. Delta Change Data Feed identifies the old and new reporting groups. Recomputing both removes obsolete totals without mixing currencies. | [![Data checks](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse/actions/workflows/ci.yml) |
| **[AWS Finance Reconciliation](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation)**<br>[Walkthrough](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation/blob/main/PROJECT_FLOW.md) · [Code](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation/blob/main/events.py) | **Distinguish retries from new data.** The Lambda handler uses the S3 bucket, key and object version to identify a workflow execution. A duplicate notification reuses the same name. Spark validates reference keys. A Step Functions template uses a DynamoDB lock to serialize publication. | [![Data checks](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation/actions/workflows/ci.yml) |
| **[AWS Hadoop Payroll](https://github.com/thoratdataengineer-gif/aws-hadoop-payroll)**<br>[Walkthrough](https://github.com/thoratdataengineer-gif/aws-hadoop-payroll/blob/main/PROJECT_FLOW.md) · [Code](https://github.com/thoratdataengineer-gif/aws-hadoop-payroll/blob/main/silver.sql) | **Keep one payslip per employee per month.** I rank revisions within each pay period so a correction replaces only that month’s values. Spark checks department totals against payslips and an approved reference before writing the release marker. | [![Data checks](https://github.com/thoratdataengineer-gif/aws-hadoop-payroll/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/aws-hadoop-payroll/actions/workflows/ci.yml) |

## Performance and reliability

### When does an index pay for itself?

In the [retail SQL benchmark](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/blob/main/evidence/README.md), I compared two ways to retrieve one store’s monthly sales from **100,000 synthetic rows** in SQLite. Both returned the same counts and amounts across **12 months**.

| Query plan | Median lookup | Index build |
|---|---:|---:|
| Full table scan | 2.8986 ms | None |
| Covering index | **0.0239 ms** | 81.65 ms |

The index saved about **2.87 ms per lookup**. At those timings, about **29 similar lookups** would recover the initial build time, before accounting for storage and ongoing writes. This is a local benchmark for one selective query.

### What happens when the data changes?

| Test or example | Result |
|---|---|
| [Retail · Interrupted load](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/blob/main/src/recovery.py) | The failed load rolled back to **5 sales**. A retry brought the count to **8**. Replaying the file left the count at 8 and revenue at **597.23**. |
| [Banking · Late customer update](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/blob/main/integration/test_delta.py#L78) | Transaction B003 moved from **Standard to Plus** for January 2. The Delta test checked that every transaction still appeared exactly once. |
| [Teradata · Corrected deposit](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering/blob/main/examples/silver.csv) | The two batches produced **33 transactions**. The correction to F001 replaced 4,100.00 with 5,125.00 while keeping a single entry for that deposit. |
| [AWS Databricks · Correction replay](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse/blob/main/check_delta.py) | After two corrections, a replay and an older update, the merge retained **one debit of INR 60,000**. |
| [AWS Finance · Partial retry](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation/blob/main/test_events.py#L33) | In a mocked SQS batch, the handler accepted the valid message and returned **only the malformed message** for retry. |
| [AWS Payroll · Monthly close](https://github.com/thoratdataengineer-gif/aws-hadoop-payroll/blob/main/example.txt) | January Engineering payroll reconciled to **78,000 net** from 88,000 gross and 10,000 in deductions. February remained a separate reporting period. |

## Technical skills

| Area | Tools and techniques |
|---|---|
| **Data engineering** | SQL, Python, PySpark, Apache Spark, Databricks, Delta Lake, Parquet |
| **Pipeline design** | ETL, incremental loads, change data capture (CDC), idempotent retries, Structured Streaming, Auto Loader, Delta Change Data Feed |
| **Data modeling and quality** | Dimensional modeling, star schemas, SCD Type 2, window functions, deduplication, source-to-target reconciliation |
| **Azure** | Azure Data Factory (ADF), Azure Databricks, ADLS Gen2, Azure Synapse Analytics, Azure SQL, Key Vault, self-hosted integration runtime |
| **AWS** | Amazon S3, EMR, Databricks on AWS, Lambda, Step Functions, SQS, SNS, CloudWatch, Redshift |
| **Storage and migration** | SQL Server, Teradata, JDBC, Hadoop, Hive, HDFS, Sqoop, SQLite |
| **Testing and operations** | GitHub Actions, Terraform, Python unittest, Spark execution plans, SQL indexing, [Azure Monitor alerts](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/blob/main/infra/README.md), [CloudWatch alarms](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation/blob/main/infra/README.md) |

*The six projects use synthetic data. The badges link to automated checks in GitHub Actions. Cloud deployment designs and monitoring templates still require validation in managed Azure and AWS environments.*
