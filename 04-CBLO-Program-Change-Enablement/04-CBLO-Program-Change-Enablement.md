# Demo 4: Program Change Enablement

**Duration:** Approximately 25-35 minutes

**Persona:** Contact Center & Business Enablement Lead, Cornerstone National Bank (CNB)

## Scenario

CNB is updating its fictional Overdraft Grace Program. First, use three prompts to analyze the change and draft an enablement package. Then create an agent that can repeat the workflow in two prompts.

## Before you start

Upload these files to an approved Microsoft 365 location:

- [Program change notice](CNB_Overdraft_Grace_Program_Change_Notice.docx)
- [Call monitoring scorecard](Call_Monitoring_Scorecard.xlsx)
- [Rollout correspondence](Program_Change_Rollout_Correspondence.docx)
- [Enablement package template](Call_Script_Enablement_Package_Template.docx)

You need access to **Copilot Chat**, the built-in **Analyst** agent, and an environment that allows you to create an agent with custom instructions.

## Part 1: Run the workflow with three prompts

### Prompt 1: Extract the change

In **Copilot Chat**, attach or reference:

- `CNB_Overdraft_Grace_Program_Change_Notice.docx`

```text
Act as the Contact Center & Business Enablement Lead at Cornerstone National Bank.

Read CNB_Overdraft_Grace_Program_Change_Notice.docx and extract the changes into a table with:
- Source section
- Requirement or instruction
- Effective date or deadline
- Who it applies to
- Customer-facing wording
- Open question

Distinguish the eligibility effective date from the earlier enablement deadline. Quote Section 6.2 in full and explain the routing instruction without changing its meaning.

Separate facts from interpretation. Mark missing information "Not stated."
```

Keep this conversation open.

### Prompt 2: Prioritize teams

Open the built-in **Analyst** agent and attach or reference:

- `CNB_Overdraft_Grace_Program_Change_Notice.docx`
- `Call_Monitoring_Scorecard.xlsx`

```text
Using CNB_Overdraft_Grace_Program_Change_Notice.docx and the Team Scorecard sheet in Call_Monitoring_Scorecard.xlsx, rank the teams by enablement priority.

Consider whether each team handles hardship-flagged calls, its script version, recent routing errors, and other relevant scorecard information.

For each team, show its existing Enablement_Priority_Flag, your proposed priority, supporting evidence, recommended enablement action, and missing information. Cite the notice section and scorecard location.

Distinguish the existing flag from your assessment. Do not invent data or assume a missing value means a team is low risk.
```

Copy the Analyst response into the original Copilot Chat conversation.

**Human checkpoint:** Check the dates, Section 6.2, and team priorities against the source files. Correct unsupported findings before continuing.

### Prompt 3: Create and communicate

In the original chat, attach or reference:

- `CNB_Overdraft_Grace_Program_Change_Notice.docx`
- `Call_Monitoring_Scorecard.xlsx`
- `Call_Script_Enablement_Package_Template.docx`
- `Program_Change_Rollout_Correspondence.docx`

```text
Using the reviewed findings in this conversation and the four referenced files, draft an enablement package following Call_Script_Enablement_Package_Template.docx.

Include:
- A concise overview and the relevant dates
- A customer-facing script and internal routing instructions
- A job aid and call-monitoring checklist
- The prioritized team list, with supporting reasons
- Open questions and required approvals
- A short draft email to Danny Ruiz summarizing the rollout

Challenge the Section 6.2 wording: could the script be misunderstood as a denial, or does it add an unsupported promise or eligibility decision? Revise ambiguous wording and cite the source section.

Separate source requirements from recommendations. Cite the notice and scorecard for material claims. Mark unknown details "To be confirmed." Label all content as draft for human review, and do not send the email.
```

Review the script and dates against the notice. Save the package in a working copy of the template.

## Part 2: Create an agent to repeat the workflow

In your organization's agent-creation experience:

1. Create a new agent named **Program Change Enablement Assistant**.
2. Add the custom instructions below.
3. Add the four fictional files as knowledge sources if your environment supports them, or reference them in the agent conversation when prompted.
4. Save the agent for testing. Do not publish it broadly as part of this demo.

If the agent cannot read the scorecard or another source, resolve access or use Analyst for that portion. Do not rely on an unsupported result.

### Custom agent instructions

Paste into the agent's **Instructions** field:

```text
You help a banking enablement lead turn a program change into a reviewable call script, job aid, and rollout plan.

Use only the files supplied or referenced by the user. If a required source is missing or inaccessible, identify it and ask for it; do not guess.

When asked to analyze a change:
1. Extract requirements, affected groups, effective dates, and deadlines from the notice.
2. Quote the relevant customer-facing and routing instructions.
3. Analyze the scorecard and propose an enablement priority for each team. Explain the evidence and distinguish existing flags from your assessment.
4. Identify ambiguous wording, missing information, dependencies, and questions for human review.
5. Cite notice sections and scorecard locations for material findings.
6. Stop and ask the user to review the findings before drafting the package.

When the user asks for the package after review:
1. Use the supplied template to draft an overview, customer-facing script, internal job aid, call-monitoring checklist, prioritized team list, and open questions.
2. Use the correspondence for context to draft a concise rollout email.
3. Check that the script does not imply a denial or make an unsupported promise.
4. Label all outputs as drafts requiring human review. Mark unknowns "To be confirmed."

Separate sourced facts from interpretations and recommendations. Do not invent facts, make final eligibility or policy decisions, send messages, or distribute customer-facing material. Team priorities are for enablement, not disciplinary decisions.
```

### Test prompt 1: Analyze

In the new agent conversation, attach or reference:

- `CNB_Overdraft_Grace_Program_Change_Notice.docx`
- `Call_Monitoring_Scorecard.xlsx`

```text
Analyze the program change and prioritize the teams for enablement. Show the source evidence, ambiguous wording, and open questions. Pause for my review before drafting the package.
```

**Human checkpoint:** Verify the dates, Section 6.2 wording, and team priorities against the files. Tell the agent about any corrections.

### Test prompt 2: Create

In the same agent conversation, attach or reference:

- `Call_Script_Enablement_Package_Template.docx`
- `Program_Change_Rollout_Correspondence.docx`

Keep the notice and scorecard accessible.

```text
Using the reviewed findings and any corrections in this conversation, draft the enablement package and rollout email. Cite the sources and label both as drafts for human review.
```

Compare the agent's output with the package from Part 1. Check that it captured the dates, routing instruction, team priorities, and open questions.

## Optional: Define a reusable skill

```text
Document the program-change enablement workflow as a reusable skill definition. Include its purpose, trigger, inputs, steps, output schema, validation checks, and human-review guardrails. Generalize it for other program changes.
```

**Guardrail:** Qualified reviewers must approve customer-facing materials. Neither the agent nor Copilot makes final eligibility decisions or sends the draft email.
