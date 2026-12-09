# Environments

Fill in your real values. The agent uses only names listed here.

## Databricks
| Environment | Workspace | Catalog | Agent may run? |
|---|---|---|---|
| Dev  | `<dev-workspace-url>`  | `de_dev`  | Yes (with approval) |
| Test | `<test-workspace-url>` | `de_test` | Read only |
| Prod | `<prod-workspace-url>` | `de_prod` | **No** |

## Microsoft Fabric
| Environment | Workspace | Agent may run? |
|---|---|---|
| Dev  | `<fabric-dev-workspace>`  | Yes (with approval) |
| Prod | `<fabric-prod-workspace>` | **No** |

## Key tables
| Table | Owner | Refresh | Consumers |
|---|---|---|---|
| `de_dev.silver.sales_orders` | `<owner>` | Daily | `gold.fact_revenue_by_region` |

## Critical jobs and SLAs
| Job | Schedule | SLA deadline | Consumers |
|---|---|---|---|
| `retail_gold_daily_load` | Daily 5:00 a.m. | 7:00 a.m. | Executive dashboard |

## Contacts
| Area | Contact |
|---|---|
| Platform on-call | `<name / channel>` |
