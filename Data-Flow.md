# Entities / Layers

## Distributed Dataiku Designer Nodes
- Each has a **WORKER project**
- Runs scheduled **scenarios**
- Scenarios call a **Macro** → gather **audit logs** + **API data**
- Pushes results → **Central Designer Node**

## Central Dataiku Designer Node
- Hosts **Sage Insight Dashboard Project**
- Contains **BLOB storage: Partitioned Data**
- Organized as `Category/Module/DATETIME/data.parquet`

## Transformation Scenarios (within Sage Insight)
- Macro transforms **Partitioned Data**
- Produces **Base Data** (latest snapshot / rolling calculation)
- Saved in another BLOB folder: **BASE DATA**

## Streamlit Layer
- Reads **BASE DATA**
- **Current state:** Copies into **DuckDB** inside Docker container
- **Future state:** Option to query directly from **BASE DATA (BLOB)**

## User Experience
- Streamlit runs **SQL queries** on **DuckDB**
- Generates **Metrics + Graphs**


![dataflow_swimlane_annotated](https://github.com/user-attachments/assets/2bfee557-bf41-471a-ad6b-36ec7c0f2f32)
