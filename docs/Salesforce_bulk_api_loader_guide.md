# Salesforce Bulk API 2.0 Loader — Setup & Run Guide

Complete, ordered runbook for the **Salesforce Bulk API 2.0 loader** in this project: loads rows from a Unity Catalog gold view into a Salesforce `Weather__c` object via **upsert** (idempotent, no duplicates), and logs **every record outcome** back to Databricks.

- Notebook: `notebooks/Salesforce_bulk_api_loader`
- Salesforce API version: `v62.0`
- Source: `{catalog}.gold.sf_weather_out` → Target: Salesforce object `Weather__c`
- Audit log: `{catalog}.gold.sf_weather_load_log`

---

## Phase 1 — Salesforce org setup (one-time)

### 1.1 Create / verify the custom object and fields on `Weather__c`

Object Manager → **Weather** → **Fields & Relationships**. Required custom fields (lowercase API names — confirm with a field describe call if unsure):

| Field label | API name | Type | Notes |
| --- | --- | --- | --- |
| Weather_Name | `Name` | Text(80) | Standard name field, label configured |
| city_name | `city_name__c` | Text Area(255) | |
| has_rain | `has_rain__c` | Checkbox | |
| rain_probability | `rain_probability__c` | Number(15,3) | |
| city_key | `city_key__c` | **Text(255), External ID ✅, Unique ✅** | The upsert match key: `<city>-<date>` |

⚠️ **Gotcha:** the External ID field must be data type **Text**, NOT **Text Area**. Salesforce does not offer the *Unique* / *External ID* checkboxes for Text Area fields and they cannot be converted — the field must be deleted and recreated as Text.

The checkboxes live on **Step 3 (field-level security)** of the wizard, scrolled to the bottom below the profile list. They can also be set afterwards: open the field → **Edit** → General Options.

Field-level security: the integration user's profile must have the new field **Visible ✅, Read-Only ❌** (editable).

### 1.2 Create the integration app (External Client App) with client-credentials flow

1. Setup → App Manager → new **External Client App** (e.g. named `databricks`).
2. Enable **Client Credentials Flow**.
3. Set **Run As** user (the integration user the API calls execute as).
4. **IP Relaxation**: relax (disable IP restrictions) for the app — otherwise calls from Databricks serverless IPs are blocked.
5. Callback URL: `https://login.salesforce.com/services/oauth2/success` and OAuth Start URL `https://login.salesforce.com/services/oauth2/authorize`.
6. OAuth scope: `api` is sufficient (plus the usual `refresh_token, offline_access` defaults if prompted).
7. Note the **Consumer Key** (client id) and **Consumer Secret** (client secret).

### 1.3 Store credentials in Databricks secrets (one-time)

Secrets are managed via CLI/API only (there is no Secrets UI). From a machine with Databricks CLI v1.x installed and authenticated:

```
databricks secrets create-scope salesforce
databricks secrets put-secret salesforce instance_url --text "<your-org-my-domain-url>"   # e.g. https://<org>.my.salesforce.com
databricks secrets put-secret salesforce client_id --text "<consumer-key>"
databricks secrets put-secret salesforce client_secret --text "<consumer-secret>"
databricks secrets list salesforce   # verify all three keys exist
```

Notes:
- Use the org's **My Domain URL** (`...my.salesforce.com`). The browser URL (`...lightning.force.com`) does **not** work for API calls.
- Never paste secret values in chat, tickets, or the notebook itself.

---

## Phase 2 — Data preparation in Unity Catalog

### 2.1 Silver table

`{catalog}.silver.forecast_daily_calendar_imperial` — daily forecast per city. Natural key: `(city_name, country_code, date)`. Populated by the silver upsert job (`Forecast_silver_upsert_workflow`).

### 2.2 Gold view (includes the key ingredient: `date`)

The loader builds the Salesforce external-ID key from **city + date**, so the view must expose `date`:

