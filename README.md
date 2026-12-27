# Dipak Thorat

**Data Engineer · Azure & AWS**  |  [LinkedIn](https://www.linkedin.com/in/dipak-thorat-12aug91/)

I build data pipelines in Python, SQL and PySpark. I test whether a pipeline can recover after a failed load, reconcile individual records and correct historical reports when source data arrives late.

**Start with the retail recovery demo.** Five sales survive a simulated failure. A retry brings the count to eight. Replaying the file leaves it at eight. [Run the demo](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/blob/main/src/recovery.py).

## Azure

| Project | What to look for | Evidence |
|---|---|---|
| [Banking lakehouse](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse) | Apply a late customer segment change to the right transactions using effective dates. | [SCD Type 2](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/blob/main/sql/customer_history.sql) · [![CI](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/actions/workflows/ci.yml) |
| [Teradata to Synapse](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering) | Find offsetting errors that a grand total misses by comparing individual ledger entries. | [Reconciliation](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering/blob/main/src/reconcile.py) · [![CI](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering/actions/workflows/ci.yml) |
| [Retail migration](https://github.com/thoratdataengineer-gif/azure-retail-data-migration) | Roll back an interrupted load and retry without duplicating sales. | [Recovery](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/blob/main/src/recovery.py) · [![CI](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/actions/workflows/ci.yml) |

## AWS

| Project | What to look for | Evidence |
|---|---|---|
| [Databricks lakehouse](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse) | Correct a debit from 50,000 to 60,000 and refresh customer totals by currency. | [Delta merge](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse/blob/main/lakehouse.py) · [![CI](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse/actions/workflows/ci.yml) |
| [Financial reporting](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation) | Handle duplicate S3 notifications and check account and customer keys before aggregation. | [Event handler](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation/blob/main/events.py) · [![CI](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation/actions/workflows/ci.yml) |
| [Hadoop payroll](https://github.com/thoratdataengineer-gif/aws-hadoop-payroll) | Reconcile monthly gross pay, deductions and net pay by department. | [Payroll SQL](https://github.com/thoratdataengineer-gif/aws-hadoop-payroll/blob/main/gold.sql) · [![CI](https://github.com/thoratdataengineer-gif/aws-hadoop-payroll/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/aws-hadoop-payroll/actions/workflows/ci.yml) |

## Explore the evidence

[Compare two SQL plans](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/tree/main/evidence) on 100,000 synthetic rows. The experiment checks the result before comparing timings and reports the cost of building the index.

[Inspect a failure alarm](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation/tree/main/infra) or [trace a late customer correction](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/blob/main/integration/test_delta.py). Each project links to its own GitHub Actions history.

## Tools and testing

- **Data engineering** · Python, SQL, PySpark, Delta Lake, Parquet, dimensional modeling and incremental loads
- **Azure** · Data Factory, ADLS Gen2, Azure Databricks and Synapse Analytics
- **AWS** · S3, Lambda, SQS, Step Functions, EMR and Databricks on AWS

The examples use synthetic records. GitHub Actions runs local Python and SQLite tests, Spark checks and Azure project Delta integration tests. Cloud deployment and managed service configuration are documented separately and require environment validation.
