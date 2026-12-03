# TechFix Solutions — Module 5: Flows and Automation

**Project:** TechFix Solutions Salesforce Administration Portfolio  
**Platform:** Salesforce Developer Edition  
**Module status:** Completed; four active flows and selected live test results verified  
**Role demonstrated:** Salesforce Administrator  
**Evidence:** Flow Builder configurations, automation test scenarios, and a received completion email

## 1. Business scenario

TechFix Solutions tracks customer device repairs in Salesforce. Without automation, staff would need to remember to follow up when a device is ready, choose an appropriate technician for every new job, monitor overdue work, and manually notify customers when repairs are complete.

Module 5 uses **record-triggered Salesforce Flows** to automate these tasks while preserving manual follow-up when the data does not allow an automatic decision.

All four TechFix flows were shown as **Active** in Salesforce Setup → Flows:

| Active flow label | Trigger | Primary outcome |
| --- | --- | --- |
| `Create Pickup Follow-Up Task V2` | Repair Job updated | Creates a customer-contact Task when a job becomes Ready for Pickup |
| `TechFix - Auto Assign Technician` | Repair Job created | Assigns a matching active technician or creates a manual assignment Task |
| `Escalate Overdue Repair Jobs` | Repair Job created or updated | Rechecks the job after a seven-day scheduled path, then creates a high-priority Task and sends an internal escalation email if still In Progress |
| `Send Repair Completion Email` | Repair Job updated | Emails the customer when the job becomes Completed and has an actual repair cost, provided a customer email address exists |

An earlier version of the pickup flow is inactive; the active **V2** flow is the implementation covered here.

## 2. Flow 1 — Create Pickup Follow-Up Task V2

### Purpose

When a repair becomes ready for collection, the responsible user should receive a Task to contact the customer. The Task should remain linked to the Repair Job so that it appears in the job's Activity timeline.

### Trigger

- Flow type: Record-triggered.
- Object: Repair Job (`Repair_Job__c`).
- Trigger: **A record is updated**.
- Entry condition: Repair Status **Equals `Ready for Pickup`**.
- For updated records: **Only when a record is updated to meet the condition requirements**.
- Optimize for: **Actions and Related Records**, meaning after-save processing.
- Immediate path: **Create Pickup Follow-Up Task** (Create Records).

### Task fields

| Task field | Configured value |
| --- | --- |
| Object | Task |
| Subject | `Contact customer - Device ready for pickup` |
| Due Date Only | Running Flow Interview → CurrentDate |
| Assigned To ID | Running User → Id |
| Priority | Normal |
| Status | Not Started |
| Related To ID | Triggering `Repair_Job__c` → Record ID |

The **Related To ID** mapping is particularly important: it associates the new Task with the triggering repair and lets a user find the follow-up in that record's Activity panel.

### Test evidence and interpretation

The test using **RJ-00011** showed a follow-up Task after the Repair Status changed to **Ready for Pickup**, and an unrelated subsequent field edit did not create another Task.

The entry-condition option limits repeated triggering while a record continues to meet the status condition. This is a **transition-based guard**, not a general check for all previously existing matching Tasks.

**Business value:** Reduces missed customer follow-ups and keeps a visible record of the next action.

## 3. Flow 2 — TechFix - Auto Assign Technician

### Purpose

Automatically assign a repair to an active technician with the appropriate specialization, while providing a fallback when a matching technician is unavailable.

### Trigger

- Flow type: Record-triggered, after save (**Actions and Related Records**).
- Object: Repair Job.
- Trigger: **A record is created**.
- Entry conditions: **All Conditions Are Met (AND)**:
  - Technician **Is Null = True**.
  - Device Category **Is Null = False**.

Consequently, the flow does not attempt to replace a technician already specified when the Repair Job is created.

### Matching formula

The flow's **Text formula resource** is named `fTargetSpecialization`:

```salesforce
IF(
    ISPICKVAL({!$Record.Brand__c}, "Apple"),
    "Apple Devices",
    TEXT({!$Record.Device_Category__c})
)
```

- For an **Apple**-branded repair, the desired specialization is **Apple Devices**.
- For all other brands, the desired specialization is the **Device Category** value (for example, Laptop or Phone).

