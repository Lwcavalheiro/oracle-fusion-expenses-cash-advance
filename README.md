# Oracle Fusion Expenses — Applying a Cash Advance to an Expense Report

> **Module:** Oracle Fusion Cloud — Expenses  
> **Audience:** End users / employees submitting expense reports  
> **Prerequisite:** The employee already knows how to create an Expense Report. See the [Expense Report User Guide](#) for reference.

---

## Overview

When an employee has an outstanding **Cash Advance** and submits an Expense Report, Oracle Fusion Expenses automatically prompts them to decide whether to apply the advance to that report.

This guide covers both scenarios:

- **Option 1** — Apply the cash advance to the expense report
- **Option 2** — Do not apply the cash advance (advance is unrelated to this report)

It also explains how to view cash advance balances after submission.

---

## When Does This Apply?

This flow is triggered **automatically** when all of the following conditions are met:

| Condition | Description |
|---|---|
| Expense Report status | Saved and ready to submit |
| Outstanding cash advance | At least one active cash advance exists for the employee |
| Employee action | Clicks **Submit** on the expense report |

Upon clicking Submit, a popup dialog — **Apply Cash Advances** — appears before the report is sent for approval.

---

## The Apply Cash Advances Popup

The popup displays:

| Field | Description |
|---|---|
| **Amount Reimbursable to You** | The total amount Oracle will reimburse the employee |
| **Cash Advance Selected** | The amount of the advance being applied (starts at 0.00) |
| **Advance list** | Each outstanding advance with its description and available balance |

---

## Option 1 — Apply the Cash Advance

Use this option when the expense report is related to the outstanding cash advance (e.g., the advance was requested for the same trip).

### Steps

1. In the **Apply Cash Advances** popup, check the box next to the advance you want to apply
2. The **Cash Advance Selected** amount updates to reflect the advance
3. Click **Apply and Submit**
4. A **Warning** popup appears:
   > *"The selected cash advances will be applied and the report will be submitted. Do you want to continue?"*
5. Click **Yes**

### Important

> ⚠️ You **cannot** specify a partial amount to apply. The advance will be applied to **all cash expense items** on the expense report.

### After Submission

The submitted expense report will show a **Cash Advances Applied** section at the bottom, listing each advance that was applied with the amount and application date.

**Example:**

| Field | Value |
|---|---|
| Expense Report Amount | 3.00 USD |
| Cash Advance Applied | 3.00 USD |
| Amount Reimbursable to Employee | 0.00 USD |

When the advance covers the full expense amount, **no payment is made to the employee**.

---

## Option 2 — Do Not Apply the Cash Advance

Use this option when the expense report is **not related** to the outstanding cash advance.

### Steps

1. In the **Apply Cash Advances** popup, check the box next to **"Don't apply a cash advance"**
2. A **comment field** appears — you must provide a reason explaining why the advance is not being applied
3. Enter your comment (e.g., *"Tolls were for a different trip"*)
4. Click **Submit**

### After Submission

The expense report is submitted for manager approval without applying the advance. The advance remains outstanding and will appear again the next time an expense report is submitted.

---

## Viewing Your Cash Advances

To check the status and balance of your cash advances at any time:

1. In Oracle Fusion Expenses, select the **Cash Advances** icon
2. Your advances are listed with full details

For partially applied advances, the view shows:
- Total advance amount
- Amount paid (applied to expense reports)
- Remaining balance

**Example display:**

```
ADV_GMHEC_000351606978 — Cash for tips while traveling
Trip starts 29-Sep-2022
100.00 USD paid | 97.00 USD remaining
3.00 USD applied to 1 expense report
```

---

## Process Flow Summary

```
Employee clicks Submit on Expense Report
              │
              ▼
   Outstanding Cash Advance exists?
              │
        Yes ──┤
              │
              ▼
   ┌─────────────────────────────┐
   │  Apply Cash Advances popup  │
   └──────────┬──────────────────┘
              │
      ┌───────┴────────┐
      │                │
      ▼                ▼
  Option 1         Option 2
  Apply advance    Don't apply
  (check advance)  (check "Don't apply"
      │             + enter comment)
      │                │
      ▼                ▼
  Warning popup    Submit directly
  → Click Yes          │
      │                │
      └───────┬─────────┘
              │
              ▼
   Report submitted for
   Manager Approval
```

---

## Key Business Rules

| Rule | Detail |
|---|---|
| Advance application is all-or-nothing | Cannot apply a partial advance amount |
| Comment required when skipping | Mandatory justification when selecting "Don't apply" |
| Advance remains open if not applied | Will prompt again on the next expense report submission |
| Report does not show net payment clearly | Employee must check the Cash Advances section to understand reimbursement |
| Partially applied advances show balance | Visible in the Cash Advances screen after submission |

---

## Related Resources

- [Expense Report User Guide](#)
- [Oracle Fusion Expenses Documentation](https://docs.oracle.com/en/cloud/saas/financials/24c/faexp/)

---

*Module: Oracle Fusion Cloud Expenses | Feature: Cash Advance Application*
