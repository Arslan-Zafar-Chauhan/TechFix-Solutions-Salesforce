# TechFix Solutions — Module 4: Reports and Dashboards

**Project:** TechFix Solutions Salesforce Administration Portfolio  
**Platform:** Salesforce Developer Edition  
**Module status:** Completed; five-widget dashboard verified  
**Role demonstrated:** Salesforce Administrator

## 1. Business scenario

A repair-service manager needs one place to review device-repair progress, distribute technician work, identify completed jobs, and spot relatively expensive repairs. TechFix Solutions uses Salesforce reports to summarize data in the custom **Repair Job** object, then displays that information on a **TechFix Service Manager Dashboard**.

The dashboard is designed for internal operational visibility. Its underlying records are **demonstration data**, not production customer or financial information.

## 2. Requirements and reporting design

| Manager question | Source report | Dashboard component | Measure |
| --- | --- | --- | --- |
| What repair work is currently in progress, and what is its estimated value? | `In Progress Repair Jobs` | Horizontal bar chart | Sum of Estimated Repair Cost by Technician |
| How are jobs distributed across repair stages? | `Repair Jobs by Status` | Donut chart | Record Count by Repair Status |
| How many repair jobs have been completed? | `Completed Repairs` | Metric (large number) | Record Count where Repair Status = Completed |
| How many jobs are assigned to each technician? | `Technician Workload` | Horizontal bar chart | Record Count by Technician, including blanks |
| Which jobs have high estimated repair costs? | `High-Cost Repairs` | Table | Jobs with Estimated Repair Cost at least CAD 150 |

**Dashboard name:** `TechFix Service Manager Dashboard`.

The source reports were saved under **Private Reports** in the observed Salesforce configuration. Sharing the dashboard with other users would also require appropriate access to its underlying reports and data.

## 3. Report: In Progress Repair Jobs

**Purpose:** Show the value of jobs actively being repaired, broken down by technician.

- Report type: Repair Jobs.
- Repair Status filter: `In Progress`.
- Grouped by: Technician.
- Summary measure: **SUM(Estimated Repair Cost)**, displayed as currency.
- Dashboard visualization: Horizontal bar chart.

**Observed example:** John Carter had one In Progress repair with **CAD 150** in estimated repair cost. The currency axis means this component measures *estimated value*, not the count of work items.

**Business value:** Helps managers see the estimated cost of current work and which technician is carrying it.

## 4. Report: Repair Jobs by Status

**Purpose:** See the overall distribution of repair jobs across their workflow.

- Report type: Repair Jobs.
- Grouped by: Repair Status.
- Summary measure: Record Count.
- Dashboard visualization: Donut chart, with total count in the center.

**Verified demonstration-data snapshot:**

| Repair Status | Number of jobs |
| --- | ---: |
| Received | 3 |
| In Progress | 1 |
| Ready for Pickup | 9 |
| Completed | 2 |
| **Total** | **15** |

**Business value:** Gives an immediate view of the repair pipeline. In this snapshot, **Ready for Pickup** is the largest group, with 9 of 15 jobs.

## 5. Report: Technician Workload

**Purpose:** Count the number of Repair Jobs assigned to each technician and reveal unassigned jobs.

- Report type: Repair Jobs.
- Grouped by: Technician lookup.
- Summary measure: **Record Count**.
- Dashboard visualization: Horizontal bar chart.
- Unassigned Repair Jobs appear as a blank or dash (`-`) group.

**Verified demonstration-data snapshot:**

| Technician | Repair Jobs |
| --- | ---: |
| John Carter | 8 |
| Sarah Mitchell | 3 |
| David Chen | 1 |
| Unassigned | 3 |
| **Total** | **15** |

**Business value:** Highlights workload imbalance and assignment exceptions. A total count is useful, but it is not a direct measure of hours worked or task complexity. This report includes jobs in different statuses; it is **not** limited to currently active work.

## 6. Report: Completed Repairs

**Purpose:** Display a simple count of repairs marked Completed.

- Report type: Repair Jobs.
- Filter: Repair Status = `Completed`.
- Measure: Record Count.
- Dashboard visualization: Metric / number widget.
- Observed value: **2** completed repair jobs (`RJ-00008` and `RJ-00009`).
- Visual styling: Large **purple** number.

**Reporting scope:** The metric counts **all completed repairs in the available sample**. A reliable monthly metric would require a completion-date field and an appropriate date filter.

The KPI's purple color is presentation styling, not a performance threshold or service-level indicator.