### Record lookup and decision

The **Find Active Technician** Get Records element queries the Technician object with both conditions:

1. Active **Equals True**.
2. Primary Specialization **Equals `fTargetSpecialization`**.

The records are sorted by **Name, ascending**, and the **first** matching record is stored with its fields.

The **Technician Found?** Decision tests whether the returned Technician record **Is Null = False**.

### Branches

| Decision outcome | Element | Result |
| --- | --- | --- |
| Technician Found | **Assign Matching Technician** (Update Records) | Updates the triggering Repair Job's Technician lookup with the Technician record ID returned by Get Records |
| No Technician Found | **Create Manual Assignment Task** (Create Records) | Creates a Task so the running user can assign a technician manually |

The fallback Task is configured as follows:

| Task field | Configured value |
| --- | --- |
| Subject | `Manual technician assignment required` |
| Due Date Only | Running Flow Interview → CurrentDate |
| Assigned To ID | Running User → Id |
| Priority | Normal |
| Status | Not Started |
| Related To ID | Triggering Repair Job → Record ID |

### Test evidence and interpretation

Verified scenarios included:

- **Laptop** repair automatically assigned to **John Carter**.
- **Phone** repair automatically assigned to **Sarah Mitchell**.
- A **Desktop** repair with no suitable active match caused a manual assignment Task to be created.
- A new **Tablet** repair with a technician already selected did not enter the auto-assignment flow.

The Apple-specific formula is confirmed by the Flow Builder configuration. A separate live Apple-device assignment result is not included in the evidence set.

**Business value:** Saves manual triage time, respects explicit technician assignments, and gives staff a controlled exception path.

## 4. Flow 3 — Escalate Overdue Repair Jobs

### Purpose

Identify repairs that remain **In Progress** seven days after an eligible creation/status transition and prompt internal staff to investigate delays.

### Trigger and scheduled path

- Flow type: Record-triggered; optimized for **Actions and Related Records**.
- Object: Repair Job.
- Trigger: **A record is created or updated**.
- Entry condition: Repair Status **Equals `In Progress`**.
- For updated records: **Only when a record is updated to meet the condition requirements**.
- Scheduled path label: **7-Day Repair Escalation**.
- Scheduled path time source: **When `Repair_Job__c` is Created or Updated**.
- Offset: **7 Days After** the time source.

The immediate branch does not have an action in the observed flow canvas. The escalation logic is on the **scheduled path**.

**Timing precision:** This is a delay from the qualifying trigger event. It is not a separate calculation of elapsed hours from a stored **In Progress Start Date** field. If a job leaves and later re-enters In Progress, another qualifying transition can establish a new schedule.

### Recheck and decision

When the scheduled path executes:

1. **Get Current Repair Job** retrieves the Repair Job whose Record ID equals the triggering record's ID.
2. **Still In Progress?** checks two conditions with AND:
   - The retrieved Repair Job record ID **Is Null = False**.
   - Its current Repair Status **Equals `In Progress`**.
3. If both conditions are true, the **Escalation Required** branch runs.
4. If either condition is false, the default branch ends without creating an escalation Task or sending its email.

Re-querying the Repair Job at the scheduled time helps prevent an escalation if the job has already progressed to a different status.

### Escalation Task

The **Create Repair Escalation Task** element creates a Task with:

| Task field | Configured value |
| --- | --- |
| Subject | `Repair overdue - Follow up with technician` |
| Description | Indicates the repair has remained In Progress for seven days |
| Due Date Only | Running Flow Interview → CurrentDate |
| Assigned To ID | Running User → Id |
| Priority | High |
| Status | Not Started |
| Related To ID | Triggering Repair Job → Record ID |

### Escalation email

After the Task element, the **Send Repair Escalation Email** action is configured to:

- Send to **Running User → Email**, making it an **internal notification**, not an email directly to the customer or technician.
- Use sender type **CurrentUser**.
- Leave CC and BCC blank.
- Compose email content within the Send Email action rather than select a stored template.
- Explain that a repair remains In Progress, request follow-up with the assigned technician and a customer update, and state that a high-priority Salesforce Task was created.

