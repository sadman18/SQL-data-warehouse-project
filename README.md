# SQL Data Warehouse & Analytics

Portfolio project for building a SQL Server warehouse integrating ERP and CRM CSV data to support business analytics.

## Implementation status
The inspected repository contains database initialization and Bronze-layer DDL/load scripts. Further transformation layers, source datasets, tests and reporting are planned or not present in the inspected tree.

## Structure
- `scripts/init_database.sql`: database initialization.
- `scripts/bronze/ddl_bronze.sql`: Bronze schema definitions.
- `scripts/bronze/proc_load_bronze.sql`: Bronze ingestion procedure.
- `Datasets/`, `docs/`, `tests/`: placeholder directories.

## Getting started
Use an isolated SQL Server development instance. Review all scripts, especially initialization and any drop statements, before execution. Configure local CSV paths and supply approved source datasets. Review initialization, DDL and load scripts in that order; execution has not been verified.

## Planned outcomes
Data cleansing, integrated analytical models, customer behavior, product performance and sales-trend reporting.

## License
[MIT License](LICENSE).

## Author
Syed Sadman Mohammed — data engineering and analytics portfolio.