## 7. Report: High-Cost Repairs

**Purpose:** Surface repair jobs whose **Estimated Repair Cost is at least CAD 150**, a useful illustrative threshold for this small dataset.

- Report type: Repair Jobs.
- Filter: Estimated Repair Cost **greater than or equal to CAD 150**.
- Source report columns: Repair Job Name, Customer, Technician, Device Category, Repair Status, Estimated Repair Cost, Actual Repair Cost.
- Dashboard visualization: Table.
- Final dashboard table columns: **Repair Job Name, Technician, Repair Status, Estimated Repair Cost**.

**Verified demonstration-data snapshot:**

| Repair Job | Technician | Repair Status | Estimated Repair Cost |
| --- | --- | --- | ---: |
| `RJ-00003` | David Chen | Ready for Pickup | CAD 180 |
| `RJ-00006` | John Carter | Ready for Pickup | CAD 180 |
| `RJ-00007` | Sarah Mitchell | Ready for Pickup | CAD 300 |
| `RJ-00015` | John Carter | In Progress | CAD 150 |
| **Total (4 jobs)** | | | **CAD 810** |

The full report also shows **CAD 555** of recorded actual repair costs across these four rows, but blank actual costs are still present. This figure is **not** final revenue or profitability.

**Threshold rationale:** In the demonstration dataset, the highest estimated repair cost was CAD 300; a CAD 500 cutoff would have returned no records. CAD 150 provides a useful illustrative threshold for comparing higher-value jobs within this sample. The cutoff is **not** an industry standard.

## 8. Dashboard implementation

The dashboard was created using five saved Repair Jobs reports and Salesforce chart, metric, and table widgets. The final layout groups information as follows:

- **First row:** In Progress Repair Jobs; Repair Jobs by Status; Completed Repairs.
- **Second row:** Technician Workload; High-Cost Repairs.

The High-Cost Repairs table includes **Estimated Repair Cost** alongside Repair Job Name, Technician, and Repair Status, making the report's threshold directly understandable. The dashboard was saved and checked after the widget changes.

## 9. Dashboard verification and data interpretation

The following values were observed in the Salesforce report and dashboard screenshots:

| Indicator | Observed value | Interpretation |
| --- | ---: | --- |
| Total Repair Jobs | 15 | Demonstration records across the available statuses |
| Total Estimated Repair Cost | CAD 1,635 | Sum across the 15-record Repair Jobs report |
| Total Actual Repair Cost | CAD 1,055 | Sum of currently populated actual costs; not final revenue |
| Completed Repairs | 2 | All-time Completed records in the sample |
| In Progress estimated value | CAD 150 | One In Progress job assigned to John Carter |
| High-Cost Repairs | 4 | Estimated cost at least CAD 150 |
| High-Cost estimated value | CAD 810 | Combined estimates for the four qualifying jobs |
| Unassigned jobs | 3 | Workload chart's blank Technician group |

**Snapshot limitation:** These totals are from the sample records visible when screenshots were taken and will change as Repair Jobs are added or updated. Salesforce dashboard widgets can show their own refresh timestamps; a screenshot is a point-in-time record, not a live query.

## 10. Configuration evidence

| Filename | Evidence |
| --- | --- |
| `17 Repair Jobs by Status.png` | Report with donut chart and status counts |
| `18 Completed Repairs.png` | Completed Repairs source report with 2 records |
| `19 Technician Workload.png` | Report grouped by technician with record counts |
| `20 High Cost Repairs.png` | Source report showing the CAD 150 cutoff and four qualifying records |
| `23 TechFix Service Manager Dashboard.png` | Final five-component dashboard, including the purple KPI and high-cost table's Estimated Repair Cost |

The **In Progress Repair Jobs** bar chart is visible in the final dashboard screenshot as part of the complete reporting experience.

## 11. Skills demonstrated

- Configuring custom-object Salesforce reports and filters.
- Grouping by custom fields and lookup relationships.
- Distinguishing **Record Count** from **Sum of Estimated Repair Cost**.
- Building charts, a metric KPI, and a detailed table on one dashboard.
- Using a reporting threshold appropriate to the available data.
- Interpreting incomplete operational cost data carefully.
- Validating report values against dashboard widgets and saving a final evidence screenshot.

## 12. Outcome

Module 4 delivered a verified, five-component **TechFix Service Manager Dashboard**. It allows a service manager to quickly review repair-stage distribution, technician workload, active repair value, completed-job count, and higher-cost repair jobs, using the project's existing Repair Job data.

