# TechFix Solutions — Module 1: Data Model and Relationships

**Project:** TechFix Solutions Salesforce Administration Portfolio  
**Platform:** Salesforce Developer Edition  
**Module status:** Completed  
**Role demonstrated:** Salesforce Administrator

## 1. Business scenario

TechFix Solutions is a fictional electronics-repair business. Its staff need a consistent way to record devices received from customers, track the progress of each repair, identify the technician responsible, and compare estimated and actual costs. Using disconnected notes or spreadsheets would make it harder to find a repair's status, see technician workloads, and report on costs.

The Salesforce application models that work in related records so the company can manage each repair from intake through completion.

## 2. Requirements and design objectives

The application must allow staff to:

1. Associate a repair with a customer account.
2. Identify the device brand, category, reported problem, and date received.
3. Track the repair through defined status values.
4. Link a technician to a repair without storing that technician's details repeatedly.
5. Capture estimated and actual repair costs and calculate their difference.
6. Use the structured data later for validation, reporting, dashboards, and automation.

## 3. Salesforce objects

| Object | Type | API name | Purpose |
| --- | --- | --- | --- |
| Account | Standard | `Account` | Represents a customer. |
| Repair Job | Custom | `Repair_Job__c` | Represents one device repair and its lifecycle. |
| Technician | Custom | `Technician__c` | Stores information about technicians available for repair work. |

**Why reuse Account?** Salesforce already provides a standard Account record for customer information. Reusing it avoids creating a redundant customer object and allows repair history to be related to an existing customer record.

## 4. Relationship design

```mermaid
erDiagram
    ACCOUNT o|--o{ REPAIR_JOB : "Customer lookup"
    TECHNICIAN o|--o{ REPAIR_JOB : "Technician lookup"
```

| Field on Repair Job | Relationship | Meaning |
| --- | --- | --- |
| Customer (`Customer__c`) | Lookup to Account | One Account can be referenced by multiple Repair Jobs. |
| Technician (`Technician__c`) | Lookup to Technician | One Technician can be referenced by multiple Repair Jobs. |

**Why lookup relationships?** Repair Jobs, Accounts, and Technicians must remain distinct records. Lookup relationships make it possible to reuse customer and technician information across repairs and allow a technician to be unassigned at the start of the repair process. The project does not use master-detail relationships between these objects.

## 5. Repair Job fields

| Field label | Configuration / purpose |
| --- | --- |
| Repair Job Name | Auto Number; generates references such as `RJ-00011`. |
| Customer | Lookup to Account. |
| Technician | Lookup to Technician. |
| Brand | Picklist describing the manufacturer. |
| Device Category | Picklist describing the device type. |
| Repair Status | Picklist tracking the repair lifecycle. |
| Problem Description | Records the issue reported for the device. |
| Date Received | Date the device entered the repair process. |
| Estimated Repair Cost | Currency amount entered during assessment. |
| Actual Repair Cost | Currency amount entered when the repair is completed. |
| Cost Variance | Formula comparing actual and estimated costs. |

### Picklist configuration

- **Brand:** Apple, ASUS, Dell, HP, Lenovo, Microsoft, Samsung, Other.
- **Device Category:** Laptop, Desktop, Tablet, Phone, Gaming Console, Other.
- **Repair Status:** The sample records and final dashboard confirm the values **Received**, **In Progress**, **Ready for Pickup**, and **Completed**. These are the verified statuses used throughout this portfolio.

The status values establish the vocabulary used by later business rules and flows. For example, a repair changing to **Ready for Pickup** can create a follow-up task; a repair changing to **Completed** can trigger a completion email when required information is available.

### Cost Variance formula

```salesforce
Actual_Repair_Cost__c - Estimated_Repair_Cost__c
```

The formula's blank-field behavior is configured to **Treat blank fields as zero**.

Interpretation:

- A positive result means the actual cost exceeded the estimate.
- A zero result means the actual and estimated amounts match.
- A negative result means the actual cost was below the estimate.

When Actual Repair Cost is blank, the formula treats it as zero. The resulting negative variance is **not** a confirmed saving until the actual cost has been entered. Separate validation rules (Module 3) enforce appropriate cost entry and prevent negative input values.

## 6. Technician fields

The Technician object includes:

| Area | Fields |
| --- | --- |
| Identification | Technician Name, Primary Specialization |
| Experience and compensation | Years of Experience, Hourly Rate |
| Contact information | Phone, Email |
| Address | Street, City, Province, Postal Code |
| Employment details | Hiring Date, Active |

**Active** is a checkbox used later by the technician-assignment flow. **Primary Specialization** supports matching technicians to repair categories or other configured specialization rules. Keeping these attributes on the Technician object means the same technician can be assigned to many repairs while their details are maintained in one place.

## 7. Implementation and verification

1. Created the custom Repair Job and Technician objects in Object Manager.
2. Added the required fields and defined the active picklist options.
3. Created Customer and Technician lookup fields on Repair Job.
4. Added the Cost Variance formula and configured blank handling.
5. Entered sample customers, technicians, and Repair Job records to verify that lookups and calculations worked as intended.

The project dataset contains **15 sample Repair Jobs**, identified as `RJ-00001` through `RJ-00015` in the verified reporting snapshot. Repair Job `RJ-00011` was also used in automation testing.

### Configuration evidence

| Evidence file | Configuration demonstrated |
| --- | --- |
| `01 Repair Job Fields.png` | Repair Job object and custom fields |
| `02 Technician Fields.png` | Technician object and custom fields |
| `03 Customer Lookup.png` | Repair Job to Account lookup |
| `04 Technician Lookup.png` | Repair Job to Technician lookup |
| `05 Cost Variance Formula.png` | Cost Variance formula and blank-field handling |
| `06 Sample Repair Job.png` | Example Repair Job with related customer and technician |
| `07 Data Model.png` | Relationship overview |

## 8. Outcome

Module 1 produced a structured, reusable foundation for the rest of the TechFix Solutions application. The three-object model supports user-interface configuration (Module 2), validation rules (Module 3), reports and dashboards (Module 4), and record-triggered automations (Module 5).

