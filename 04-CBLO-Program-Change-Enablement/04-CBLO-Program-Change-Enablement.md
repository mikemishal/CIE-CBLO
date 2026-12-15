## Demo 4: Program Change Enablement

**Duration:** 25 minutes

**Persona:** Contact Center & Business Enablement Lead, Cornerstone National Bank (CNB)

### Scenario

CNB is updating its fictional Overdraft Grace Program. You need to turn the change notice into a clear call script and job aid, and identify which teams should receive enablement first.

### Before you start

Upload these files to an approved Microsoft 365 location. Before each prompt, attach or reference the files listed for that step.

- [Program change notice](CNB_Overdraft_Grace_Program_Change_Notice.docx)
- [Call monitoring scorecard](Call_Monitoring_Scorecard.xlsx)
- [Rollout correspondence](Program_Change_Rollout_Correspondence.docx)
- [Enablement package template](Call_Script_Enablement_Package_Template.docx)

Use **Copilot Chat** and the built-in **Analyst** agent. If Copilot cannot access a file, resolve access before relying on its response.

All materials are fictional. Customer-facing wording and job aids require human review before use.

### Step 1: Extract the change - 5 minutes

In **Copilot Chat**, reference:

- `CNB_Overdraft_Grace_Program_Change_Notice.docx`

```text
Act as the Contact Center & Business Enablement Lead at Cornerstone National Bank.

Read CNB_Overdraft_Grace_Program_Change_Notice.docx and create a table with:
- Source section
- Requirement or instruction
- Effective date or deadline
- Who or what it applies to
- Exact wording of any customer-facing instruction
- Open question

Distinguish the eligibility effective date from the earlier enablement deadline. Quote Section 6.2 in full and explain the instruction in plain language without changing its meaning.

Identify owners or details only when the notice states them. Mark missing information "Not stated." Separate source facts from your interpretation.
```

Keep this conversation open.

### Step 2: Prioritize teams with Analyst - 6 minutes

Open the built-in **Analyst** agent. Reference both files:

- `CNB_Overdraft_Grace_Program_Change_Notice.docx`
- `Call_Monitoring_Scorecard.xlsx`

```text
Act as a Contact Center & Business Enablement Lead preparing for a program change.

Use CNB_Overdraft_Grace_Program_Change_Notice.docx and the Team Scorecard sheet in Call_Monitoring_Scorecard.xlsx to prioritize teams for enablement.

Rank the teams from highest to lowest priority, considering whether they handle hardship-flagged calls, their script version, recent routing errors, and other relevant scorecard information.

For each team, provide:
- Team identifier
- Existing Enablement_Priority_Flag
- Relevant scorecard evidence
- Your proposed priority and explanation
- Recommended enablement action
- Missing information or limitations

Cite the notice section and scorecard sheet and row or other identifying details. Distinguish the existing flag from your assessment. Do not invent data or assume a missing value means a team is low risk.
```

Copy the Analyst response. Return to the original **Copilot Chat** conversation and paste it there for the remaining steps.

### Step 3: Challenge the customer-facing wording - 5 minutes

In the original chat, reference:

- `CNB_Overdraft_Grace_Program_Change_Notice.docx`

```text
Using the findings in this conversation and CNB_Overdraft_Grace_Program_Change_Notice.docx, draft a short customer-facing script and an internal routing instruction for the situation described in Section 6.2.

Then challenge the draft:
- Could the customer-facing wording be misunderstood as a denial?
- Does the internal instruction reflect the routing described in the notice?
- Does either draft add a promise, eligibility decision, or policy requirement that the notice does not support?

Quote the relevant source wording. Separate sourced facts, your interpretation, and wording needing human approval. Revise any unclear wording and mark unresolved questions.
```

**Human checkpoint:** Compare the draft with Section 6.2. Confirm that it reflects the routing instruction and does not imply a denial or promise an unsupported outcome.

### Step 4: Create the enablement package - 6 minutes

**Reference all three files:**

- `CNB_Overdraft_Grace_Program_Change_Notice.docx`
- `Call_Monitoring_Scorecard.xlsx`
- `Call_Script_Enablement_Package_Template.docx`

```text
Using the verified findings and wording in this conversation, draft an enablement package for the Overdraft Grace Program change.

Follow Call_Script_Enablement_Package_Template.docx and include:
- A concise overview of the change and its dates
- A customer-facing script
- An internal job aid with the applicable routing steps
- A call-monitoring checklist
- A prioritized list of teams for enablement, with the reason for each priority
- Open questions and required approvals

Cite the notice sections and scorecard locations for material claims. Separate source requirements from recommendations. Do not invent eligibility rules, dates, owners, or customer commitments. Mark unknown items "To be confirmed."

Label the package: DRAFT - PRELIMINARY ANALYSIS - REQUIRES HUMAN REVIEW.
```

Open the template in Word, save a working copy, and place the draft in its appropriate sections. Review the dates, routing steps, and script against the notice.

### Step 5: Draft a rollout update - 3 minutes

**Reference:**

- `Program_Change_Rollout_Correspondence.docx`
- The reviewed enablement package created in Step 4, or the change notice and scorecard

```text
Using the verified findings in this conversation and Program_Change_Rollout_Correspondence.docx for context, draft a concise email to Danny Ruiz.

Summarize the proposed script, job aid, highest-priority teams, relevant dates, and open questions or approvals. Distinguish the enablement deadline from the eligibility effective date.

Do not invent recipient details, commitments, owners, or dates. Label the email as a draft for human review and do not send it.
```

### What to check

- The eligibility effective date and earlier enablement deadline are distinct.
- The Section 6.2 wording directs the appropriate routing rather than implying a denial.
- Team priorities are supported by the scorecard.
- The call script and job aid are reviewed against the notice.
- The email remains a draft until reviewed.

### Optional: Define a reusable skill

Use the same conversation and reference the reviewed enablement package if needed.

```text
Turn the program-change enablement workflow we just completed into a reusable skill definition.

Include a name, purpose, trigger, required inputs, steps, output schema, source-validation checks, and human-review guardrails. Generalize it so it can be used for other contact-center program changes without assuming this notice's dates, rules, or customer segments.

Identify approvals needed before using the skill in a live banking environment.
```

### Optional: Sketch a custom agent

Use the same conversation and reference the reviewed enablement package if needed. This exercise does not require the optional skill step.

```text
Draft a design for a custom agent that helps a banking enablement team turn program changes into reviewable scripts, job aids, and rollout plans.

Provide a name, description, instructions, suggested knowledge sources, three example prompts, and guardrails for citations, missing information, sensitive data, customer-facing claims, and human approval. The agent must not make final eligibility decisions or send communications automatically.

Identify approvals needed before deployment.
```

**Guardrail:** Copilot drafts; qualified people verify the content and approve customer-facing materials. Team prioritization is for enablement, not individual performance or disciplinary decisions.
