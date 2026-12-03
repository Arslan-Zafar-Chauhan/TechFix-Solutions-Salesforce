# TechFix Solutions — Salesforce Service Management

**A Salesforce Administrator portfolio project** built in Salesforce Developer Edition to demonstrate how a repair-service business can track customer devices, coordinate technician assignments, enforce data quality, monitor operations, and automate follow-up work.

> **Project type:** Hands-on demonstration project using fictional/sample data. This is not a production deployment or a claim of professional Salesforce employment.

## Project at a glance

| Area | Implementation |
| --- | --- |
| Platform | Salesforce Lightning Experience · Developer Edition |
| Data model | Standard **Account** plus custom **Repair Job** and **Technician** objects |
| Business logic | Validation rules, picklists, lookup relationships, and a Cost Variance formula |
| User experience | Custom app navigation, page/compact layouts, list views, and activity tracking |
| Analytics | Five-component **TechFix Service Manager Dashboard** |
| Automation | Four active record-triggered Flows, including a scheduled path and email notifications |
| Verification | Sample-record tests, Flow debugging, task visibility, and confirmed delivery to a test email inbox |

## Business problem

An electronics repair service needs a reliable way to record customer devices, understand the stage of each repair, assign technicians based on relevant skills, and keep staff informed when follow-up is required. Managing this work across disconnected records makes it harder to maintain accurate information or spot operational bottlenecks.

**TechFix Solutions** brings these processes into a single Salesforce application. It is organized around individual repair jobs and connects each job to its customer and, when applicable, an assigned technician.

## Solution overview

### Data model

```mermaid
erDiagram
    ACCOUNT o|--o{ REPAIR_JOB : customer
    TECHNICIAN o|--o{ REPAIR_JOB : assigned_to
```

- **Account (standard):** Stores customer information, including the demonstration Customer Email field used for notifications.
- **Repair Job (`Repair_Job__c`):** Tracks device category, brand, reported issue, status, dates, estimated and actual costs, and the assigned technician.
- **Technician (`Technician__c`):** Holds specialization, availability status, and other technician details.

The **Cost Variance** formula compares Actual Repair Cost against Estimated Repair Cost. Blank amounts are treated as zero in the configured formula, so a negative variance before an actual cost is entered must **not** be interpreted as a realized saving.

### Data quality and interface

Validation rules prevent a completed repair from having no actual cost, reject negative repair costs, and require key details when a repair is **In Progress** or **Completed**. Record layouts expose relevant information alongside the **Activity** panel, where follow-up tasks associated with a repair can be reviewed.

### Reports and dashboard

![TechFix Service Manager Dashboard](Screenshots%20%26%20Demonstrations/23%20TechFix%20Service%20Manager%20Dashboard.png)

The dashboard includes:

| Component | Business question answered |
| --- | --- |
| Repair Jobs by Status | How are repairs distributed across workflow stages? |
| Technician Workload | How many jobs are assigned to each technician or unassigned? |
| In Progress Repair Jobs | What is the estimated value of active repairs by technician? |
| Completed Repairs | How many jobs are currently marked Completed? |
| High-Cost Repairs | Which repairs meet the configured **CAD 150 estimated-cost threshold**? |

**Example reporting snapshot:** 15 sample Repair Jobs, including 2 Completed, 3 unassigned, and 4 meeting the high-cost filter. These are point-in-time sample figures, not live production metrics. The CAD 150 threshold was chosen for the demonstration dataset; it is not presented as an industry benchmark.

## Automation design

| Flow | Trigger and outcome |
| --- | --- |
| **Create Pickup Follow-Up Task V2** | When a Repair Job transitions to **Ready for Pickup**, create a Task linked to that job for customer follow-up. |
| **TechFix - Auto Assign Technician** | On creation of a repair with a Device Category and no assigned technician, select an active specialist; if none matches, create a manual-assignment Task. |
| **Escalate Overdue Repair Jobs** | Schedule a check **seven days after a qualifying create/update event** when status is **In Progress**. Recheck the current job status before creating a high-priority Task and an internal email action. |
| **Send Repair Completion Email** | When a repair first meets the **Completed** and Actual Repair Cost conditions, retrieve its Account, check for Customer Email, and send the completion notification. |

**Technician matching:** The Flow formula uses **Apple Devices** as the target specialization for Apple-branded repairs; otherwise, it uses Device Category. A matching active technician is selected by ascending Name order. This is a simple rule-based assignment demonstration, not a workload-balancing algorithm.

### Verified testing

- The pickup follow-up Task was observed in the **RJ-00011** Activity Timeline; an unrelated edit did not create a duplicate in that test.
- Technician assignment was exercised for Laptop and Phone repairs, with a manual Task fallback for a repair without a matching active specialist. A repair with an already assigned technician did not enter the auto-assignment flow.
- The escalation scheduled path, status recheck, Task configuration, and email action were debugged or inspected. **A completed live seven-day email delivery has not been established.**
- The completion notification was **received in a demonstration inbox** for **RJ-00009**, showing the correct job number and **CAD 150** actual cost. No duplicate notification was observed in the follow-up edit test.

![Pickup follow-up visible on a Repair Job](Screenshots%20%26%20Demonstrations/13%20Repair%20Job%20Activity%20Timeline.png)

## Detailed documentation

The implementation is documented in five modules:

1. [Data Model and Relationships](Project%20Documentation/01%20Data%20Model%20and%20Relationships.md)
2. [User Experience](Project%20Documentation/02%20User%20Experience.md)
3. [Validation Rules and Business Logic](Project%20Documentation/03%20Validation%20Rules%20and%20Business%20Logic.md)
4. [Reports and Dashboards](Project%20Documentation/04%20Reports%20and%20Dashboards.md)
5. [Flows and Automation](Project%20Documentation/05%20Flows%20and%20Automation.md)

Additional annotated configuration screenshots are stored in **Screenshots & Demonstrations**. These show actual Salesforce settings and example records rather than mock-ups.

## Design decisions and limitations

- **Account as customer:** A simple service-model choice. A larger implementation might use **Contact** records for individual customer communication and more granular relationship management.
- **Transition-based triggers:** Reduce repeated actions from unrelated updates, but are not a universal duplicate-detection mechanism for all previous Tasks or emails.
- **Escalation timing:** Based on a qualifying Flow trigger and a seven-day offset, not a separately stored *In Progress Start* timestamp.
- **Assignment:** Matches specialization and chooses the first eligible technician alphabetically; it does not yet take capacity, availability schedules, or workload distribution into account.
- **Demonstration data:** Includes fictional/sample records and a controlled email delivery test. No live customer messaging or production business outcomes are claimed.

## Skills demonstrated

Salesforce configuration · Custom objects and fields · Lookup relationships · Formula fields · Validation rules · Page layouts · List views · Reports and dashboards · Record-triggered Flow Builder · Scheduled paths · Get/Update/Create Records · Decision branches · Email actions · Functional testing · Documentation

---

**Built as a Salesforce Certified Platform Administrator portfolio project.** The focus is on communicating the business requirement, explaining the configuration, and showing evidence of how it was tested.