```sql
CREATE OR REPLACE VIEW {catalog}.gold.sf_weather_out AS
SELECT 'bharat' AS weather_name,
       city_name,
       has_rain,
       rain_probability,
       'krishna' AS record_owner,
       date
FROM {catalog}.silver.forecast_daily_calendar_imperial;
```

Validation done: 750 rows, `city_name + date` gives 750 distinct keys (unique — safe as an External ID). `weather_name` is constant across rows, so **city alone is not a valid key** (each city repeats per forecast date).

---

## Phase 3 — The notebook (8 cells)

| # | Cell | What it does |
| --- | --- | --- |
| 1 | Title | Overview markdown |
| 2 | **Parameters** | Widgets: `catalog` (default `click_dev`), `sf_object` (default `Weather__c`), `operation` (default **`upsert`**), `external_id_field` (default `city_key__c`). Derives `SOURCE_TABLE = {catalog}.gold.sf_weather_out` and `LOG_TABLE = {catalog}.gold.sf_weather_load_log` |
| 3 | Credentials | Reads `instance_url`, `client_id`, `client_secret` from secret scope `salesforce` |
| 4 | **Extract view to CSV** | Reads the gold view, applies `FIELD_MAP`, builds `city_key = city_name + "-" + date`, converts to CSV payload |
| 5 | Authenticate | POST to `/services/oauth2/token`, `grant_type=client_credentials` |
| 6 | Create ingest job | POST `/services/data/v62.0/jobs/ingest`; adds `externalIdFieldName` when upserting |
| 7 | Upload CSV | PUT payload to `contentUrl` (**must resolve relative URLs against `INSTANCE_URL`**, and must send `Content-Type: text/csv`) → PATCH job state `UploadComplete` |
| 8 | **Poll results & log** | Polls job state, then fetches `successfulResults`, `failedResults`, `unprocessedrecords` and appends **every** record outcome to the log table |

### Field map (source column → Salesforce API name)

| Source column | Salesforce field |
| --- | --- |
| `weather_name` | `Name` |
| `city_name` | `city_name__c` |
| `has_rain` | `has_rain__c` |
| `rain_probability` | `rain_probability__c` |
| `city_key` (= `<city>-<date>`) | `city_key__c` (external ID) |
|

`record_owner` is **not loaded** — no matching field on the object (`Owner` is a standard User lookup). Options: leave it out, or create a `record_owner__c` field and extend the map.

### Log table schema (`{catalog}.gold.sf_weather_load_log`)

| Column | Meaning |
| --- | --- |
| `load_timestamp` | UTC time of the load |
| `sf_job_id` | Salesforce Bulk API job id |
| `sf_object` / `operation` | Target object and operation |
| `status` | `SUCCEEDED` / `FAILED` / `UNPROCESSED` / `JOB_FAILED` |
| `sf_id` | Salesforce record id (null for failed inserts) |
| `error` | Exact Salesforce error message, when applicable |
| `record` | Original record payload as JSON |

Note: the poll cell writes with an **explicit schema** — without it, schema inference fails when the `error` column is all-null (the zero-failures case).

---

## Phase 4 — Running a load (in order)

1. Attach the notebook to compute and run cells in order: **Parameters → Credentials → Extract → Authenticate → Create job → Upload → Poll**.
2. Verify in cell outputs: rows extracted (750), authentication success, job id, `Upload complete`, final `JobComplete` with processed/failed counts.
3. Query the log table afterwards, e.g. counts by `status`, failures with their errors, or re-submission candidates:

```sql
SELECT status, COUNT(*) FROM click_dev.gold.sf_weather_load_log GROUP BY status;
SELECT * FROM click_dev.gold.sf_weather_load_log WHERE status <> 'SUCCEEDED';
```

### Upsert semantics (why no duplicates)

Every run matches on `city_key__c` (`<city>-<date>`): existing records are **updated in place**, new city/dates are inserted. Re-running the notebook is safe and idempotent.

