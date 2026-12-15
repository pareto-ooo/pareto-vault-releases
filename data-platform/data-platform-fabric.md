---
id: data-platform-fabric
scope: global
severity: warning
audience: all
schemaVersion: 1
---

# Data platform standards: Microsoft Fabric

Provisional: this is a local draft that has not been proven in a proof of concept. A partner's or client's own standard takes precedence where one exists, and the difference is recorded as a decision (`project-records`).

How a data platform is built on Microsoft Fabric. These are the ground truth rules for Fabric workspaces, capacities, items, deployment and access. Layering and modelling are owned by `data-platform-layering-and-modelling`, Azure resources by `terraform`, `governance` and `naming`, and SQL style by `coding-standards-sql`; they are not repeated here. Fabric changes often: the facts these rules rest on are listed with their source under Verification notes.

## Fabric philosophy

- **The documentation of today decides.** A product claim is checked against the current Microsoft documentation at the moment of the decision, and the check is recorded with its date.
- **Preview is not a foundation.** A preview feature is only used in production through an approved deviation (`technology-choices`, `deviations`).
- **The repository is the source of truth.** A workspace shows what was deployed; it is not where the definition lives.
- **Capacity is a shared, metered resource.** Every item in every workspace on a capacity draws on the same units, so sizing and scheduling are decisions, not defaults.

## Workspaces

- **One workspace per environment and per purpose.** Environments never share a workspace, because workspace roles apply to every item in it.

| Workspace | Holds | Who writes |
|-----------|-------|------------|
| Data, per environment | Lakehouses, warehouses, pipelines, notebooks | The deployment identity; engineers in development only |
| Reporting, per environment | Semantic models and reports | The deployment identity; report builders in development only |
| Sandbox | Throwaway items of agents and experiments | Agents and engineers |

- **Agents work in the sandbox workspace only.** It holds synthetic data, is not connected to a production source, and can be emptied at any time. An agent's identity has no role in any other workspace.
- **Workspace names are derived:** `<app>-<purpose>-<env>`, with the tokens of `naming`.
- **Workspaces, their capacity assignment and their role assignments are created by code,** never by hand in the portal.

## Capacities

- **A capacity is an Azure resource and follows `governance`:** tags, budget, and its own resource group per environment. Production and non-production do not share a capacity.
- **The capacity has a named owner.** Capacity administrators are a group, not a person.
- **The size is a measured decision.** The proof of concept runs the real loads, the utilisation is read from the Fabric Capacity Metrics app, and the chosen size is recorded with the measurement. The Fabric SKU Estimator is in preview and gives a first estimate only.
- **Non-production capacities are paused outside working hours,** on a schedule. Pausing makes the content unavailable and adds the remaining smoothed usage to the bill, so the schedule is checked against the load windows.
- **The identity that pauses and resumes holds only the four capacity actions that needs.** Microsoft describes a custom role for this; that is the documented exception to "built-in roles only" in `governance`, recorded as a decision.
- **Capacity use is monitored from day one.** The Capacity Metrics app is installed by a capacity administrator. It sends no alerts; how alerts on throttling are raised is checked against the current documentation and recorded.

## Lakehouse, Warehouse and the SQL analytics endpoint

- **The store per layer is a recorded decision,** made with the current Microsoft decision guide.

| Question | Lakehouse | Warehouse |
|----------|-----------|-----------|
| Developed in | Spark (notebooks) | T-SQL |
| Writes through T-SQL | No; its SQL analytics endpoint is read-only | Yes |
| Multi-table transactions | No | Yes |
| Data | Structured and unstructured | Structured only |

- **Nothing is written through a SQL analytics endpoint.** It supports queries, views and table-valued functions; tables and data change through Spark or pipelines.
- **New lakehouses are schema-enabled.** Creation through the REST API does not enable schemas by default, so the code sets it explicitly. A lakehouse without schemas cannot yet be converted.
- **Collation is chosen before the first warehouse is created.** The default is case-sensitive, SQL Server's usual default is not, and the collation of a warehouse or SQL analytics endpoint cannot be changed afterwards.
- **Every legacy stored procedure is checked against the current T-SQL surface area before it is estimated.** These differences are verified today:

