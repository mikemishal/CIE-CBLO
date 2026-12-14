# Hands-On Lab: Consumer Banking and Lending Operations

## Duration
25 minutes

## Persona
Contact Center & Business Enablement Lead, Cornerstone National Bank (CNB), San Antonio

## How this lab works
This lab runs a single scenario end to end: extract, prioritize, challenge, validate, create,
communicate - then document the result as a reusable skill. You will apply the exact workflow
from Demo 4 (Program Change Enablement) to a **new fictional program change notice you have not
seen before**, to prove to yourself that the pattern generalizes beyond the specific notice a
trainer walked you through.

Creating or sketching a custom **agent** is an optional stretch step at the end - it is not
required to complete the lab. The core lab uses only standard Copilot surfaces (Chat, Word, Excel)
plus the built-in **Analyst** agent for the Excel cross-reference step.

> **Note for Lending Operations & Workout Specialist and Product Strategy & Process Improvement
> Lead participants:** this lab focuses on one persona's scenario, but the underlying pattern - run
> a fixed workflow, then document it as a skill - is identical to what your own demo showed. If you
> completed Demo 5 or Demo 6, you have already seen this same shape applied to your own job
> function; use this lab to practice it again on unfamiliar material.

## Scenario
A different program, a different buried exception: CNB is updating the Returned Item Fee Reversal
Program, and this notice has its own easy-to-misread routing instruction - this time about
active-duty military accounts rather than hardship-flagged accounts. You are applying the same
enablement workflow to a notice you have not seen before.

## Business objective
Turn the fee reversal change notice into a validated script, job aid, and prioritized team list,
then compare the resulting skill definition to the one from the demo.

## Learning objectives
- Apply the same fixed workflow to a new program change notice.
- Use the built-in **Analyst** agent to prioritize enablement using call-quality data.
- Find an easy-to-misread customer-facing instruction on your own.
- Validate final wording against the exact source before it would go to agents.
- Compare skill definitions across two different program changes.
- Treat the agent sketch as optional.

## Prerequisites
- Resource files staged in an approved Microsoft 365 file location.
- Access to Microsoft 365 Copilot Chat, Word, Excel, and the **Analyst** agent.

## Required files
- [Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx](Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx)
- [Lab_Call_Monitoring_Scorecard.xlsx](Lab_Call_Monitoring_Scorecard.xlsx)
- [Lab_Fee_Reversal_Rollout_Correspondence.docx](Lab_Fee_Reversal_Rollout_Correspondence.docx)
- [Call_Script_Enablement_Package_Template.docx](Call_Script_Enablement_Package_Template.docx) (the **same** template from the demo - reused on purpose)

## Approved applications and agents
Copilot Chat, Word, Excel, and the **Analyst** agent. **Sketching a custom agent is optional and
is not required to complete this lab.**

## Step 1: Structured extraction (6 minutes)
Extract the change notice using the same fixed schema from the demo: Section, Requirement or
Instruction, Effective or Deadline Date, Who It Applies To, and Exact Wording of Any
Customer-Facing Instruction.

Focus on:
- Both dates in the notice (the eligibility effective date and the earlier enablement deadline).
- The exact wording of Section 6.2, quoted, not paraphrased.

## Step 2: Prioritize with the Analyst agent (6 minutes)
Switch to the **Analyst** agent and cross-reference the change against
`Lab_Call_Monitoring_Scorecard.xlsx`.

Focus on:
- Which teams handle military accounts and are on an outdated script version or have recent
  routing errors.
- Ranking teams from highest to lowest enablement priority.

## Step 3: Challenge and validate (7 minutes)
Challenge the draft script wording for Section 6.2 specifically - could it be misread as a
decline instead of an expedited-routing instruction? Validate the final wording against the exact
notice text, separating Sourced Fact from AI Interpretation.

## Step 4: Create and communicate (4 minutes)
Draft the enablement package using the **same** `Call_Script_Enablement_Package_Template.docx`
from the demo. Draft a short reply to the correspondence email summarizing the script, job aid,
and at-risk teams.

## Step 5: Compare skill definitions (2 minutes)
Document this review as a skill definition, then compare it to the one from the demo. Is it close
enough to be the same skill applied to a different program change, or does something need to
generalize further?

## Completion criteria
- One structured extraction using the fixed schema.
- One Analyst-agent prioritization of at-risk teams.
- One challenge-and-validation pass addressing the Section 6.2 wording risk.
- One enablement package from the reused template.
- One skill-definition comparison against the demo's.

## Expected business outcome
A preliminary, reviewable enablement package for the fee reversal program change, plus a clear
answer to whether one documented skill can cover both program changes.

## What you should find
- TEAM-02 and TEAM-06 are the highest-priority teams: both handle military accounts, both have
  recent routing errors, and TEAM-06 is also overdue for re-audit and on the outdated v1 script.
- TEAM-04 and TEAM-05 are low priority - they do not handle military-account call volume.
- The script wording must make clear that military-account requests are expedited and routed, not
  declined - the same category of risk as the demo's hardship-routing instruction, applied to a
  different customer segment.

## Troubleshooting
- If the Analyst agent does not engage with the scorecard, confirm it is staged and referenced by
  its exact file and tab name.
- If Copilot's draft script still sounds like it could be read as a decline, ask it to rewrite the
  instruction as something an agent would say aloud to a customer, not a policy paraphrase.

## Facilitator debrief questions
- Did you catch the military-account routing risk without being told where to look?
- Where did the Analyst agent save time versus reviewing the scorecard manually?
- Does your skill definition genuinely cover both notices, or is it quietly specific to one
  customer segment?

## Optional stretch (not required, not timed): sketch an agent
If you finish early, extend your skill definition into a short agent sketch: name, description,
instructions, knowledge sources, and two or three sample prompts. Flag anything needing Compliance
or Legal review. This is explicitly optional - completing Steps 1-5 is a full, successful lab.

## Relative links to resource files
- [Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx](Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx)
- [Lab_Call_Monitoring_Scorecard.xlsx](Lab_Call_Monitoring_Scorecard.xlsx)
- [Lab_Fee_Reversal_Rollout_Correspondence.docx](Lab_Fee_Reversal_Rollout_Correspondence.docx)
- [Call_Script_Enablement_Package_Template.docx](Call_Script_Enablement_Package_Template.docx)
