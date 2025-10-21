# ELT Pipeline (Snowflake + dbt + Airflow on Astro)

A simple ELT project that loads flat files into **Snowflake**, builds analytics models with **dbt**, and schedules everything with **Airflow (Astronomer)**.

---

## What It Does
1. **Load**: Ingest files from a Snowflake **stage** into `RAW` tables (`COPY INTO` or Snowpipe).
2. **Transform**: Run **dbt** to build `staging → intermediate → marts`.
3. **Validate**: Run **dbt tests** (e.g., `not_null`, `unique`, `relationships`).

---

## Tech Stack
- **Airflow (Astronomer Runtime)**
- **Snowflake** (Warehouse, Database, Schemas, Stage)
- **dbt-snowflake**
- **Python**

---

## Prerequisites
- Snowflake account with:
  - Role (e.g., `SYSADMIN`)
  - Warehouse (e.g., `COMPUTE_WH`)
  - Database (e.g., `ANALYTICS`)
  - Schemas: `RAW`, `STG`, `INT`, `MART`
  - External/Internal **Stage** (e.g., `@RAW_STAGE`)
- Astronomer CLI installed: `pip install astro` (or follow Astronomer docs)
- Python 3.10+

---

## Quick Start

### 1) Clone & Install
```bash
git clone https://github.com/<your-username>/elt-snowflake-dbt-astro.git
cd elt-snowflake-dbt-astro
pip install -r requirements.txt
```

### 2) Configure Local Credentials
Create `.env` (do **not** commit):
```env
SNOWFLAKE_ACCOUNT=xxxxxx
SNOWFLAKE_USER=your_user
SNOWFLAKE_PASSWORD=your_password
SNOWFLAKE_ROLE=SYSADMIN
SNOWFLAKE_WAREHOUSE=COMPUTE_WH
SNOWFLAKE_DATABASE=ANALYTICS
SNOWFLAKE_SCHEMA=RAW
RAW_STAGE_NAME=RAW_STAGE
LOAD_METHOD=COPY     # or SNOWPIPE
```

> Tip: Use `airflow_settings.yaml` to preload Connections/Variables for local dev.

### 3) Start Airflow (Astro)
```bash
astro dev start
# Airflow UI → http://localhost:8080
```

### 4) Land a File on Your Stage
Upload a CSV/Parquet to your stage path (example):
```
@RAW_STAGE/customers/2025-08-24/customers.csv
```

### 5) Run the DAG
In Airflow UI, trigger **`elt_snowflake_dag`**  
(Tasks: load from stage → `dbt run` → `dbt test`)

---

## Running dbt Locally (Optional)
```bash
dbt debug
dbt run
dbt test
```

Ensure `profiles.yml` uses environment variables:
```yaml
# dbt/warehouse/profiles.yml (example)
elt_snowflake:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: "{{ env_var('SNOWFLAKE_ACCOUNT') }}"
      user: "{{ env_var('SNOWFLAKE_USER') }}"
      password: "{{ env_var('SNOWFLAKE_PASSWORD') }}"
      role: "{{ env_var('SNOWFLAKE_ROLE') }}"
      warehouse: "{{ env_var('SNOWFLAKE_WAREHOUSE') }}"
      database: "{{ env_var('SNOWFLAKE_DATABASE') }}"
      schema: "{{ env_var('SNOWFLAKE_SCHEMA') }}"
      threads: 4
      client_session_keep_alive: false
```

---

## Minimal File Structure
```
.
├─ dags/
│  └─ elt_snowflake_dag.py        # COPY INTO / Snowpipe → dbt run → dbt test
    └─ dbt/
      └─ jdata_pipeline/
         ├─ models/
         │  ├─ staging/              # STG_* models
         │  ├─ intermediate/         # INT_* models
         │  └─ marts/                # DIM_*, FCT_* models
         └─ profiles.yml
├─ sql/                           # optional: COPY templates, stage DDL
├─ airflow_settings.yaml          # optional: local Connections/Variables
├─ requirements.txt
└─ .env
```

---

## Example COPY (Used by the DAG)
```sql
COPY INTO RAW.CUSTOMERS
FROM @RAW_STAGE/customers/
FILE_FORMAT = (TYPE = 'CSV' FIELD_OPTIONALLY_ENCLOSED_BY='"' SKIP_HEADER=1)
ON_ERROR = 'CONTINUE';
```

> Set `LOAD_METHOD=SNOWPIPE` to call `ALTER PIPE ... REFRESH` instead (if you’ve configured a pipe).

---

## Tips & Troubleshooting
- **COPY fails**: verify stage name, file format, permissions, and path.
- **dbt fails**: run `dbt debug`, confirm `profiles.yml` and env vars; check role/warehouse access.
- **Ports in use**: stop conflicts or change ports in `astro.config.yaml`.
- **Secrets**: never commit `.env`; use Astronomer Deployment env vars in prod.

---