### Migration / cutover lesson

Records inserted *before* the external ID field existed have no key and would be duplicated by an upsert (nothing to match). Before the first upsert, **delete the keyless records** first (query `SELECT Id FROM Weather__c WHERE city_key__c = null`, then a Bulk API `delete` job with a CSV of Ids). If a delete pass reports `ENTITY_IS_DELETED` failures, they are harmless — the records were already deleted by a parallel/earlier job.

---

## Phase 5 — Multi-environment reuse

The notebook is environment-parameterized via the `catalog` widget:

| Env | Run with | Reads | Writes log to |
| --- | --- | --- | --- |
| dev | `catalog=click_dev` (default) | `click_dev.gold.sf_weather_out` | `click_dev.gold.sf_weather_load_log` |
| uat | `catalog=click_uat` | `click_uat.gold.sf_weather_out` | `click_uat.gold.sf_weather_load_log` |
| prod | `catalog=click_prod` | `click_prod.gold.sf_weather_out` | `click_prod.gold.sf_weather_load_log` |

Caveats:
1. **Order matters**: an env's silver → gold tables must exist before running the loader there (e.g. `click_uat` starts empty).
2. **One Salesforce org for all envs**: `Weather__c` is shared. Identical data across envs is harmless (same keys → in-place updates); divergent test data means last-run-wins. Each env's log table records what that env loaded.
3. Secrets scope `salesforce` is workspace-level — same credentials for all envs.

---

## Phase 6 — Automation (next step, not yet done)

To schedule the loader after the daily silver upsert:

1. Add the notebook as a second task in `resources/forecast_silver_upsert.job.yml` (depends on the silver upsert task).
2. Parameterize per DAB target: pass `catalog` = `click_dev` / `click_uat` / `click_prod` in `databricks.yml` under each target's job parameters.
3. Deploy with `databricks bundle deploy -t <target>`; schedule stays `0 45 15 * * ?` Asia/Calcutta (currently PAUSED — unpause when ready).
4. CI/CD (`ci-cd.yml`) already validates on PR and deploys on main push; requires `DATABRICKS_HOST` and `DATABRICKS_TOKEN` GitHub secrets.

---

## Troubleshooting (issues actually hit, and their fixes)

| Symptom | Cause | Fix |
| --- | --- | --- |
| `MissingSchema: Invalid URL 'services/data/...'` | Salesforce returns a **relative** `contentUrl` | Resolve against `INSTANCE_URL` when the URL doesn't start with `http` |
| `HTTPError: 500` on batch upload PUT | Missing content type | Send `Content-Type: text/csv` on the upload PUT |
| Job state `Failed`, `InvalidBatch: Field name not found : City__c` | Guessed field API names | Run a **describe** (`GET /sobjects/{OBJECT}/describe`) and map the real lowercase API names |
| `CANNOT_DETERMINE_TYPE` creating log DataFrame | All-null column (zero failures) defeats type inference | Pass an explicit `StructType` schema |
| Upsert duplicates old records | Pre-existing records lack the external ID | Delete keyless records first (see cutover lesson) |
| Widget values look stale after editing defaults | Session keeps previously-set widget values | Re-run the Parameters cell (or set widgets via the UI) after changing defaults |
| 401 / forbidden on Salesforce calls | Client-credentials flow disabled, IP restriction, or wrong URL | Check app settings (1.2) and use the My Domain URL |

## Quick reference

- Salesforce REST base: `https://<my-domain>/services/data/v62.0`
- Auth: `POST /services/oauth2/token` with `grant_type=client_credentials`
- Job endpoints: `POST /jobs/ingest` → PUT `contentUrl` → PATCH state `UploadComplete` → GET job → GET `successfulResults` / `failedResults` / `unprocessedrecords`
- Describe object: `GET /sobjects/Weather__c/describe`
- Query: `GET /query?q=SELECT+...` (SOQL)
