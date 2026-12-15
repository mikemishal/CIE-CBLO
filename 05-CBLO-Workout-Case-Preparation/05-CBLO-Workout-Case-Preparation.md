# Demo 5: Workout Case Preparation

**Duration:** Approximately 25-35 minutes

**Persona:** Lending Operations & Workout Specialist, Cornerstone National Bank (CNB)

## Scenario

A batch of fictional borrower hardship cases needs to be organized against updated workout guidelines. First, use three prompts to prepare the cases for underwriter review. Then create an agent that can repeat the workflow in two prompts.

## Before you start

Upload these files to an approved Microsoft 365 location:

- [Borrower workout eligibility guidelines](CNB_Borrower_Workout_Eligibility_Guidelines.docx)
- [Loan account workout history tracker](Loan_Account_Workout_History_Tracker.xlsx)
- [Case review request correspondence](Workout_Case_Review_Request_Correspondence.docx)
- [Case review brief template](Workout_Case_Review_Brief_Template.docx)

You need access to **Copilot Chat**, the built-in **Analyst** agent, and an environment that allows you to create an agent with custom instructions.

**Guardrail:** Copilot organizes facts and flags questions for an underwriter. It must not determine eligibility, approve or deny a case, or draft borrower-facing communication.

## Part 1: Run the workflow with three prompts

### Prompt 1: Extract the guidelines

In **Copilot Chat**, attach or reference:

- `CNB_Borrower_Workout_Eligibility_Guidelines.docx`

```text
Act as a Lending Operations & Workout Specialist preparing cases for underwriter review at Cornerstone National Bank.

Read CNB_Borrower_Workout_Eligibility_Guidelines.docx and create a table with:
- Workout path
- Criteria
- Exceptions or conditions
- Required documentation
- Source section
- Open question

Review Sections 8.1 and 8.2 together. Quote Section 8.2 in full and explain how it relates to Section 8.1 without making an eligibility decision.

Separate sourced facts from interpretation. Mark missing information "Not stated." Do not approve, deny, or determine eligibility for any borrower.
```

Keep this conversation open.

### Prompt 2: Organize the cases

Open the built-in **Analyst** agent and attach or reference:

- `CNB_Borrower_Workout_Eligibility_Guidelines.docx`
- `Loan_Account_Workout_History_Tracker.xlsx`

```text
Using CNB_Borrower_Workout_Eligibility_Guidelines.docx and the Pending Cases sheet in Loan_Account_Workout_History_Tracker.xlsx, organize every case for underwriter review.

For each case, show:
- Case identifier and current Preliminary_Routing_Flag
- Reported disaster-area circumstances and months since any prior workout, where available
- Relevant guideline sections and case facts
- A preliminary review queue for the underwriter to confirm
- Missing information and open questions

Pay particular attention to cases involving both a recent prior workout and a reported disaster-area circumstance. Check Sections 8.1 and 8.2 together.

Cite the guideline section and tracker location for each finding. Separate sourced facts from interpretations. Do not invent missing information or determine whether a borrower qualifies.
```

Copy the Analyst response into the original Copilot Chat conversation.

**Human checkpoint:** Compare the case facts, preliminary queues, and exception wording with the source files. Correct unsupported findings before continuing.

### Prompt 3: Create and communicate

In the original chat, attach or reference:

- `CNB_Borrower_Workout_Eligibility_Guidelines.docx`
- `Loan_Account_Workout_History_Tracker.xlsx`
- `Workout_Case_Review_Brief_Template.docx`
- `Workout_Case_Review_Request_Correspondence.docx`

