# Environment & GitHub Setup Guide

How the three Databricks environments (dev / uat / prod), the Declarative Automation Bundle, and the GitHub CI/CD pipeline were set up for this project — in the order they were done, with commands and lessons learned.

- Project: forecast weather pipeline (bronze → silver → gold) + Salesforce Bulk API 2.0 loader
- Bundle: `databricks_project` (GitHub: `sivakrishnakongala/databricks_project`, working branch: `feature`)
- Companion doc: [Salesforce_bulk_api_loader_guide.md](Salesforce_bulk_api_loader_guide.md)

---

## Phase 1 — Unity Catalog environments

### 1.1 The three-catalog layout

One catalog per environment, identical schema structure:

| Catalog | Purpose | Status |
| --- | --- | --- |
| `click_dev` | Development; seeded with data, all interactive work | Fully populated |
| `click_uat` | User acceptance; deployed by CI | Created 2026-12-20, **starts empty** |
| `click_prod` | Production; deployed by CI | Created 2026-12-20, starts empty |

Schemas per catalog: `broze` (bronze — *intentionally spelled that way, keep consistent*), `silver`, `gold`.

Created via:

```sql
CREATE CATALOG IF NOT EXISTS click_uat;
CREATE SCHEMA IF NOT EXISTS click_uat.broze;
CREATE SCHEMA IF NOT EXISTS click_uat.silver;
CREATE SCHEMA IF NOT EXISTS click_uat.gold;
-- same for click_prod
```

⚠️ **Lesson learned:** `click_uat` was created **empty** (no bronze data). The UAT job then failed with `[TABLE_OR_VIEW_NOT_FOUND] click_uat.broze.forecast_daily_calendar_imperial` (SQLSTATE 42P01, run 20924927357814). A new environment is only ready **after** its bronze layer is seeded.

### 1.2 Seed a new environment's bronze layer

Copy the bronze table from dev (run after creating the catalog; use `DEEP CLONE` so future refreshes can pick up changes incrementally):

```sql
CREATE OR REPLACE TABLE click_uat.broze.forecast_daily_calendar_imperial
DEEP CLONE click_dev.broze.forecast_daily_calendar_imperial;
```

⚠️ **Still pending for `click_uat`** — this was proposed after the UAT failure but not yet run. Until it is, the UAT job will keep failing.

---

## Phase 2 — Make the pipeline environment-aware

### 2.1 The problem

The silver upsert notebook (`notebooks/Forecast_silver_upsert_workflow`) originally hard-coded `click_dev` in its MERGE statements. Same code had to run against `click_uat` / `click_prod` without copies.

### 2.2 The fix: parameterize with `IDENTIFIER()`

Table names cannot be variables in SQL, so every hard-coded reference was replaced with the `IDENTIFIER()` pattern plus a widget parameter:

```sql
MERGE INTO IDENTIFIER(:catalog || '.silver.forecast_daily_calendar_imperial') AS tgt
USING IDENTIFIER(:catalog || '.broze.forecast_daily_calendar_imperial') AS src
  ON tgt.city_name = src.city_name AND tgt.country_code = src.country_code AND tgt.date = src.date
WHEN MATCHED THEN UPDATE SET *
WHEN NOT MATCHED THEN INSERT *;
```

with a `catalog` widget/parameter (default `click_dev`) registered on the notebook. Jobs pass the value per target. This validated cleanly: dev run merged 750 inserted / 0 updated / 0 deleted.

> Note: `spark.table(f"{catalog}...")` works in Python cells; `IDENTIFIER(:param)` is the SQL-side equivalent for parameterized DDL/DML.

### 2.3 Salesforce loader follows the same pattern

`notebooks/Salesforce_bulk_api_loader` uses a `catalog` widget driving both the source (`{catalog}.gold.sf_weather_out`) and its audit log (`{catalog}.gold.sf_weather_load_log`). See the companion guide for its full setup.

---

## Phase 3 — Declarative Automation Bundle (DAB)

### 3.1 Bundle structure

```
databricks_project/
├── databricks.yml                          # bundle config + dev/uat/prod targets
├── resources/forecast_silver_upsert.job.yml # job definition
├── notebooks/Forecast_silver_upsert_workflow
├── notebooks/Salesforce_bulk_api_loader
├── docs/                                    # this guide + loader guide
└── .github/workflows/ci-cd.yml              # GitHub Actions pipeline
```

