# Copilot Immersion Experience (CIE) — Consumer Banking and Lending Operations Demos

These files are public-safe demo assets for a Microsoft 365 Copilot Champions Immersion
Experience (CIE), Level 400. Cornerstone National Bank (CNB), its employees, programs, policies,
and all data referenced in these files are fictional.

## Contents

| Content | Persona | Focus area | Folder |
| --- | --- | --- | --- |
| Demo 4: Program Change Enablement Workflow | Contact Center & Business Enablement Lead (San Antonio) | Turning a program change notice into a validated call script, job aid, and prioritized team list | [04-CBLO-Program-Change-Enablement](04-CBLO-Program-Change-Enablement/04-CBLO-Program-Change-Enablement.md) |
| Demo 5: Workout Case Preparation Workflow | Lending Operations & Workout Specialist (West Des Moines) | Organizing borrower hardship workout cases against updated eligibility guidelines for underwriter review | [05-CBLO-Workout-Case-Preparation](05-CBLO-Workout-Case-Preparation/05-CBLO-Workout-Case-Preparation.md) |
| Hands-On Lab: Consumer Banking and Lending Operations (25 min) | Contact Center & Business Enablement Lead | Apply the Demo 4 workflow to a new, unseen program change notice | [Hands-On-Lab-Consumer-Banking-Lending-Operations](Hands-On-Lab-Consumer-Banking-Lending-Operations/Hands-On-Lab-Consumer-Banking-Lending-Operations.md) |

Each demo follows the same **Workflow → Skill (optional) → Agent (optional)** teaching arc:

- **Part A (required):** a complete, runnable workflow using only standard Microsoft 365
  Copilot surfaces (Chat, Word, Excel, Outlook) and, where noted, the built-in **Analyst**
  agent — this alone is a full, successful demo.
- **Part B (optional):** documents the proven workflow as a named, reusable skill definition.
- **Part C (optional, forward-looking):** a conceptual sketch of what a shared agent built on
  that skill could look like. Nothing in Part C is built or deployed live.

> [!IMPORTANT]
> Demo 5 (Workout Case Preparation) carries the strictest responsible-AI guardrail in this set:
> Copilot organizes case facts and flags exceptions for human underwriter review. It must never
> state an eligibility determination or draft borrower-facing communication. This is called out
> repeatedly inside the demo instructions — read the "Responsible AI notes" section before
> presenting.

## How to use

1. Download the files for the demo you want (or clone this repo).
2. Follow along with the demo instructions inside each folder (e.g.
   [04-CBLO-Program-Change-Enablement.md](04-CBLO-Program-Change-Enablement/04-CBLO-Program-Change-Enablement.md)).
3. Upload the downloaded files to your own OneDrive before starting — Microsoft 365 Copilot
   needs files to be in your tenant, not just saved locally.
4. Carry the output from each step into the next rather than starting from a blank prompt
   each time.
5. Parts B and C in each demo are **optional** — completing Part A alone is a complete,
   successful demo.
6. The hands-on lab applies Demo 4's workflow to a brand-new, unseen scenario — try the demo
   first, then the lab, to see the workflow generalize. Agent creation in the lab's stretch
   section is **optional** too.

## Required files

**Demo 4 — Program Change Enablement Workflow:**

- [CNB_Overdraft_Grace_Program_Change_Notice.docx](https://raw.githubusercontent.com/mikemishal/CIE-CBLO/main/04-CBLO-Program-Change-Enablement/CNB_Overdraft_Grace_Program_Change_Notice.docx)
- [Call_Monitoring_Scorecard.xlsx](https://raw.githubusercontent.com/mikemishal/CIE-CBLO/main/04-CBLO-Program-Change-Enablement/Call_Monitoring_Scorecard.xlsx)
- [Program_Change_Rollout_Correspondence.docx](https://raw.githubusercontent.com/mikemishal/CIE-CBLO/main/04-CBLO-Program-Change-Enablement/Program_Change_Rollout_Correspondence.docx)
- [Call_Script_Enablement_Package_Template.docx](https://raw.githubusercontent.com/mikemishal/CIE-CBLO/main/04-CBLO-Program-Change-Enablement/Call_Script_Enablement_Package_Template.docx)

**Demo 5 — Workout Case Preparation Workflow:**

- [CNB_Borrower_Workout_Eligibility_Guidelines.docx](https://raw.githubusercontent.com/mikemishal/CIE-CBLO/main/05-CBLO-Workout-Case-Preparation/CNB_Borrower_Workout_Eligibility_Guidelines.docx)
- [Loan_Account_Workout_History_Tracker.xlsx](https://raw.githubusercontent.com/mikemishal/CIE-CBLO/main/05-CBLO-Workout-Case-Preparation/Loan_Account_Workout_History_Tracker.xlsx)
- [Workout_Case_Review_Request_Correspondence.docx](https://raw.githubusercontent.com/mikemishal/CIE-CBLO/main/05-CBLO-Workout-Case-Preparation/Workout_Case_Review_Request_Correspondence.docx)
- [Workout_Case_Review_Brief_Template.docx](https://raw.githubusercontent.com/mikemishal/CIE-CBLO/main/05-CBLO-Workout-Case-Preparation/Workout_Case_Review_Brief_Template.docx)

**Hands-On Lab — Consumer Banking and Lending Operations:**

- [Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx](https://raw.githubusercontent.com/mikemishal/CIE-CBLO/main/Hands-On-Lab-Consumer-Banking-Lending-Operations/Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx)
- [Lab_Call_Monitoring_Scorecard.xlsx](https://raw.githubusercontent.com/mikemishal/CIE-CBLO/main/Hands-On-Lab-Consumer-Banking-Lending-Operations/Lab_Call_Monitoring_Scorecard.xlsx)
- [Lab_Fee_Reversal_Rollout_Correspondence.docx](https://raw.githubusercontent.com/mikemishal/CIE-CBLO/main/Hands-On-Lab-Consumer-Banking-Lending-Operations/Lab_Fee_Reversal_Rollout_Correspondence.docx)
- [Call_Script_Enablement_Package_Template.docx](https://raw.githubusercontent.com/mikemishal/CIE-CBLO/main/Hands-On-Lab-Consumer-Banking-Lending-Operations/Call_Script_Enablement_Package_Template.docx) (the **same** template reused from Demo 4, on purpose — proves the documented workflow generalizes to unseen material)

> [!IMPORTANT]
> Files downloaded from GitHub may open in Microsoft Office **Protected View**
> because they came from the internet. Select **Enable Editing**, then save
> the file to your own OneDrive before using Copilot. If Windows still blocks
> the file, right-click it, select **Properties**, check **Unblock**, then
> select **Apply**.

See [LICENSE-NOTICE.md](LICENSE-NOTICE.md) for the synthetic-data and attribution notice.