| SQL Server | Fabric Warehouse |
|------------|------------------|
| Triggers, synonyms, materialized views, recursive queries | Not supported |
| `SET ROWCOUNT`, `SET TRANSACTION ISOLATION LEVEL`, `SELECT ... FOR XML` | Not supported |
| Primary, unique and foreign keys | Only as `NOT ENFORCED`; uniqueness is a data quality check |
| `ALTER TABLE` | Add nullable column and drop column only; `ALTER COLUMN` is in preview |
| `IDENTITY` | Supported, but behaves differently from SQL Server; not used for keys that must be stable |
| `datetime`, `money`, `nvarchar`, `tinyint`, `datetimeoffset`, `xml` | Not stored; mapped to `datetime2`, `decimal`, `varchar`, `smallint`, `datetime2` in UTC; `xml` has no equivalent |
| Indexes, multi-statement table-valued functions | Not available; rewritten or removed |

- **`MERGE` and session-scoped temp tables are supported in Warehouse today.** Any other construct is checked, not assumed.
- **The Migration Assistant is a helper, not the method.** It converts schema and code from a DACPAC or a connection; whether its output is used is decided in the proof of concept and recorded.

## Ingestion

- **On-premises SQL Server is reached through an on-premises data gateway.** The gateway is installed software on a server in the client's network. It is installed and patched by the client or partner, and cannot be created by the Fabric Terraform provider.
- **The production gateway is a cluster of at least two members on the same version.** A single gateway is a single point of failure for every load.
- **The gateway connection uses a dedicated read-only account** on the source, with access to the agreed tables only. Its secret lives in the connection, never in a pipeline or notebook.
- **The outbound firewall rules the gateway needs are requested before the proof of concept starts.** Fabric pipelines need rules beyond those of Power BI.
- **How each source is ingested is a recorded decision per source.**

| Option | Fits | Check first |
|--------|------|-------------|
| Pipeline copy activity | Scheduled full or watermark loads | Gateway version and firewall |
| Copy job | Incremental copy from a source with change data capture | Git and deployment support for the item |
| Mirroring | Continuous replication of SQL Server tables | Supported versions; it needs change data capture or Azure Arc on the source |

- **SaaS APIs are ingested with the pipeline REST connector or a notebook.** The response is stored unchanged in bronze. Paging, rate limits and incremental parameters are recorded per API.
- **Running existing SSIS packages in Fabric is not assumed as a migration path.** Whether the Invoke SSIS Package activity is generally available and can reach on-premises systems is checked against the current documentation when the decision is made, and recorded. On 2026-12-15 a search result described it as preview and unable to reach on-premises systems; the page itself was not read.

## Pipelines, notebooks and dataflows

| Item | Used for | Not used for |
|------|----------|--------------|
| Pipeline | Orchestration, copying data, calling notebooks and procedures | Transformation logic |
| Notebook | Transformation in a lakehouse, code that needs tests | Scheduling itself |
| Stored procedure | Transformation in a warehouse | Lakehouse tables |
| Dataflow Gen2 | A small load that a business analyst owns | The core layers |

- **One orchestration tool.** Pipelines start everything; a notebook or procedure is never scheduled on its own.
- **Transformation logic is code under review,** in notebooks or SQL files in the repository. Logic is not built in a pipeline canvas or a dataflow.
- **A Dataflow Gen2 does not write to a warehouse that is under Git integration.** It creates a staging item that blocks commits today.

## Git integration and deployment

- **The development workspace is connected to Git; test, acceptance and production are not.** They receive a tagged commit from the CI/CD pipeline (`azure-devops`, `github-actions`), and production gets the exact commit that was tested.
- **Deployment through CI from Git is the default; Fabric deployment pipelines are a recorded alternative.** With deployment pipelines the workspace, not Git, is the source of what is promoted.

| | Git-based through CI | Fabric deployment pipelines |
|---|----------------------|-----------------------------|
| Source of truth | Git | The previous stage's workspace |
| Per-environment values | Parameter files or a variable library | Deployment rules |
| Approval | The pipeline's environment approval | In Fabric |

- **Git support is checked per item type before the item is chosen.** Several item types are in preview for Git integration and deployment pipelines today, among them semantic models.
- **Warehouse source control is treated as preview until checked.** Its own documentation marks it as preview and lists limits; SQL permissions are not part of it and are deployed by script.
- **Git and deployment carry definitions, never data.** Lakehouse tables and files are not tracked, so tables are created by the load code or a setup notebook that runs in every environment.
- **No environment-specific value is in an item definition.** Connection and item identifiers are replaced at deployment.

