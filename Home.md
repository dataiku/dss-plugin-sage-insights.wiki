# Sage Insight Dashboard - Application Summary

The **Sage Insight Dashboard** is a centralized analytics platform designed to aggregate, process, and visualize operational and audit data from multiple distributed **Dataiku Designer Nodes**. Its main goal is to provide a unified view of metrics across an organization while maintaining data integrity and flexibility for analysis.

## Key Intent and Goals

### 1. Centralized Data Aggregation
- Each Designer Node runs scheduled **Worker projects** that collect audit logs and API data.
- Collected data is pushed to a **central Dataiku Designer Node**, ensuring all operational data is consolidated in one location.

### 2. Structured and Accessible Storage
- Raw data from Designer nodes is stored in **partitioned BLOB storage** using the pattern: `Category/Module/DATETIME/data.parquet`.
- Transformation scenarios process this partitioned data to produce **Base Data**, which contains either the latest snapshots or rolling calculations for easier consumption.

### 3. Flexible Analysis Layer
- A **Streamlit application** sits on top of the Base Data, enabling fast querying and visualization.
- Currently, the app copies the Base Data into a **DuckDB instance within a Docker container** for SQL analysis.
- Future versions will allow direct queries against Base Data in BLOB storage, removing the need for local copies and improving efficiency.

### 4. User-Focused Insights
- Through the Streamlit interface, end users can explore data, run SQL queries, and visualize key metrics and trends via interactive graphs.
- This enables faster decision-making and operational oversight across multiple Dataiku environments.

## Overall Purpose
The application is intended to provide a **scalable, auditable, and user-friendly analytics solution** that consolidates distributed operational data, transforms it into usable formats, and delivers actionable insights through an intuitive dashboard interface. It balances centralized data management with flexible, self-service exploration for end users.
