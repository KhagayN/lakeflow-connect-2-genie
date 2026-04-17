# Lakeflow Connect to Genie

A [Genie Code agent skill](https://docs.databricks.com/aws/en/assistant/skills) that turns [Lakeflow Connect](https://www.databricks.com/product/data-engineering/lakeflow-connect)–ingested SaaS tables into a fully configured [AI/BI Genie](https://docs.databricks.com/aws/en/genie/index.html) space — with data quality checks applied and sample questions preloaded. As this skill follows the standard [Agent Skill](https://agentskills.io/specification) format, it is extensible to other agents such as Cursor or Claude Code.

Instead of wiring up connector tables, writing data quality pipelines, and manually curating Genie sample questions, describe the connector + data model you want and let the Assistant handle the rest. Built on top of [prompt-to-genie](https://github.com/sean-zhang-dbx/prompt-to-genie), which is bundled as a sibling skill so the same agent can both create *and* manage the resulting Genie space.

## Getting Started

### Prerequisites

- A Databricks workspace with [AI/BI Genie](https://docs.databricks.com/aws/en/genie/index.html) enabled
- Access to Genie Code in **agent mode**
- A **pro or serverless SQL warehouse** (serverless recommended for performance)
- [Lakeflow Connect](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect) already syncing your SaaS source (e.g. Salesforce) into a Unity Catalog catalog/schema
- SELECT permissions on the synced Unity Catalog tables

### Installation

#### Step 1: Clone as a Git folder (one-time setup)

1. In your Databricks workspace, navigate to `/Users/{your-username}/.assistant/skills/`
   - You can open this folder from the Assistant panel: click **Settings** > **Open skills folder**
2. Click **Create** > **Git folder**
3. Paste this repository's URL — the folder will default to **`lakeflow-connect-2-genie`**

The skills will install at:
```
/Users/{your-username}/.assistant/skills/lakeflow-connect-2-genie/.claude/skills/creating-lakeflow-connect-tables-to-genie/SKILL.md
/Users/{your-username}/.assistant/skills/lakeflow-connect-2-genie/.claude/skills/prompt-to-genie/SKILL.md
```

#### Step 2: Add custom instructions (optional but recommended)

Custom instructions tell the Assistant to automatically load the right skill for the task. Open or create your user instructions file at:

```
/Users/{your-username}/.assistant_instructions.md
```

You can find this from the Assistant panel under **Settings** > **User instructions** > **Add instructions file**. Then add the following:

```markdown
## Custom Skills

### Lakeflow Connect → Genie
When the user asks to build a Genie space from SaaS data (Salesforce, ServiceNow, Workday, etc.) that has been or should be ingested via Lakeflow Connect:
- **Always load first**: `/Users/{username}/.assistant/skills/lakeflow-connect-2-genie/.claude/skills/creating-lakeflow-connect-tables-to-genie/SKILL.md`
- This skill pairs preset connector/data-model definitions with a data quality pipeline and a set of validated sample questions + SQL.

### Genie Space Management
For creating, auditing, diagnosing, or optimizing a Genie space independently of a connector:
- **Always load first**: `/Users/{username}/.assistant/skills/lakeflow-connect-2-genie/.claude/skills/prompt-to-genie/SKILL.md`
- This contains the most up-to-date Genie API documentation, error codes, best practices, and troubleshooting guidance.
```

#### Step 3: Start using it with a Databricks Notebook

Open Genie Code in agent mode with a blank Notebook open and ask something like:

> "Build me a Genie space on my Salesforce customer data that Lakeflow Connect is already syncing into `main.salesforce_raw`."

The Assistant will automatically load the `creating-lakeflow-connect-tables-to-genie` skill, identify the connector + data model, run the data quality pipeline, and then hand off to the bundled `prompt-to-genie` skill to generate and create the final Genie space.

### Updating

To get the latest version, open the Git folder in your workspace and click **Pull**. No files to re-upload.

## What's Included

```
lakeflow-connect-2-genie/
├── README.md
└── .claude/
    └── skills/
        ├── creating-lakeflow-connect-tables-to-genie/       # NEW skill — connector-aware Genie builder
        │   ├── SKILL.md
        │   ├── references/
        │   │   ├── dataquality-checks.md                    # Shared quality rules (all connectors)
        │   │   ├── salesforce-customerdata-tables.md        # Salesforce customer-data table spec
        │   │   ├── salesforce-customerdata-samplequestions.md
        │   │   └── salesforce-customerdata-examplesqlqueries.md
        │   └── scripts/
        │       └── dataquality-pipeline.py                  # Applies checks pre-Genie promotion
        └── prompt-to-genie/                                 # Bundled from sean-zhang-dbx/prompt-to-genie
            ├── SKILL.md                                     # Create a New Space workflow
            ├── references/
            │   ├── schema.md
            │   ├── diagnose_optimize_space.md
            │   ├── ui_walkthroughs.md
            │   ├── example_conversation.md
            │   └── validation_checklist.md
            └── scripts/
                ├── discover_resources.py
                ├── validate_config.py
                ├── create_space.py
                └── manage_space.py
```

### Skill Overview

Two complementary skills live side by side:

**`creating-lakeflow-connect-tables-to-genie`** — A 6-step workflow that goes from a Lakeflow-synced SaaS source to a production Genie space:
1. Identify connector and data model (e.g. `salesforce` + `customerdata`)
2. Load the three reference files for that combination (tables, sample questions, example SQL)
3. Discover the Unity Catalog tables Lakeflow Connect has synced
4. Run the data quality pipeline (`scripts/dataquality-pipeline.py`)
5. Configure Genie with the validated sample questions and SQL
6. Validate and deliver

New connector/data-model combinations are added by dropping three files into `references/` — no changes to the workflow required.

**`prompt-to-genie`** — The upstream Genie Space management skill, bundled as-is. Two workflows:
- **Create a New Space** (7 steps): Gather requirements → profile data sources → define sample questions → configure instructions → generate configuration → create the space → test and iterate.
- **Diagnose and Optimize an Existing Space** (6 steps): Retrieve configuration → audit against best practices → diagnose issues → recommend optimizations → apply updates → benchmark and verify.

The Lakeflow Connect skill delegates Genie configuration and API calls to `prompt-to-genie`.

## Adding a new connector / data model

Every combination follows the same pattern. To add, for example, `servicenow` + `itsm`:

1. Create three files under `.claude/skills/creating-lakeflow-connect-tables-to-genie/references/`:
   - `servicenow-itsm-tables.md`
   - `servicenow-itsm-samplequestions.md`
   - `servicenow-itsm-examplesqlqueries.md`
2. Add a row to the **Supported use cases** table in `SKILL.md`.
3. No changes to the workflow steps or to `dataquality-pipeline.py` are required — the skill reads the files by convention.

See [`SKILL.md`](.claude/skills/creating-lakeflow-connect-tables-to-genie/SKILL.md) for the canonical naming rules.

## Usage Examples

### Build a Genie space from Salesforce data

> **You:** "Our Lakeflow Connect Salesforce connector is syncing into `main.salesforce_raw`. Build me a Genie space for the sales team on top of the customer data model."
>
> **Assistant:** Loads the `salesforce`/`customerdata` reference files, inventories the synced tables, runs the data quality pipeline, then invokes `prompt-to-genie` to create the space with sample questions and validated SQL pre-registered.

### Onboard a brand-new connector

> **You:** "I want to do the same thing for ServiceNow ITSM."
>
> **Assistant:** Reports that the three required reference files don't exist yet, tells you which files to create and what to put in each, and scaffolds them for you to fill in.

### Audit or optimize the resulting Genie space

> **You:** "Can you review the Salesforce Genie space you just created and recommend improvements?"
>
> **Assistant:** Hands off to the `prompt-to-genie` skill's Diagnose and Optimize workflow.

## How It Works

This project uses [Databricks Assistant agent skills](https://docs.databricks.com/aws/en/assistant/skills) — packaged domain knowledge and workflows that the Assistant loads automatically when relevant. Each skill lives in its own folder under `.claude/skills/` (mirrored into `/Users/{username}/.assistant/skills/<repo>/...` when installed as a Git folder in Databricks) and contains a `SKILL.md` file with frontmatter metadata and markdown instructions.

Optionally, [custom instructions](https://docs.databricks.com/aws/en/notebooks/assistant-tips#customize-assistant-responses-by-adding-instructions) (the `.assistant_instructions.md` step above) provide persistent, system-level context so the Assistant knows to reach for the right skill for each intent.

## API Reference

The bundled `prompt-to-genie` skill uses the following Databricks REST APIs under the hood:

| Operation | Method | Endpoint |
|-----------|--------|----------|
| List SQL warehouses | `GET` | `/api/2.0/sql/warehouses` |
| Create Genie space | `POST` | `/api/2.0/genie/spaces` |
| Get Genie space | `GET` | `/api/2.0/genie/spaces/{space_id}?include_serialized_space=true` |
| Update Genie space | `PATCH` | `/api/2.0/genie/spaces/{space_id}` |

For full API documentation, see:
- [Genie API Reference](https://docs.databricks.com/api/workspace/genie)
- [Create Genie Space API](https://docs.databricks.com/api/workspace/genie/createspace)
- [Lakeflow Connect documentation](https://docs.databricks.com/aws/en/ingestion/lakeflow-connect)

## Credits

The `prompt-to-genie` skill is bundled from [sean-zhang-dbx/prompt-to-genie](https://github.com/sean-zhang-dbx/prompt-to-genie). See the [Databricks skill authoring best practices](https://docs.databricks.com/aws/en/assistant/skills#best-practices) for guidance on writing effective skills.
