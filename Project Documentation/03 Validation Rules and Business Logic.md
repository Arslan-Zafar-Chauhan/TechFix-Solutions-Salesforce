# TechFix Solutions — Module 3: Validation Rules and Business Logic

**Project:** TechFix Solutions Salesforce Administration Portfolio  
**Platform:** Salesforce Developer Edition  
**Module status:** Completed; validation rules configured and tested  
**Role demonstrated:** Salesforce Administrator

## 1. Business scenario

Repair technicians and service staff enter information at different stages of a device repair. Without safeguards, a user could accidentally mark a repair as completed before recording its cost, enter negative cost amounts, or start work without assigning a technician or describing the problem.

Module 3 introduces **Salesforce validation rules** to enforce minimum data quality at the appropriate stages of the repair lifecycle.

## 2. Business requirements

1. A repair marked **Completed** must have an Actual Repair Cost.
2. Estimated Repair Cost and Actual Repair Cost must not be negative.
3. A repair marked **In Progress** or **Completed** must have a Problem Description, Date Received, Estimated Repair Cost, and assigned Technician.
4. Staff should still be able to create a repair initially without every later-stage field being filled in.

The validation rules run when users attempt to save a Repair Job record. If a rule formula evaluates to `TRUE`, Salesforce blocks that save and displays the configured validation error.

## 3. Validation rule 1 — Actual cost required when completed

**Rule name:** `Actual_Cost_Required_When_Completed`

```salesforce
AND(
    ISPICKVAL(Repair_Status__c, "Completed"),
    ISBLANK(Actual_Repair_Cost__c)
)
```

**Explanation:** The rule blocks the save only when the status is **Completed** and Actual Repair Cost has not been supplied. A repair can remain in an earlier status with the actual cost blank.

**Business value:** Prevents staff from closing a repair without recording its final cost.

## 4. Validation rule 2 — Repair costs cannot be negative

**Rule name:** `Repair_Costs_Cannot_Be_Negative`

```salesforce
OR(
    Estimated_Repair_Cost__c < 0,
    Actual_Repair_Cost__c < 0
)
```

**Explanation:** The rule blocks a negative number in either currency field. It does **not** require both amounts to be populated; the Completed-specific rule handles the required Actual Repair Cost at the end of the process.

**Business value:** Prevents invalid negative repair charges from being saved as ordinary costs.

## 5. Validation rule 3 — Required information to start or complete work

**Rule name:** `In_Progress_or_Completed_Requires`

```salesforce
AND(
    OR(
        ISPICKVAL(Repair_Status__c, "In Progress"),
        ISPICKVAL(Repair_Status__c, "Completed")
    ),
    OR(
        ISBLANK(Problem_Description__c),
        ISBLANK(Date_Received__c),
        ISBLANK(Estimated_Repair_Cost__c),
        ISBLANK(Technician__c)
    )
)
```

**Explanation:** This is a two-part rule:

1. The Repair Status is **In Progress** or **Completed**.
2. At least one required field is blank.

Only when both parts are true does Salesforce block the save. The design therefore allows an initial Repair Job to be created before every operational detail has been entered, while requiring essential details before work advances.

**Business value:** Ensures repair staff know the problem, when the device arrived, the estimated cost, and who is responsible for the work.

## 6. Cost Variance — Related formula-field behavior

The Cost Variance field was built in Module 1 using:

```salesforce
Actual_Repair_Cost__c - Estimated_Repair_Cost__c
```

Its formula configuration is **Treat blank fields as zero**. Consequently, an in-progress repair with an estimated cost of CAD 100 and no actual cost can show a variance of **CAD -100**. That is expected under the chosen formula configuration; it should not be interpreted as an actual final saving until a final cost has been entered.

This formula is a calculated field, **not** a validation rule. The validation rules determine which user-entered values may be saved.

## 7. Test scenarios

The following test scenarios specify the expected outcomes of the configured rules. They distinguish the rule's intended save-blocking behavior from unrelated fields or validation logic.

| Scenario | Expected result | Rule |
| --- | --- | --- |
| Status = Completed; Actual Repair Cost blank | Save blocked | Rule 1 |
| Status = Completed; Actual Repair Cost populated; other mandatory fields populated | Save allowed (assuming no other errors) | Rules 1 and 3 satisfied |
| Estimated Repair Cost = -25 | Save blocked | Rule 2 |
| Actual Repair Cost = -10 | Save blocked | Rule 2 |
| Status = In Progress; no Technician assigned | Save blocked | Rule 3 |
| Status = In Progress; missing Problem Description | Save blocked | Rule 3 |
| Status = Received; operational fields still blank | Not blocked by these particular status-based rules | Rules 1 and 3 |

## 8. Configuration evidence

| Screenshot | Configuration demonstrated |
| --- | --- |
| `14 Actual Cost Validation.png` | Completed-status rule requiring Actual Repair Cost |
| `15 Negative Cost Validation.png` | Non-negative cost validation |
| `16 Required Fields Validation.png` | Required operational details for In Progress and Completed repairs |

The formula configuration and expected results are documented here. Screenshots of individual blocked-save error messages would provide additional user-interface evidence but are not part of the reviewed test-evidence set.

## 9. Skills demonstrated

- Using `AND`, `OR`, `ISPICKVAL`, and `ISBLANK` in formula logic.
- Designing conditional rules around a business process and record lifecycle.
- Applying data-quality controls without preventing initial record creation.
- Distinguishing validation rules from calculated formula fields.
- Testing both allowed and blocked scenarios.

## 10. Outcome

The validation rules help ensure that Repair Jobs progress with complete and sensible information. They protect the quality of operational data later used for reporting, dashboards, technician assignment, and customer notifications.

