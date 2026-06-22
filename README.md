# fivetran-shawn/agent-schema

This repository is a dbt project prepared to publish metadata into the open Agents Schema standard.

Agents Schema writes metadata tables into your warehouse under an `AGENTS` schema so AI
tools can discover model, column, lineage, and metric context before they write SQL.

GitHub repo: <https://github.com/fivetran-shawn/agent-schema>

## What is configured

- GitHub Actions workflow: `.github/workflows/agents-schema-dbt.yml`
- Agents Schema release pin: `dbt-labs/agents_schema@v0.0.9`
- Default dbt project directory: repository root (`.`)
- Optional managed dbt parse using `DBT_PROFILES_YML`, `DBT_PROFILE_NAME`, and `DBT_TARGET`

## GitHub setup

Add this repository secret:

- `WAREHOUSE_CREDENTIALS`: YAML credentials for the warehouse where `AGENTS.*` should be written.

If this repo does not commit `target/manifest.json`, also add:

- `DBT_PROFILES_YML`: the complete dbt `profiles.yml` content needed to run `dbt parse`.

Recommended repository variables:

- `DBT_PROFILE_NAME`: dbt profile name from `profiles.yml`; defaults to `agent_schema`.
- `DBT_TARGET`: optional dbt target such as `prod`.

The workflow runs on pushes to `main` and can also be started manually from GitHub Actions.

## Warehouse credential examples

Snowflake:

```yaml
type: snowflake
account: abc123
user: AGENTS_SCHEMA_BOT
warehouse: COMPUTE_WH
database: ANALYTICS
role: TRANSFORMER
private_key_pem: |
  -----BEGIN ENCRYPTED PRIVATE KEY-----
  ...
  -----END ENCRYPTED PRIVATE KEY-----
private_key_passphrase: your-passphrase
```

Databricks:

```yaml
type: databricks
host: dbc-abc123.cloud.databricks.com
http_path: /sql/1.0/warehouses/abc123
catalog: main
token: your-personal-access-token
```

BigQuery:

```yaml
type: bigquery
project_id: my-gcp-project
location: US
credentials_json:
  type: service_account
  project_id: service-account-project
  private_key_id: ...
  private_key: |
    -----BEGIN PRIVATE KEY-----
    ...
    -----END PRIVATE KEY-----
  client_email: agents-schema@my-gcp-project.iam.gserviceaccount.com
  client_id: ...
  auth_uri: https://accounts.google.com/o/oauth2/auth
  token_uri: https://oauth2.googleapis.com/token
  auth_provider_x509_cert_url: https://www.googleapis.com/oauth2/v1/certs
  client_x509_cert_url: ...
```

## Local dbt checks

From the repository root:

```bash
dbt deps
dbt parse --no-partial-parse
```

Use the profile name `agent_schema`, or change both `profile:` in `dbt_project.yml` and
`DBT_PROFILE_NAME` in GitHub repository variables.

The Agents Schema workflow ingests:

```text
target/manifest.json
```

`target/` is ignored here because the preferred setup is managed parse in GitHub Actions using
`DBT_PROFILES_YML`. If you want to commit the manifest instead, remove or override that ignore rule.

## Local analyst skill setup

Codex analyst skill templates are installed on this laptop under `~/.codex/skills/` when setup is run.
Copy `agents.yml.example` to `agents.yml` in the working directory you use for warehouse questions, then fill
in only the section for your warehouse.