## Infrastructure as code

- **Everything that can be code is code,** in the layout of `terraform`.

| Created by | What |
|------------|------|
| `azurerm` provider | The Fabric capacity |
| `fabric` provider | Workspaces, role assignments, lakehouses, warehouses, Git connection, connections |
| CI/CD from Git | Item content: notebooks, pipelines, warehouse schema, semantic models |
| By hand, recorded | On-premises gateway installation, tenant settings unless delegated |

- **The provider is pinned and its documentation is read per resource.** Not every Fabric resource supports service principals, and preview resources need the provider's preview mode; both are checked per resource and recorded.
- **Terraform creates the container, not the content.** An item whose definition is deployed from Git is not also managed in Terraform.

## Identity and access

- **Entra ID groups hold the workspace roles,** named as `naming` prescribes. No person is assigned directly.

| Role | Given to |
|------|----------|
| Admin | The deployment identity and a small owner group, through PIM |
| Member | Nobody by default |
| Contributor | Engineers in development and sandbox only |
| Viewer | Consumers, with access to data granted separately |

- **Contributor and higher read and write every item in the workspace.** Data-level security does not restrict them, which is why layers with different audiences live in different workspaces or are read through a Viewer role.
- **Pipelines and agents use service principals or managed identities with a workspace role, nothing more.** No agent, pipeline or service principal holds the Fabric administrator role or a capacity administrator role.
- **Data-level security is defined where the data is read.** Object, column and row-level security and masking in a warehouse through T-SQL; OneLake security roles on a lakehouse. Which one applies to each consumer path is checked and recorded, because Direct Lake and the SQL endpoint enforce them differently.
- **Secrets live in Key Vault or in a Fabric connection** (`governance`).

## Tenant settings

- **Tenant settings are changed by a Fabric administrator on request,** scoped to a security group, never to the entire organisation. The request and the setting are recorded.
- **The settings the project needs are requested before the proof of concept:**

| Setting | Needed for |
|---------|------------|
| Service principals can create workspaces, connections, and deployment pipelines | Terraform (off by default) |
| Service principals can call Fabric public APIs | Terraform and CI/CD |
| Users can synchronize workspace items with their Git repositories | Git integration with Azure DevOps |
| Users can sync workspace items with GitHub repositories | Git integration with GitHub (off by default) |

## Audit, monitoring and cost

- **User activity is audited in Microsoft Purview.** Who may read the audit log and how long it is kept are checked with the tenant's administrators and recorded.
- **Run monitoring uses the run control tables first** (`data-platform-layering-and-modelling`). The Monitor hub is in preview today and is a view, not the record.
- **Workspace monitoring is a decision.** It uses capacity and its logs can contain personal data; it is enabled where the run control tables are not enough.
- **Cost is the capacity plus storage.** The capacity has a budget with alerts (`governance`), non-production is paused, and loads are scheduled so the capacity is not sized for one peak.
- **Throttling is a signal to fix the load, not to pause and resume.** Pausing ends throttling but bills the outstanding usage.

## Semantic models

- **Semantic models read gold only,** from tables, not from views with logic.
- **Direct Lake or import is a recorded decision per model.**

| | Direct Lake | Import |
|---|-------------|--------|
| Refresh | Metadata only | Copies the data |
| Needs | Delta tables in OneLake, a Fabric capacity | Any source |
| Limits | Guardrails per capacity size; SQL views are not read directly; no gateway | Model size and refresh time |

- **The Direct Lake variant is chosen deliberately.** Direct Lake on SQL falls back to DirectQuery for views and SQL row-level security; Direct Lake on OneLake does not apply SQL security. The guardrails for the chosen capacity size are checked against the size of the gold tables.

## Review and ownership

- **Owners:** the project's lead data engineer maintains this document until it is promoted; after promotion the vault owners maintain it.
- **Every fact under Verification notes is checked again** when a decision rests on it and before promotion.

## Verification notes

Checked on 2026-12-15 against learn.microsoft.com (paths below are under `https://learn.microsoft.com/en-us/`) unless a full URL is given.

