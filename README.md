# Dipak Thorat

**Data Engineer · Azure & AWS** &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/dipak-thorat-12aug91/)

I build data pipelines with **Python, SQL and PySpark** for banking, retail and payroll. My projects focus on recovering failed loads, reconciling financial records and keeping reports accurate when corrections arrive late.

> **How do you retry a failed load without counting sales twice?**<br>
> In my [retail recovery walkthrough](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/blob/main/PROJECT_FLOW.md), an interrupted load leaves five sales in the warehouse. A retry brings the count to eight. Replaying the same file keeps it at eight, with the total unchanged at **597.23**.

## Azure projects

| Project | Engineering decision | Explore | Build status |
|---|---|---|---|
| [Banking lakehouse](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse) | Use SCD Type 2 to assign each transaction to the customer segment in effect on its business date. | [Flow](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/blob/main/PROJECT_FLOW.md) · [Code](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/blob/main/sql/customer_history.sql) | [![Pipeline checks](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/actions/workflows/ci.yml) |
| [Teradata to Synapse](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering) | Compare ledger entries by ID to catch two one-cent errors that cancel out in the total. | [Flow](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering/blob/main/PROJECT_FLOW.md) · [Code](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering/blob/main/src/reconcile.py) | [![Pipeline checks](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering/actions/workflows/ci.yml) |
| [Retail migration](https://github.com/thoratdataengineer-gif/azure-retail-data-migration) | Advance the load checkpoint only after sales counts and amounts reconcile. | [Flow](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/blob/main/PROJECT_FLOW.md) · [Code](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/blob/main/src/recovery.py) | [![Pipeline checks](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/actions/workflows/ci.yml) |

## AWS projects

| Project | Engineering decision | Explore | Build status |
|---|---|---|---|
| [Databricks lakehouse](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse) | Merge a corrected INR debit into Delta Lake and recalculate daily spending separately for each currency. | [Flow](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse/blob/main/PROJECT_FLOW.md) · [Code](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse/blob/main/lakehouse.py) | [![Data checks](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/aws-databricks-lakehouse/actions/workflows/ci.yml) |
| [Financial reporting](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation) | Use the S3 object version to distinguish a duplicate notification from a new file revision. | [Flow](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation/blob/main/PROJECT_FLOW.md) · [Code](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation/blob/main/events.py) | [![Data checks](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation/actions/workflows/ci.yml) |
| [Hadoop payroll](https://github.com/thoratdataengineer-gif/aws-hadoop-payroll) | Key payslips by employee and month so a February payment preserves January payroll. | [Flow](https://github.com/thoratdataengineer-gif/aws-hadoop-payroll/blob/main/PROJECT_FLOW.md) · [Code](https://github.com/thoratdataengineer-gif/aws-hadoop-payroll/blob/main/gold.sql) | [![Data checks](https://github.com/thoratdataengineer-gif/aws-hadoop-payroll/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thoratdataengineer-gif/aws-hadoop-payroll/actions/workflows/ci.yml) |

## Performance and reliability

- **[SQL query plans](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/blob/main/evidence/README.md)** · On 100,000 synthetic rows in SQLite, a covering index reduced the median lookup time from 2.90 ms to 0.024 ms. Building it took 81.65 ms. Both plans returned the same 12 groups.
- **[Delta Lake integration test](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/blob/main/integration/test_delta.py)** · Follow a late customer correction and check that each transaction still appears exactly once.
- **[Monitoring design](https://github.com/thoratdataengineer-gif/aws-finance-reconciliation/blob/main/infra/README.md)** · Review how the finance workflow would report failures to CloudWatch.

**Azure** · Data Factory, ADLS Gen2, Azure Databricks, Synapse Analytics<br>
**AWS** · S3, Lambda, SQS, Step Functions, EMR, Databricks on AWS

*These projects use synthetic data. Each badge links to the latest workflow runs on GitHub Actions. The cloud architectures are documented designs awaiting validation in managed environments.*
