# FinBank (Neo Bank): Metadata-Driven Data Engineering Pipeline on Databricks

An end-to-end, metadata-driven data engineering project for a digital bank (**Neo Bank**), built on the **Databricks Free Edition**. It covers the full data lifecycle: ingestion, transformation, orchestration, governance, and consumption.

## Business Problem

A bank needs to process large volumes of data from multiple sources, including **SQL Server** and **Azure Blob Storage**. Hard-coded pipelines are hard to scale and maintain, so this project uses a metadata-driven framework where configuration tables control what gets loaded and how.

## Architecture

```mermaid
flowchart LR
    A[SQL Server<br/>JDBC] --> C
    B[Azure Blob Storage<br/>Auto Loader] --> C
    M[(Metadata tables<br/>parameters, watermarks, audit)] -.drives.-> C
    S[Secret Scopes] -.credentials.-> C
    C[(Bronze)] --> D[(Silver)]
    D --> E[(Gold<br/>business KPIs)]
    E --> F[Databricks Dashboard]
    E --> G[Genie workspace]
    H[Databricks Jobs<br/>nested, parameter-driven tasks] -.orchestrates.-> C
    H --> I[Email notifications]
    U[Unity Catalog] -.governance.-> E
```

## Key Features

- **Metadata-driven framework** with tables for parameters, watermarks, and auditing
- **Reusable ingestion notebooks** for SQL Server (JDBC) and Azure Blob Storage (Auto Loader)
- **Incremental loading** using a watermark table
- **Medallion Architecture** (Bronze, Silver, Gold)
- **Gold-layer transformations** that derive business KPIs
- **Orchestration** with Databricks Jobs using nested, parameter-driven tasks
- **Secure credentials** using Databricks Secret Scopes
- **Governance** with Unity Catalog
- **Automated email notifications** for pipeline monitoring
- **Consumption** through a custom Databricks Dashboard and a Genie workspace for natural-language querying

## Tech Stack

| Area | Tools |
|---|---|
| Platform | Databricks (Free Edition) |
| Processing | PySpark, SQL, Delta Lake |
| Ingestion | JDBC, Auto Loader |
| Sources | SQL Server, Azure Blob Storage |
| Orchestration | Databricks Jobs / Workflows |
| Security | Secret Scopes, Unity Catalog |
| Consumption | Databricks Dashboards, Genie |
| DevOps | Git, GitHub |

## Metadata Framework

| Table | Purpose |
|---|---|
| Parameters | Defines sources, targets, and load settings for each dataset |
| Watermark | Tracks the last loaded value so each run picks up only new data |
| Audit | Logs pipeline run status for monitoring and troubleshooting |

## Data Flow

1. **Ingest**: Notebooks read the metadata tables and load data from SQL Server (JDBC) and Blob Storage (Auto Loader) into Bronze.
2. **Refine**: Data is cleaned and standardized into Silver.
3. **Aggregate**: Gold tables compute business KPIs.
4. **Orchestrate**: Databricks Jobs run the notebooks as nested, parameter-driven tasks.
5. **Consume**: Users explore results in the Dashboard or ask questions in plain English via Genie.
6. **Monitor**: Email notifications report pipeline outcomes.

## Repository Structure

> Update this section to match your repo.

```
FIN_BANK/
├── notebooks/
│   ├── setup/         # Metadata and framework setup
│   ├── ingestion/     # JDBC and Auto Loader notebooks
│   ├── silver/
│   └── gold/          # KPI transformations
├── jobs/              # Job / workflow definitions
├── dashboards/
└── README.md
```

## Setup

1. Sign up for the [Databricks Free Edition](https://www.databricks.com/learn/free-edition).
2. Create a Unity Catalog catalog and schemas for Bronze, Silver, and Gold.
3. Create Secret Scopes for the SQL Server and Blob Storage credentials.
4. Run the setup notebooks to create the parameter, watermark, and audit tables.
5. Run the ingestion notebooks, then the Silver and Gold notebooks.
6. Create the Databricks Job with nested tasks and enable email notifications.
7. Build the Dashboard and Genie workspace on the Gold tables.

## Author

**Balaji Varadarajan**, Azure Data Engineer
[LinkedIn](https://www.linkedin.com/in/balaji-varadarajan-684762220) | vnkrbalaji@gmail.com

## Acknowledgements

Built while following a tutorial by Narender Kumar on metadata-driven pipelines with the Databricks Free Edition.