### Evidence and limitations

The screenshots verify the seven-day offset, current-record lookup, Decision conditions, Task settings, and email action configuration. **A successful live seven-day email delivery is not established by the evidence set.** A queued scheduled interview is not equivalent to completed execution.

**Business value:** Creates a repeatable escalation workflow while checking the latest Repair Job status before taking action.

## 5. Flow 4 — Send Repair Completion Email

### Purpose

Notify the customer when their repair is completed, including the Repair Job identifier and final repair cost.

### Trigger

- Flow type: Record-triggered, after save (**Actions and Related Records**).
- Object: Repair Job.
- Trigger: **A record is updated**.
- Entry conditions: **All Conditions Are Met (AND)**:
  - Repair Status **Equals `Completed`**.
  - Actual Repair Cost **Is Null = False**.
- For updated records: **Only when a record is updated to meet the condition requirements**.

This flow works alongside the validation rule requiring an Actual Repair Cost when a Repair Job is marked Completed.

### Customer lookup and email-availability decision

The **Get Customer Account** element queries the **Account** object where:

- Account ID **Equals** the triggering Repair Job's **Customer** lookup.
- Only the first matching Account is stored (Account ID is unique).

The **Customer Email Available?** Decision uses AND:

1. Retrieved Customer Account → Account ID **Is Null = False**.
2. Retrieved Customer Account → Customer Email **Is Null = False**.

If both are true, the **Email Available** branch proceeds to Send Email. Otherwise, the default branch ends without sending.

### Send Email configuration

| Setting | Configured value |
| --- | --- |
| Email action | Send Repair Completion Email |
| Recipient Addresses | Get Customer Account → Customer Email |
| Sender Type | CurrentUser |
| Sender Email Address | No separate address entered in the observed settings |
| CC/BCC | None |
| Content option | Compose Email Content |
| Subject | `TechFix Solutions - Your Repair Is Complete` |

The email body uses record values including:

```text
Repair Job: {!$Record.Name}
Final Repair Cost: CAD {!$Record.Actual_Repair_Cost__c}
```

It also tells the recipient that the repair is complete, that the device is ready for pickup, and that they may contact TechFix Solutions to arrange collection or ask questions.

The Customer Email field used for notification is stored on the Account record, not on the Technician.

### Actual delivery evidence

A completion email was received in the **configured demonstration inbox**:

| Received email detail | Observed value |
| --- | --- |
| Subject | TechFix Solutions - Your Repair Is Complete |
| Repair Job | `RJ-00009` |
| Final Repair Cost | **CAD 150** |
| Delivery evidence | Email visibly received in inbox |

This supports a **successful completion-notification delivery test to the test recipient**. It does not imply that emails were sent to real customers.

**Business value:** Reduces manual customer notifications and provides consistent completion details drawn from the Repair Job.

## 6. Test summary

| Flow | Scenario | Evidence / result |
| --- | --- | --- |
| Pickup Follow-Up | Update RJ-00011 to Ready for Pickup | Follow-up Task created and visible in Activity timeline |
| Pickup Follow-Up | Edit another field while status remains Ready for Pickup | No duplicate follow-up Task observed in the earlier test |
| Auto-Assign Technician | Create Laptop job without Technician | Assigned John Carter |
| Auto-Assign Technician | Create Phone job without Technician | Assigned Sarah Mitchell |
| Auto-Assign Technician | Create Desktop job without matching active specialization | Manual assignment Task created |
| Auto-Assign Technician | Create pre-assigned Tablet job | Automatic assignment not triggered |
| Overdue Repair Escalation | Qualifying In Progress job reaches scheduled delay | **Configuration verified; live delayed Task/email delivery not established by supplied evidence** |
| Repair Completion Email | Complete RJ-00009 with Actual Repair Cost CAD 150 and a test Account email | Email received with correct Repair Job number and cost |

## 7. Screenshot evidence inventory

The evidence index below maps each flow's design and configuration to supporting screenshots.

### Flow inventory and Pickup Follow-Up