| Fact relied on | Source |
|----------------|--------|
| Four workspace roles; groups and service principals can hold them; Viewer reads through the SQL endpoint only | `fabric/fundamentals/roles-workspaces` |
| Pause needs an F SKU and four Azure actions (custom role); pausing bills remaining smoothed usage and ends throttling | `fabric/enterprise/pause-resume` |
| Metrics app pages, no alerts; SKU Estimator is preview | `fabric/enterprise/metrics-app`, `fabric/enterprise/plan-capacity` |
| Lakehouse versus Warehouse criteria; SQL analytics endpoint is read-only | `fabric/fundamentals/decision-guide-lakehouse-warehouse` |
| T-SQL limits, `MERGE` generally available, temp tables, `ALTER TABLE` subset, `NOT ENFORCED` keys | `fabric/data-warehouse/tsql-surface-area` |
| Supported and unsupported data types | `fabric/data-warehouse/data-types` |
| Default collation is case-sensitive and cannot be changed after creation | `fabric/data-warehouse/collation` |
| Migration Assistant scope; indexes and multi-statement functions unsupported; `IDENTITY` differs | `fabric/data-warehouse/migration-assistant` |
| Lakehouse schemas default in the portal, not through the REST API; no conversion yet | `fabric/data-engineering/lakehouse-schemas` |
| Gateway for pipelines, Dataflow Gen2 and Copy job; minimum version; extra firewall rule | `fabric/data-factory/how-to-access-on-premises-data` |
| Gateway clusters, same version across members | `data-integration/gateway/service-gateway-high-availability-clusters` |
| Copy activity, Copy job, Dataflow Gen2 and Spark compared | `fabric/fundamentals/decision-guide-pipeline-dataflow-spark` |
| Mirroring SQL Server: versions, change data capture, Azure Arc for the newest version, gateway | `fabric/mirroring/sql-server` |
| REST connector in pipeline copy activity, with on-premises gateway | `fabric/data-factory/connector-rest-overview` |
| Invoke SSIS Package activity is preview and cannot reach on-premises | `fabric/data-factory/invoke-ssis-package-activity` (search result only) |
| Git providers; supported items; semantic model in preview | `fabric/cicd/git-integration/intro-to-git-integration` |
| Deployment pipeline items and stages | `fabric/cicd/deployment-pipelines/intro-to-deployment-pipelines` |
| The four release options, `fabric-cicd`, tested commit to production | `fabric/cicd/manage-deployment` |
| Warehouse Git integration marked preview; limits; Dataflow Gen2 staging item | `fabric/data-warehouse/git-integration` |
| Lakehouse tables and files not tracked; shortcuts tracked | `fabric/data-engineering/lakehouse-git-deployment-pipelines` |
| Service principal tenant settings and their defaults | `fabric/admin/service-admin-portal-developer` |
| Git tenant settings and their defaults | `fabric/admin/git-integration-admin-settings` |
| Fabric administrator and capacity administrator roles | `fabric/admin/roles` |
| Warehouse object, column, row-level security and masking | `fabric/data-warehouse/security` |
| OneLake security roles on lakehouses, not warehouses | `fabric/onelake/security/data-access-control-model` |
| Audit log in Purview | `fabric/admin/track-user-activities` |
| Monitor hub is preview; workspace monitoring uses capacity and may hold personal data | `fabric/admin/monitoring-hub`, `fabric/fundamentals/workspace-monitoring-overview` |
| Direct Lake variants, fallback, guardrails, no gateway | `fabric/fundamentals/direct-lake-overview` |
| `fabric` provider resources; gateway resource creates virtual network gateways only; not all resources support service principals | `https://registry.terraform.io/v1/providers/microsoft/fabric` and `https://github.com/microsoft/terraform-provider-fabric/tree/main/docs` |
| `azurerm_fabric_capacity` exists | `https://github.com/hashicorp/terraform-provider-azurerm/blob/main/website/docs/r/fabric_capacity.html.markdown` |

Not verified, and therefore written as "check and record" or left out:

- The Terraform registry's HTML page could not be read; the registry API and the provider's repository were used instead.
- Which `fabric` provider resources need preview mode, and whether `fabric_workspace` assigns the capacity.
- Whether the Git integration overview (Warehouse listed without a preview mark) or the Warehouse page (marked preview) is current.
- Whether OneLake security as a whole is generally available; only its Git tracking is marked preview.
- The permissions needed to change tenant settings through Terraform, and which settings can be delegated.
- How alerts on capacity throttling are set up, audit log retention, and Azure budget behaviour for a capacity.
- Name casing in lakehouse tables through Spark, and the full list of outbound gateway endpoints.
- Private networking for Fabric, sensitivity labels and Purview integration were not looked at.