```text
Using the reviewed findings in this conversation and the four referenced files, draft a case review brief following Workout_Case_Review_Brief_Template.docx.

Include:
- A concise overview of the batch and relevant exceptions
- Case facts organized by preliminary review queue
- Cases, missing information, and questions needing underwriter attention
- A short internal draft email to Theresa Lindqvist summarizing the preliminary queues and open questions

Challenge the cases involving both a recent prior workout and a reported disaster-area circumstance. Check the organization against Sections 8.1 and 8.2 and identify any correction or uncertainty.

Cite guideline sections and tracker locations for material claims. Separate sourced facts from interpretations. Do not determine eligibility, approve or deny a case, draft borrower-facing communication, or send the email.

Place this disclaimer at the top of the brief:
DRAFT - PRELIMINARY CASE ORGANIZATION - NOT AN ELIGIBILITY DETERMINATION - REQUIRES UNDERWRITER REVIEW
```

Review the case facts and exception language against the sources. Save the brief in a working copy of the template.

## Part 2: Create an agent to repeat the workflow

In your organization's agent-creation experience:

1. Create a new agent named **Workout Case Preparation Assistant**.
2. Add the custom instructions below.
3. Add the four fictional files as knowledge sources if your environment supports them, or reference them in the agent conversation when prompted.
4. Save the agent for testing. Do not publish it broadly as part of this demo.

If the agent cannot read the tracker or another source, resolve access or use Analyst for that portion. Do not rely on an unsupported result.

### Custom agent instructions

Paste into the agent's **Instructions** field:

```text
You help a lending operations specialist organize workout case facts and flag questions for underwriter review.

Use only the files supplied or referenced by the user. If a required source is missing or inaccessible, identify it and ask for it; do not guess.

When asked to analyze a batch:
1. Extract the workout criteria, exceptions, and documentation requirements from the guidelines.
2. Quote the relevant exception language.
3. Organize every case using the tracker facts and suggest a preliminary review queue for the underwriter to confirm.
4. Pay particular attention to cases with both a recent prior workout and a reported disaster-area circumstance.
5. Identify missing information, calculation checks, and questions for the underwriter.
6. Cite guideline sections and tracker locations for material findings.
7. Stop and ask the user to review the findings before drafting the brief.

When the user asks for the brief after review:
1. Use the supplied template to draft a case review brief with case facts, preliminary queues, exceptions, missing information, and underwriter questions.
2. Use the correspondence for context to draft a concise internal update.
3. Label the brief: DRAFT - PRELIMINARY CASE ORGANIZATION - NOT AN ELIGIBILITY DETERMINATION - REQUIRES UNDERWRITER REVIEW.
4. Label the internal update as a draft for human review.

Separate sourced facts from interpretations. Do not invent case facts, determine eligibility, approve or deny a case, draft borrower-facing communication, or send messages. All final determinations belong to a qualified underwriter.
```

### Test prompt 1: Analyze

In the new agent conversation, attach or reference:

- `CNB_Borrower_Workout_Eligibility_Guidelines.docx`
- `Loan_Account_Workout_History_Tracker.xlsx`

```text
Organize the pending cases for underwriter review. Show the source evidence, preliminary review queues, exceptions, missing information, and open questions. Pause for my review before drafting the brief.
```

**Human checkpoint:** Verify the case facts, Sections 8.1 and 8.2, and preliminary queues against the files. Tell the agent about any corrections.

### Test prompt 2: Create

In the same agent conversation, attach or reference:

- `Workout_Case_Review_Brief_Template.docx`
- `Workout_Case_Review_Request_Correspondence.docx`

Keep the guidelines and tracker accessible.

```text
Using the reviewed findings and any corrections in this conversation, draft the case review brief and internal update. Cite the sources and label both as drafts for human review.
```

Compare the agent's output with the brief from Part 1. Check that every case is accounted for and that no output makes an eligibility decision.

## Optional: Define a reusable skill

```text
Document the workout case-preparation workflow as a reusable skill definition. Include its purpose, trigger, inputs, steps, output schema, validation checks, and human-review guardrails. Generalize it for other workout guidelines and exception types.

The skill must not determine eligibility, approve or deny cases, or draft borrower-facing communication.
```

**Guardrail:** All eligibility determinations belong to a qualified underwriter. The agent must not draft borrower-facing communication or send the internal update.
