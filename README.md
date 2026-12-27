# Dipak Thorat

**Azure Data Engineer** · [Connect on LinkedIn](https://www.linkedin.com/in/dipak-thorat-12aug91/)

I work on data migration, ETL development and data validation across banking, finance and retail. My projects explore how to recover failed loads, reconcile transactions and keep historical reports accurate when data arrives late.

## Selected projects

| Project | Engineering decision | Evidence |
|---|---|---|
| [Banking lakehouse](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse) | Use effective dates to assign a transaction to the correct customer segment. | [SCD Type 2 SQL](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/blob/main/sql/customer_history.sql) · [9 tests](https://github.com/thoratdataengineer-gif/azure-banking-data-lakehouse/blob/main/examples/test-results.txt) |
| [Teradata to Azure Synapse](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering) | Compare individual transactions to catch errors that cancel out in the total. | [Ledger comparison](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering/blob/main/src/reconcile.py) · [13 tests](https://github.com/thoratdataengineer-gif/teradata-azure-data-engineering/blob/main/examples/test-results.txt) |
| [Retail sales migration](https://github.com/thoratdataengineer-gif/azure-retail-data-migration) | Advance the watermark only after a successful load and retry without double counting. | [Recovery drill](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/blob/main/src/recovery.py) · [12 tests](https://github.com/thoratdataengineer-gif/azure-retail-data-migration/blob/main/examples/test-results.txt) |

**Try the retail demo first.** A simulated failure leaves five sales in the warehouse. A retry brings the count to eight, and replaying the same file leaves it unchanged. [Run it locally](https://github.com/thoratdataengineer-gif/azure-retail-data-migration#run-locally) with Python 3.10 or later.

Each project uses synthetic data. The Python and SQLite demos run locally and in GitHub Actions. The Azure pipelines, PySpark notebooks and deployment templates are reference implementations awaiting cloud validation.

## Technical skills

| Area | Tools and methods |
|---|---|
| Data integration | Azure Data Factory, self-hosted integration runtime, JDBC, incremental loading |
| Programming | Python, SQL, PySpark, Spark SQL |
| Processing and storage | Azure Databricks, ADLS Gen2, Delta Lake, Parquet |
| Architecture | Medallion architecture, lakehouse design, dimensional modeling |
| Databases and warehousing | SQL Server, Teradata, Azure SQL, Azure Synapse Analytics |
| Data quality | Source-to-target reconciliation, schema validation, deduplication, replay testing |
| Security and governance | Azure Key Vault, managed identities, Unity Catalog |
| Delivery | Git, GitHub Actions, Jenkins, ARM templates |
