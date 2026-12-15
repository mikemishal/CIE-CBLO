# Hands-On Lab: Consumer Banking and Lending Operations

**Duration:** 25 minutes

**Persona:** Contact Center & Business Enablement Lead, Cornerstone National Bank (CNB)

## Scenario

CNB is updating its fictional Returned Item Fee Reversal Program. Use three prompts to create a draft enablement package, then create an agent that can repeat the workflow in two prompts.

## Before you start

Upload these files to an approved Microsoft 365 location:

- [Returned Item Fee Reversal change notice](Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx)
- [Call monitoring scorecard](Lab_Call_Monitoring_Scorecard.xlsx)
- [Rollout correspondence](Lab_Fee_Reversal_Rollout_Correspondence.docx)
- [Enablement package template](Call_Script_Enablement_Package_Template.docx)

You need **Copilot Chat**, the built-in **Analyst** agent, and access to create an agent with custom instructions.

**Copy prompts:** On GitHub, hover over a prompt block and select the copy icon in its upper-right corner. Then paste the prompt into Copilot.

## Part 1: Run the workflow - 15 minutes

### Prompt 1: Extract the change - 4 minutes

In **Copilot Chat**, attach or reference:

- `Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx`

**Copy prompt:**

```text
Act as the Contact Center & Business Enablement Lead at Cornerstone National Bank.

Read Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx and extract the changes into a table with:
- Source section
- Requirement or instruction
- Effective date or deadline
- Who it applies to
- Customer-facing wording
- Open question

Distinguish the eligibility effective date from the earlier enablement deadline. Quote Section 6.2 in full and explain the routing instruction without changing its meaning.

Separate sourced facts from interpretation. Mark missing information "Not stated."
```

Keep this conversation open.

### Prompt 2: Prioritize teams - 5 minutes

Open the built-in **Analyst** agent. Attach or reference:

- `Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx`
- `Lab_Call_Monitoring_Scorecard.xlsx`

**Copy prompt:**

```text
Using Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx and Lab_Call_Monitoring_Scorecard.xlsx, rank the teams by enablement priority.

Consider whether each team handles military accounts, its script version, recent routing errors, and audit or re-audit status where available.

For each team, show the supporting scorecard evidence, proposed priority, recommended enablement action, and missing information. Cite the notice section and scorecard location.

Distinguish source facts from your assessment. Do not invent data or assume a missing value means a team is low risk.
```

Copy the Analyst response into the original Copilot Chat conversation.

**Human checkpoint:** Check the dates, Section 6.2, and team priorities against the source files. Correct unsupported findings before continuing.

### Prompt 3: Create and communicate - 6 minutes

In the original chat, attach or reference:

- `Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx`
- `Lab_Call_Monitoring_Scorecard.xlsx`
- `Call_Script_Enablement_Package_Template.docx`
- `Lab_Fee_Reversal_Rollout_Correspondence.docx`

**Copy prompt:**

```text
Using the reviewed findings in this conversation and the four referenced files, draft an enablement package following Call_Script_Enablement_Package_Template.docx.

Include:
- A concise overview and relevant dates
- A customer-facing script and internal routing instructions
- A job aid
- The prioritized team list, with supporting reasons
- Open questions and required approvals
- A short draft reply to the rollout correspondence

Challenge the Section 6.2 wording: could the script be misunderstood as a denial, or does it add an unsupported promise or eligibility decision? Revise ambiguous wording and cite the source section.

Separate source requirements from recommendations. Cite the notice and scorecard for material claims. Mark unknown details "To be confirmed." Label all content as draft for human review, and do not send the reply.
```

Review the script and dates against the notice. Save the package in a working copy of the template.

## Part 2: Create and test an agent - 10 minutes

In your organization's agent-creation experience:

1. Create a new agent named **Fee Reversal Enablement Assistant**.
2. Add the custom instructions below.
3. Add the four fictional files as knowledge sources if your environment supports them, or reference them in the agent conversation when prompted.
4. Save the agent for testing. Do not publish it broadly as part of this lab.

If agent creation is unavailable, review the instructions below as an agent design. If the agent cannot read a source, resolve access or use Analyst for the scorecard; do not rely on an unsupported result.

### Custom agent instructions

Paste into the agent's **Instructions** field:

```text
You help a banking enablement lead turn a program change into a reviewable call script, job aid, and rollout plan.

Use only the files supplied or referenced by the user. If a required source is missing or inaccessible, identify it and ask for it; do not guess.

When asked to analyze a change:
1. Extract requirements, affected groups, effective dates, and deadlines from the notice.
2. Quote the relevant customer-facing and routing instructions.
3. Analyze the scorecard and propose an enablement priority for each team. Explain the supporting evidence.
4. Identify ambiguous wording, missing information, dependencies, and questions for human review.
5. Cite notice sections and scorecard locations for material findings.
6. Stop and ask the user to review the findings before drafting the package.

When the user asks for the package after review:
1. Use the supplied template to draft an overview, customer-facing script, internal job aid, prioritized team list, and open questions.
2. Use the correspondence for context to draft a concise rollout reply.
3. Check that the script does not imply a denial or make an unsupported promise.
4. Label all outputs as drafts requiring human review. Mark unknowns "To be confirmed."

Separate sourced facts from interpretations and recommendations. Do not invent facts, make final eligibility or policy decisions, send messages, or distribute customer-facing material. Team priorities are for enablement, not disciplinary decisions.
```

### Test prompt 1: Analyze

In the new agent conversation, attach or reference:

- `Lab_CNB_Returned_Item_Fee_Reversal_Change_Notice.docx`
- `Lab_Call_Monitoring_Scorecard.xlsx`

**Copy prompt:**

```text
Analyze the program change and prioritize the teams for enablement. Show the source evidence, ambiguous wording, and open questions. Pause for my review before drafting the package.
```

**Human checkpoint:** Verify the dates, Section 6.2 wording, and team priorities against the files. Tell the agent about any corrections.

### Test prompt 2: Create

In the same agent conversation, attach or reference:

- `Call_Script_Enablement_Package_Template.docx`
- `Lab_Fee_Reversal_Rollout_Correspondence.docx`

Keep the notice and scorecard accessible.

**Copy prompt:**

```text
Using the reviewed findings and any corrections in this conversation, draft the enablement package and rollout reply. Cite the sources and label both as drafts for human review.
```

Compare the agent's output with the package from Part 1. Check the dates, routing instruction, team priorities, and open questions.

## Optional: Define a reusable skill

No additional file is needed; use the workflow already in your conversation.

**Copy prompt:**

```text
Document the program-change enablement workflow as a reusable skill definition. Include its purpose, trigger, inputs, steps, output schema, validation checks, and human-review guardrails. Generalize it for other program changes.
```

**Guardrail:** Qualified reviewers must approve customer-facing materials. Neither the agent nor Copilot makes final eligibility decisions or sends the draft reply.
