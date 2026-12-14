# Demo 4: Consumer Banking and Lending Operations - Program Change Enablement Workflow

## Scenario
Cornerstone National Bank is updating the Overdraft Grace Program's eligibility criteria. The
change notice includes a routing instruction that is easy to get backwards: hardship-flagged
customers are not disqualified from help, they are simply routed to a different team - but Section
6.2's wording means a quick read could cause agents to tell these customers they are not eligible
for anything. The enablement window is also tighter than it looks: updated materials are due a
full week before the eligibility change itself takes effect.

## Duration
25 minutes

## Persona
Contact Center & Business Enablement Lead, Cornerstone National Bank (CNB), San Antonio

## Business objective
Turn a policy change notice into an updated call script, a job aid, and a call-monitoring
checklist, grounded in which teams' recent call-quality data shows they are most at risk of
getting the routing instruction wrong, then document the process as a reusable skill.

## Why this demo is structured differently
Like the Fraud and Claims demos, this is workflow first, skill second, with an optional agent
sketch last. The distinguishing twist here is the buried instruction is about **what agents say to
a customer**, not a data or code error - getting it wrong has a direct customer-experience and
fairness impact, which is why the validation step explicitly checks the script's wording, not just
its content coverage.

## Learning objectives
- Extract a program change's effective dates, criteria, and routing instructions from a dense
  internal notice.
- Cross-reference the change against real call-quality data using the built-in **Analyst** agent to
  prioritize which teams need enablement first.
- Catch a routing instruction that could be easily inverted in practice (declined instead of
  routed).
- Validate the updated script's exact wording against the source notice before distributing it.
- Document the review-and-enablement process as a reusable skill.
- Treat the agent sketch as optional.

## Approved applications
Copilot Chat, Word, Excel

## Agent
Copilot Chat for the extraction and script-drafting steps. The built-in **Analyst** agent for
cross-referencing the change against the Call Monitoring Scorecard - this is the quantitative,
structured-data task Analyst is built for. Idea Coach is optional for the challenge step. Part C
(agent sketch) is optional and conceptual only.

## Required files
- [CNB_Overdraft_Grace_Program_Change_Notice.docx](CNB_Overdraft_Grace_Program_Change_Notice.docx)
- [Call_Monitoring_Scorecard.xlsx](Call_Monitoring_Scorecard.xlsx)
- [Program_Change_Rollout_Correspondence.docx](Program_Change_Rollout_Correspondence.docx)
- [Call_Script_Enablement_Package_Template.docx](Call_Script_Enablement_Package_Template.docx)

## Environment preparation
Stage all four resource files in an approved Microsoft 365 file location. Open the change notice,
the scorecard, and the template before the demo. Keep outputs labeled:
**DRAFT - PRELIMINARY ANALYSIS - REQUIRES HUMAN REVIEW**.

## Demo storyline
Part A extracts the change, cross-references it against call-quality data, challenges the first
read of the routing instruction, validates the updated script's wording, and creates the
enablement package. Part B documents the process as a reusable skill. Part C is an optional,
conceptual agent sketch.

---

## Part A: Run the workflow

### A1. Weak prompt (baseline)
```text
Update our call script for this change.
```

### A2. Structured extraction (ground)
```text
Goal: Extract a complete, structured summary of this program change notice. Context: I am the Contact Center & Business Enablement Lead at Cornerstone National Bank preparing agent materials. Source: Use CNB_Overdraft_Grace_Program_Change_Notice.docx only. Expectations: Return a table with columns Section, Requirement or Instruction, Effective or Deadline Date, Who It Applies To, and Exact Wording of Any Customer-Facing Instruction. Include both the eligibility effective date and the earlier enablement-readiness deadline. Quote Section 6.2 exactly rather than paraphrasing it.
```

### A3. Cross-reference with the Analyst agent
Switch to the **Analyst** agent for this step.
```text
Goal: Identify which contact center teams are at the highest risk of mishandling this change. Context: Same review. Source: Use the structured extraction from the previous step and Call_Monitoring_Scorecard.xlsx, Team Scorecard tab. Expectations: For each team, state its current Enablement_Priority_Flag, whether it is on an outdated script version, and whether it has recent routing errors. Rank the teams from highest to lowest enablement priority and explain why.
```

### A4. Challenge
```text
Challenge the draft script wording specifically for Section 6.2. Could an agent reasonably misread this instruction as "hardship customers are not eligible for help," when the actual instruction is "route them to a different team, do not decline them"? Rewrite any ambiguous phrasing before it goes further.
```

### A5. Validate
```text
Validate the final script and job aid wording against the exact text of Section 6.2 and the rest of the notice. For each major instruction, cite the exact notice section it is based on, and label it as a Sourced Fact, an AI Interpretation, or a Human Decision still required (for example, final sign-off on customer-facing wording). List anything uncertain.
```

### A6. Create
```text
Using only the validated content, draft the enablement package using Call_Script_Enablement_Package_Template.docx as the structure. In the call script section, make the hardship-routing instruction impossible to misread as a decline. In the at-risk teams section, list the teams from the Analyst review in priority order. Put DRAFT - PRELIMINARY ANALYSIS - REQUIRES HUMAN REVIEW at the top.
```

### A7. Communicate
```text
Draft a short email to Danny Ruiz summarizing the updated script, the job aid, the at-risk team list, and the two enablement deadlines. Label it as a draft requiring his review before distribution to agents.
```