### 3.2 `databricks.yml` targets

Three targets with per-environment values. **Critical gotcha:** for uat/prod (non-default targets) set an explicit root path, otherwise a second deployment of the same bundle name collides:

```yaml
bundle:
  name: databricks_project

include:
  - resources/*.yml

targets:
  dev:
    mode: development
    workspace:
      host: <workspace-host>
  uat:
    workspace:
      host: <workspace-host>
      root_path: /Workspace/Users/<user>/.bundle/${bundle.name}/${bundle.target}
  prod:
    workspace:
      host: <workspace-host>
      root_path: /Workspace/Users/<user>/.bundle/${bundle.name}/${bundle.target}
```

### 3.3 Job definition (`resources/forecast_silver_upsert.job.yml`)

- Task: the silver upsert notebook, with job parameter `catalog`.
- Schedule: `0 45 15 * * ?` (15:45 daily), timezone **Asia/Calcutta**.
- **PAUSED** by default — unpause per environment when the pipeline is trusted.
- Per-target overrides pass `catalog: click_dev` / `click_uat` / `click_prod` via `databricks.yml`.

### 3.4 Validate & deploy

```
databricks bundle validate -t dev
databricks bundle deploy -t dev
databricks bundle run forecast_silver_upsert -t dev
```

Deployed job ids in this workspace:

| Environment | Job id |
| --- | --- |
| dev | 334049936326956 |
| uat | 1084084833771313 |
| prod | 623152016091649 |

---

## Phase 4 — GitHub + CI/CD

### 4.1 Repository setup

- Remote repo: `sivakrishnakongala/databricks_project` (GitHub).
- Workspace folder is a Databricks **Git folder** linked to it; working branch: `feature`.
- Sync pattern: edit in Databricks → commit/push from the Git folder → GitHub Actions deploys. Pull when the remote moved ahead.

### 4.2 GitHub Actions workflow (`.github/workflows/ci-cd.yml`)

Two triggers:

| Event | What runs |
| --- | --- |
| Pull request | `validate` against **uat** and **prod** targets (bundle validate) — catches YAML/config errors before merge |
| Push to `main` | `deploy-uat` → `deploy-prod` (prod needs a **manual approval gate** in the environment settings) |

### 4.3 Repository secrets (required)

Set under GitHub → Settings → Secrets and variables → Actions:

| Secret | Value |
| --- | --- |
| `DATABRICKS_HOST` | Workspace URL, e.g. `https://dbc-<id>.cloud.databricks.com` |
| `DATABRICKS_TOKEN` | Databricks **personal access token** for CI (short-lived; create in User Settings → Access tokens) |

Status: both set; the pipeline completed successfully on its first run.

⚠️ The token is a credential: never paste it in chat, logs, or the repo.

### 4.4 Planned improvement: OIDC instead of PAT

Replace the long-lived PAT with OpenID Connect federation (Databricks GitHub OIDC) so CI authenticates without a stored token — not done yet, on the backlog.

---

## Phase 5 — Current state & open items

| # | Item | Status |
| --- | --- | --- |
| 1 | Catalogs dev/uat/prod created | ✅ Done |
| 2 | Silver upsert notebook parameterized (`IDENTIFIER(:catalog)`) | ✅ Done, validated (750 inserted) |
| 3 | Bundle with 3 targets + job (15:45 IST, paused) | ✅ Deployed |
| 4 | GitHub repo, Git folder, ci-cd.yml, secrets | ✅ Working (PR validate + main deploy) |
| 5 | Salesforce loader (upsert + audit log) | ✅ Built & run (see companion guide) |
| 6 | Seed `click_uat.broze` from dev | ❌ Pending — UAT job fails until done |
| 7 | Commit/push bundle + CI changes to GitHub | ❌ Pending (work done locally, not pushed) |
| 8 | Add Salesforce loader as scheduled job task per env | ❌ Not started |
| 9 | Unpause schedules when trusted | ❌ Pending decision |
| 10 | Convert CI auth to OIDC | ❌ Backlog |

### Runbook: promote a change end-to-end

1. Develop on a branch; open a PR → CI validates uat + prod configs.
2. Merge to `main` → CI deploys uat → approve → CI deploys prod.
3. For first-time environments: seed the bronze layer (Phase 1.2) **before** the first scheduled run.
4. Watch the job run (or the log/audit tables for the loader) to confirm.
