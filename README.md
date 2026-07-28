# ETP

Publishes its `dbt/` folder to the **centralized DSF hub** Artifact Registry via
Workload Identity Federation — no service account keys.

- `main`    → `dsf-dev-poc` / `etp-dbt`
- `release` → `dsf-prod-poc` / `etp-dbt`

WIF, the service account (`gha-publisher@dsf-dev-poc`), and all Artifact
Registry repos live in the DSF hub projects. This repo only stores the dbt code
+ the publish workflow. See `.github/workflows/deploy-dbt.yml`.
