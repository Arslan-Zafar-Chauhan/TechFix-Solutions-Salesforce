# TechFix Solutions — Module 2: User Experience

**Project:** TechFix Solutions Salesforce Administration Portfolio  
**Platform:** Salesforce Developer Edition  
**Module status:** Completed  
**Role demonstrated:** Salesforce Administrator

## 1. Business scenario

Technicians and service staff need to open repair records quickly, identify the customer and assigned technician, see the device details and repair status, and act on follow-up work. A useful Salesforce application needs more than a sound data model: users also need views and layouts that put the right information within reach.

Module 2 focuses on making the data model from Module 1 practical for day-to-day repair operations.

## 2. User-experience objectives

The Salesforce interface should help staff:

1. Open Repair Jobs and Technician records from dedicated tabs.
2. Identify a repair using its record number and key operational fields.
3. Review and edit repair details in a clear record layout.
4. Browse multiple Repair Jobs in a list view.
5. Access customer and technician relationships without duplicating data.
6. See activities and follow-up tasks associated with a repair.

## 3. Configuration implemented

| Feature | Configuration | Why it matters |
| --- | --- | --- |
| Object tabs | Repair Jobs and Technicians made accessible through the TechFix Solutions application. | Gives users direct entry points to the main operational records. |
| Page layouts | Repair Job and Technician layouts configured with relevant fields. | Organizes information for reading and editing. |
| Compact layouts | Compact-layout configuration included for key record information. | Makes important attributes easier to recognize in record headers. |
| List views | Repair Jobs can be browsed in list form, including the **All** view. | Supports quickly locating and reviewing multiple repair records. |
| Related lists | Parent-record relationships configured in the broader app where applicable. | Helps users navigate customer and technician repair history. |
| Activity Timeline | An Activity panel is displayed to the **right** of the Repair Job details. | Makes follow-up tasks visible in the context of the repair. |

### Repair Job record-page composition

The implemented Repair Job record page presents a **Details** section on the left and an **Activity** panel on the right, rather than a separate **Related** tab. This arrangement places repair details alongside follow-up work.

Lookup fields such as **Customer** and **Technician** are displayed on the Repair Job; their existence does not require a dedicated Related tab on that record page.

## 4. Repair Job record-page experience

The tested Repair Job interface displays a record header with:

- Repair Job name / number, such as `RJ-00011`.
- Repair Status.
- Customer.
- Technician.
- Device Category.
- Brand.

The **Details** section displays operational and financial information, including problem description, date received, estimated repair cost, actual repair cost, and cost variance, as well as record ownership and audit information.

### Observed example: RJ-00011

The sample Repair Job `RJ-00011` showed:

| Field | Observed example |
| --- | --- |
| Repair Status | Ready for Pickup |
| Device Category | Desktop |
| Brand | HP |
| Estimated Repair Cost | CAD 100.00 |
| Actual Repair Cost | Blank at the time of capture |
| Cost Variance | CAD -100.00 |

Because the Cost Variance formula treats blank fields as zero (Module 1), the negative result in this example is expected. It should not be presented as a completed-repair cost comparison while Actual Repair Cost remains blank.

The record also had populated Customer and Technician lookup fields.

## 5. Activity Timeline and automation integration

The most compelling user-experience example is the Activity panel beside Repair Job `RJ-00011`.

When the repair was moved to **Ready for Pickup**, the record-triggered flow **Create Pickup Follow-Up Task V2** created a Task linked to that Repair Job. The Activity Timeline displayed the task with the subject:

> Contact customer - Device ready for pickup

The screenshot shows the generated Task within the repair's **Upcoming & Overdue** activity area. This is evidence that the automation-generated Task was correctly related to the Repair Job and visible to the user, rather than existing as an unlinked Task elsewhere in Salesforce.

A subsequent edit to the repair's Problem Description did not create a duplicate pickup Task.

The Task's creation and association with the triggering Repair Job are detailed in Module 5, including the **Related To ID** mapping.

## 6. Repair Job list views

The **All** list view was observed showing 15 Repair Jobs (`RJ-00001` through `RJ-00015`). In the captured configuration, it displayed the **Repair Job Name** column.

Additional columns such as Customer, Device Category, Repair Status, Technician, and Estimated Repair Cost could be added as a future usability enhancement.

The list view supports fast navigation between repairs; it also demonstrates standard Salesforce navigation and list-management capabilities.

## 7. Configuration evidence

| Screenshot | Evidence |
| --- | --- |
| `08 Repair Job Page Layout.png` | Repair Job page-layout configuration |
| `09 Technician Page Layout.png` | Technician page-layout configuration |
| `10 Repair Job Compact Layout.png` | Repair Job compact-layout configuration |
| `11 Repair Job List View.png` | Repair Jobs list view showing the sample records |
| `12 Repair Job Record Page.png` | Repair Job `RJ-00015` record details |
| `13 Repair Job Activity Timeline.png` | Repair Job `RJ-00011` and linked pickup follow-up Task |

## 8. Verification summary

- A Repair Job record could be opened and its details reviewed.
- The record header exposed key repair information.
- The Activity panel appeared to the right of the Details section.
- An automation-generated pickup Task appeared on the intended Repair Job record (`RJ-00011`).
- The **All** list view displayed 15 Repair Job records in the reviewed initial capture.

## 9. Outcome

Module 2 transformed the underlying Repair Job and Technician records into an interface for repair tracking. It combines familiar list and record navigation with visible operational follow-up work. The page layout also gives staff immediate context for the next action without switching away from the Repair Job.

The design demonstrates Salesforce Administrator capabilities in **app navigation, page layouts, compact layouts, list views, and activity management**. Its strongest verified evidence is the connection between the record details and the pickup follow-up Task displayed on the same page.

