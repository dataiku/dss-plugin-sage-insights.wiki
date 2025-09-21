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


![<img src="dataflow_swimlane_annotated.svg" width="1000">](https://github.com/user-attachments/assets/2bfee557-bf41-471a-ad6b-36ec7c0f2f32)