---

## Part B: Define it as a reusable skill
```text
We just turned one program change notice into a validated script, job aid, and prioritized team list using a fixed process: extract the change with exact wording preserved, cross-reference against call-quality data, challenge ambiguous customer-facing instructions specifically, validate the final wording against the source, and package the result. Document this as a named, reusable skill definition: Skill Name, Trigger, Required Inputs, Step-by-Step Instructions, Fixed Output Schema, Guardrails, and Owner.
```

```text
Pressure-test the skill definition: would it still work for a program change notice with a different kind of ambiguous instruction, or one that doesn't come with a readiness-deadline buried in a sub-bullet? Tighten anywhere it is quietly specific to this one notice.
```

**Expected artifact:** a named skill definition (for example, "Program Change Enablement Skill
v1") that explicitly calls out checking customer-facing wording for ambiguity, not just checking
that a topic was covered.

## Part C: Sketch it as an agent (optional, forward-looking)
```text
Optional: Sketch a lightweight shared agent based on the skill definition from Part B, if custom agents are available in our environment. Include a name, a one-sentence description, instructions encoding the same trigger/steps/schema/guardrails, the knowledge sources it would need (policy notices, the call monitoring scorecard), and two or three sample prompts. Flag what would need Compliance or Legal review before this goes beyond a sketch.
```

**Facilitator note:** do not build or deploy an actual agent live unless the environment is
confirmed to support it.

---

## Prompt-stringing transitions
1. Weak prompt (A1) to structured extraction (A2)
2. Structured extraction (A2) to Analyst-agent prioritization (A3)
3. Prioritized teams (A3) to the ambiguous-wording challenge (A4)
4. Challenged wording (A4) to validation (A5)
5. Validated content (A5) to the enablement package (A6)
6. Enablement package (A6) to stakeholder communication (A7)
7. The proven workflow (A1-A7) to a documented skill definition (B1-B2)
8. The documented skill (B1-B2) to an agent sketch (C1)

## Expected output after each major step
- A2 should capture both the January 12 eligibility date and the earlier January 5 enablement
  deadline, and quote Section 6.2 exactly.
- A3 should flag TEAM-02, TEAM-06, and TEAM-07 as highest priority (recent routing errors or an
  outdated script version among teams that handle hardship-flagged calls), and TEAM-04 and
  TEAM-05 as low priority (no hardship call volume).
- A4 should explicitly rewrite any script wording that could be read as "decline" rather than
  "route."
- A6's enablement package should list at-risk teams in the same priority order Analyst produced.

## Facilitator talking points
- The risk in this demo is not a data error, it is a customer-facing wording error - getting the
  routing instruction backwards has a real fairness and experience impact.
- Analyst adds the most value cross-referencing the change against real call-quality data to
  prioritize rollout, something that would take much longer by hand.
- Two deadlines exist in this notice: the technical effective date and the earlier enablement
  deadline. Missing the earlier one is the actual operational risk.

## Validation checkpoints
- Validate source: confirm the exact change notice and scorecard tab were used.
- Validate facts: trace every instruction to its exact notice section and wording.
- Validate calculations: confirm the Months_Since_Last_QA and Enablement_Priority_Flag values
  reconcile with the scorecard's own dates.
- Validate assumptions: mark anything about agent behavior or customer reaction as an assumption,
  not a fact.
- Validate completeness: confirm both deadlines and the full Section 6.2 wording were captured.
- Validate wording: confirm the final script cannot reasonably be misread as a decline.

## Responsible AI notes
Copilot drafts. Humans verify, refine, and decide. Do not distribute a customer-facing script or
job aid without a qualified reviewer's sign-off. This demo does not make employment, performance,
or individual coaching decisions about any team or agent - the scorecard output identifies where
to focus enablement, not who to discipline.

## Troubleshooting
- If Copilot paraphrases Section 6.2 instead of quoting it, explicitly ask for the exact sentence
  before accepting the draft.
- If the Analyst agent does not engage with the scorecard, confirm it is staged and referenced by
  its exact file and tab name.
- If the script wording still sounds ambiguous after A4, ask Copilot to rewrite it as a direct
  instruction an agent would read aloud, not a policy summary.

## Recovery path
Use the supplied change notice, scorecard, correspondence, and template directly. Narrate the
transition from "technically correct" wording to "impossible to misread" wording.

## Shortened demonstration path
If short on time, run A2, A4, A5, and A6, then go straight to B1. Skip Part C or narrate it.

## Final deliverable
Structured change summary, Analyst-prioritized team list, a validated and de-risked call script,
job aid, call-monitoring checklist, stakeholder email, a documented skill definition, and an
optional agent sketch.

## Key takeaway
A technically accurate instruction can still be operationally dangerous if its wording can be
misread. Validating the exact customer-facing language - not just the underlying policy content -
is where this workflow adds the most value.

## Relative links to resource files
- [CNB_Overdraft_Grace_Program_Change_Notice.docx](CNB_Overdraft_Grace_Program_Change_Notice.docx)
- [Call_Monitoring_Scorecard.xlsx](Call_Monitoring_Scorecard.xlsx)
- [Program_Change_Rollout_Correspondence.docx](Program_Change_Rollout_Correspondence.docx)
- [Call_Script_Enablement_Package_Template.docx](Call_Script_Enablement_Package_Template.docx)