| Screenshot | Subject |
| --- | --- |
| `24 Active TechFix Flows.png` | Four active TechFix flows in Setup |
| `25 Pickup Follow Up Flow.png` | Pickup follow-up canvas |
| `26 Pickup Flow Trigger.png` | Status transition and after-save trigger |
| `27 Pickup Flow Task Configuration.png` | Task fields, including Related To ID |

### Auto-Assign Technician

| Screenshot | Subject |
| --- | --- |
| `28 Auto Assign Technician Flow.png` | Full matching/fallback flow |
| `29 Auto Assign Trigger.png` | Create trigger; Technician blank and category populated |
| `30 Find Active Technician.png` | Active specialization lookup |
| `31 Technician Found Decision.png` | Matching decision |
| `32 Assign Matching Technician.png` | Repair Job lookup update |
| `33 Manual Assignment Task.png` | No-match fallback Task |
| `34 Target Specialization Formula.png` | Apple-brand exception and category matching formula |

### Overdue Repair Escalation

| Screenshot | Subject |
| --- | --- |
| `35 Overdue Repair Escalation Flow.png` | Scheduled path, recheck, Task, and email |
| `36 Escalation Trigger.png` | In Progress entry conditions |
| `37 Escalation Scheduled Path.png` | Seven days after trigger |
| `38 Escalation Get Repair Job.png` | Current-job lookup |
| `39 Escalation Decision.png` | Current status check |
| `40 Escalation Task.png` | High-priority follow-up Task |
| `41 Escalation Email.png` | Email action subject and body |
| `42 Escalation Email Recipients.png` | Running-user email destination |
| `43 Escalation Email Sender.png` | Current-user sender setting |

### Repair Completion Email

| Screenshot | Subject |
| --- | --- |
| `44 Repair Completion Email Flow.png` | Flow canvas |
| `45 Completion Email Trigger.png` | Completed status and actual-cost conditions |
| `46 Get Customer Account.png` | Account lookup by Repair Job Customer |
| `47 Customer Email Decision.png` | Account and email address checks |
| `48 Completion Email Recipients.png` | Account Customer Email mapping |
| `49 Completion Email Sender.png` | Current-user sender |
| `50 Completion Email Content.png` | Email subject and body merge fields |
| `51 Completion Email Received.png` | Delivered test email for RJ-00009 |


## 8. Design decisions and limitations

1. **Tasks link to repair records.** Both follow-up and exception Tasks use Related To ID = triggering Repair Job ID so that staff can find them in Activity.
2. **Changes trigger relevant actions.** Pickup and completion emails require a transition into their status-based conditions. This reduces repeated actions from unrelated updates.
3. **Technician matching is rule-based.** The formula prioritizes Apple Devices for Apple-branded repairs and otherwise matches Device Category. The selected record is the first alphabetically by Name if multiple active technicians qualify.
4. **No-match scenarios are visible.** A manual assignment Task is created when no active specialist matches.
5. **Escalation rechecks current state.** The seven-day scheduled path queries the Repair Job again before escalating.
6. **Delivery claims match evidence.** The completed-repair email was received in the test inbox. Escalation email delivery has not been demonstrated.
7. **Demonstration records are used.** The email test proves delivery to a configured test inbox, not notifications sent to production customers.

Potential future improvements include escalation to a shared service queue instead of the running user, separate tracking of In Progress start time, stronger duplicate protection based on existing Tasks, a technician-capacity allocation rule, and customer-facing email templates with consistent branding.

## 9. Skills demonstrated

- Building record-triggered after-save Flows with specific entry criteria.
- Configuring Task creation, due dates, ownership, and relationship IDs.
- Using Get Records, Decision branches, and Update Records.
- Creating a formula resource for conditional technician matching.
- Handling unsuccessful automation matches with manual follow-up Tasks.
- Building and reasoning about scheduled paths and checking fresh record state.
- Configuring Salesforce Send Email actions and merge fields.
- Testing automation outcomes and distinguishing configured behaviour from observed delivery.

## 10. Outcome

TechFix Solutions includes **four active automation flows** supporting pickup follow-ups, technician assignment, overdue repair escalation, and customer completion notifications.

Together with the data model, user experience, validation rules, reports, and dashboard described in Modules 1–4, these automations complete the core Salesforce Administrator portfolio build.

