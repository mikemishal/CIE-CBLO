# Lab 2: Consumer Banking and Lending Operations

**Duration:** 25 minutes

**Persona:** Contact Center & Business Enablement Lead, Cornerstone National Bank (CNB)

## Scenario

CNB is updating its Returned Item Fee Reversal Program. You need to translate the change notice into customer-facing guidance, identify teams that may need additional support, and prepare a rollout package.

You will use Copilot Chat and the built-in **Analyst** agent to extract requirements, prioritize teams, check customer-facing wording, and draft enablement materials.

## Before you start

Have access to Microsoft 365 Copilot Chat, Word, Excel, and the **Analyst** agent. Stage these fictional files in an approved Microsoft 365 location:

- [Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx](Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx)
- [Lab_Call_Monitoring_Scorecard.xlsx](Lab_Call_Monitoring_Scorecard.xlsx)
- [Lab_Fee_Reversal_Rollout_Correspondence.docx](Lab_Fee_Reversal_Rollout_Correspondence.docx)
- [Call_Script_Enablement_Package_Template.docx](Call_Script_Enablement_Package_Template.docx)

Attach or reference the named files in each step. If Copilot cannot access a file, resolve access before relying on its response. Use only the fictional lab data.

**Copying prompts:** On GitHub, hover over a prompt block and select the copy icon in its upper-right corner, then paste into Copilot. If the icon is unavailable, select and copy the prompt text.

**Important:** All scripts and job aids are drafts. Verify them against the notice and obtain the appropriate business, Compliance, and Legal reviews before use.

## Step 1: Extract the change - 5 minutes

In **Copilot Chat**, attach or reference:

- `Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx`

**Copy prompt:**

```text
Act as the Contact Center & Business Enablement Lead at Cornerstone National Bank.

Read Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx and create a table with these columns:

- Source section
- Requirement or instruction
- Effective date or deadline
- Who or what it applies to
- Exact wording of any customer-facing instruction
- Open question

Distinguish the eligibility effective date from the enablement deadline. Quote Section 6.2 in full and explain the instruction in plain language without changing its meaning.

Identify owners or details only when the notice states them. Mark missing information "Not specified." Separate facts in the notice from your interpretation.
```

Keep this chat open.

## Step 2: Prioritize teams with Analyst - 6 minutes

Open the built-in **Analyst** agent. Attach or reference both files:

- `Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx`
- `Lab_Call_Monitoring_Scorecard.xlsx`

**Copy prompt:**

```text
Act as a Contact Center & Business Enablement Lead preparing for a program change.

Use Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx and Lab_Call_Monitoring_Scorecard.xlsx to prioritize teams for enablement.

Rank the teams from highest to lowest priority, considering whether they handle military accounts, their script version, recent routing errors, and audit or re-audit status where the scorecard contains those details.

For each team, provide:
- Team identifier
- Relevant scorecard evidence
- Priority and a clear explanation
- Recommended enablement action
- Missing information or limitations

Cite the notice section and the scorecard sheet and row or other identifying details. Explain the ranking criteria and distinguish facts from recommendations. Do not invent data or assume a missing value means a team is low risk.
```

Copy the Analyst response. Return to your original Copilot Chat and paste the response into that conversation so it is available for the next step.

## Step 3: Challenge the customer-facing wording - 5 minutes

In the original **Copilot Chat** conversation, attach or reference:

- `Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx`
- `Lab_Call_Monitoring_Scorecard.xlsx`

Use the extraction and the Analyst response already in the conversation.

**Copy prompt:**

```text
Using the change notice and the findings in this conversation, draft a short customer-facing script and an internal routing instruction for the situation described in Section 6.2 of Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx.

Then challenge the draft:
- Could the customer-facing wording be misunderstood as a denial?
- Does the internal instruction reflect the routing and urgency described in the notice?
- Does either draft add a promise, eligibility decision, or policy requirement that the notice does not support?

Quote the relevant source wording. Show a table separating sourced facts, your interpretation, and wording that needs human approval. Revise any unclear wording and mark unresolved questions.
```

**Human checkpoint:** Compare the proposed wording with Section 6.2. Confirm that it reflects the notice's routing instruction and does not imply a denial or promise an unsupported outcome.

## Step 4: Create the enablement package - 7 minutes

In the same chat, attach or reference:

- `Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx`
- `Lab_Call_Monitoring_Scorecard.xlsx`
- `Call_Script_Enablement_Package_Template.docx`

**Copy prompt:**

```text
Using the verified findings and wording in this conversation, draft an enablement package for the Returned Item Fee Reversal Program.

Follow Call_Script_Enablement_Package_Template.docx and include:
- A concise overview of the change and its dates
- A customer-facing script
- An internal job aid with the applicable routing steps
- A prioritized list of teams for enablement, with the reason for each priority
- Open questions and required approvals

Cite the notice sections and scorecard locations for material claims. Separate source requirements from recommendations. Do not invent eligibility rules, dates, owners, or customer commitments. Mark unknown items "To be confirmed" and label the package as a draft for review.
```

Open **Call_Script_Enablement_Package_Template.docx** in Word. Save a working copy and place the draft in the appropriate sections. Review the dates, routing steps, and customer-facing script against the notice.

## Step 5: Draft the rollout response - 2 minutes

In the same chat, attach or reference:

- `Lab_Fee_Reversal_Rollout_Correspondence.docx`

Use the verified findings already in the conversation.

**Copy prompt:**

```text
Using the verified findings in this conversation and Lab_Fee_Reversal_Rollout_Correspondence.docx, draft a concise reply to the rollout correspondence.

Summarize the proposed script and job aid, the highest-priority teams for enablement, the relevant dates, and any open questions or approvals. Use the correspondence for context and tone. Do not invent recipient details, commitments, owners, or dates. Label the response as a draft for human review and do not send it.
```

Review the draft. **Do not send it as part of this lab.**

## Completion checklist

- Extracted the change requirements and dates.
- Used **Analyst** to prioritize teams using the scorecard.
- Checked the Section 6.2 script and routing instruction against the notice.
- Prepared a draft enablement package and rollout response.
- Clearly marked unknowns and items requiring human review.

## Optional stretch: Create a reusable skill

This is **not required** for the 25-minute lab. In the same Copilot Chat conversation, no additional file is needed; use the workflow already in the conversation.

**Copy prompt:**

```text
Turn the program-change enablement workflow we just completed into a reusable skill definition.

Include a name, purpose, trigger, required inputs, step-by-step instructions, output schema, source-validation checks, and human-review guardrails. Generalize it so it can be used for other contact-center program changes without assuming this notice's dates, rules, or customer segments. Identify any configuration or approval needed before live use.
```

If your organization supports skill creation, use the result as a draft for its approved creation process.

## Optional stretch: Design a custom agent

This is **not required** for the 25-minute lab. No file is needed for this conceptual exercise.

**Copy prompt:**

```text
Draft a design for a custom agent that helps a banking enablement team turn program changes into reviewable scripts, job aids, and rollout plans.

Provide a name, description, instructions, suggested knowledge sources, three example prompts, and guardrails for source citations, missing information, sensitive data, customer-facing claims, and human approval. The agent must not make final eligibility decisions or send communications automatically. Identify approvals needed before deployment.
```

Create or configure an agent only if your organization permits it; otherwise, keep the design as a draft.
