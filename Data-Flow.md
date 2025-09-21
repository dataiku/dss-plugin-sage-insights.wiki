# Entities / Layers

## Distributed Dataiku Designer Nodes
- Each Dataiku Designer Node has a **WORKER project**
- Runs scheduled **scenarios**
- Scenarios call a **Macro** → which gathers **audit logs** + **API data**
- Pushes results → **Central Designer Node**

## Central Dataiku Designer Node
- Hosts **Sage Insight Dashboard Project**
- Contains **BLOB storage: Partitioned Data**
- Organized as `Category/Module/DATETIME/data.parquet`

## Transformation Scenarios (within Sage Insight Dashboard Project)
- Scenarios call a **Macro** → which transforms **Partitioned Data**
- Produces **Base Data** (latest snapshot / rolling calculation)
- Saved in a second BLOB folder: **BASE DATA**

## Streamlit Layer
- Reads **BASE DATA**
- **Current state:** Copies into **DuckDB** inside Docker container
- **Future state:** Option to query directly from **BASE DATA (BLOB)**

## User Experience
- Streamlit runs **SQL queries** on **DuckDB**
- Generates **Metrics + Graphs**



[Data Flow Diagram](https://github.com/user-attachments/assets/e5a8949c-05d2-49e7-af86-fa774ed2fe58)
