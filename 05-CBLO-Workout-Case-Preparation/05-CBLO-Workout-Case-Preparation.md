## Demo 5: Workout Case Preparation

**Duration:** 25 minutes

**Persona:** Lending Operations & Workout Specialist, Cornerstone National Bank (CNB)

### Scenario

A batch of fictional borrower hardship cases needs to be organized against updated workout guidelines. Your task is to prepare the case facts and flag exceptions for an underwriter's review.

### Before you start

Upload these files to an approved Microsoft 365 location. Before each prompt, attach or reference the files listed for that step.

- [Borrower workout eligibility guidelines](CNB_Borrower_Workout_Eligibility_Guidelines.docx)
- [Loan account workout history tracker](Loan_Account_Workout_History_Tracker.xlsx)
- [Case review request correspondence](Workout_Case_Review_Request_Correspondence.docx)
- [Case review brief template](Workout_Case_Review_Brief_Template.docx)

Use **Copilot Chat** and the built-in **Analyst** agent. If Copilot cannot access a file, resolve access before relying on its response.

**Guardrail:** Copilot organizes facts and flags questions for an underwriter. It must not determine eligibility, approve or deny a case, or draft borrower-facing communication.

### Step 1: Extract the guidelines - 5 minutes

In **Copilot Chat**, reference:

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

Review all of Section 8, including Sections 8.1 and 8.2. Quote Section 8.2 in full and explain how it relates to Section 8.1 without making an eligibility decision.

Separate facts stated in the guidelines from your interpretation. Mark missing information "Not stated." Do not approve, deny, or determine eligibility for any borrower.
```

Keep this conversation open.

### Step 2: Organize cases with Analyst - 6 minutes

Open the built-in **Analyst** agent. Reference both files:

- `CNB_Borrower_Workout_Eligibility_Guidelines.docx`
- `Loan_Account_Workout_History_Tracker.xlsx`

```text
Act as a Lending Operations & Workout Specialist preparing a batch of cases for underwriter review.

Use CNB_Borrower_Workout_Eligibility_Guidelines.docx and the Pending Cases sheet in Loan_Account_Workout_History_Tracker.xlsx to organize each case.

For each case, show:
- Case identifier
- Current Preliminary_Routing_Flag
- Whether a disaster-area circumstance is reported
- Months since any prior workout, where available
- Relevant guideline sections and reported case facts
- A preliminary review queue to confirm with the underwriter
- Missing information or questions for the underwriter

Pay particular attention to cases involving both a recent prior workout and a reported disaster-area circumstance. Cite the guideline section and tracker sheet and row or other identifying details for each finding.

Separate sourced facts from interpretations. Do not invent missing information or determine whether a borrower qualifies.
```

Copy the Analyst response. Return to the original **Copilot Chat** conversation and paste it there for the remaining steps.

### Step 3: Challenge and validate - 5 minutes

In the original chat, reference both files:

- `CNB_Borrower_Workout_Eligibility_Guidelines.docx`
- `Loan_Account_Workout_History_Tracker.xlsx`

```text
Challenge the preliminary case organization in this conversation.

Review each case with both a recent prior workout and a reported disaster-area circumstance against Sections 8.1 and 8.2 of CNB_Borrower_Workout_Eligibility_Guidelines.docx.

For each material finding:
- Show the case identifier and relevant tracker facts
- Cite the exact guideline section and tracker location
- Explain whether the preliminary review queue needs confirmation or correction
- Separate sourced facts, AI interpretation, and human decisions still required
- Identify missing information or calculation checks

Quote the relevant exception language. Do not determine eligibility, approve or deny a case, or draft borrower-facing communication.
```

**Human checkpoint:** Compare the flagged cases and exception wording with the source files. Confirm that each case is presented for underwriter review - not as an eligibility decision.

### Step 4: Create the case review brief - 6 minutes

**Reference all three files:**

- `CNB_Borrower_Workout_Eligibility_Guidelines.docx`
- `Loan_Account_Workout_History_Tracker.xlsx`
- `Workout_Case_Review_Brief_Template.docx`

```text
Using the verified findings and corrections in this conversation, draft a case review brief following Workout_Case_Review_Brief_Template.docx.

Include:
- A concise overview of the batch
- The relevant criteria and exceptions
- Case facts organized by preliminary review queue
- Cases and exceptions requiring underwriter attention
- Missing documentation or information
- Open questions and checks for the underwriter

Cite the guideline sections and tracker locations for material claims. Clearly distinguish sourced facts from interpretations and proposed review queues.

Use preliminary language throughout. Do not determine eligibility, approve or deny a case, or draft borrower-facing communication.

Place this disclaimer at the top:
DRAFT - PRELIMINARY CASE ORGANIZATION - NOT AN ELIGIBILITY DETERMINATION - REQUIRES UNDERWRITER REVIEW
```

Open the template in Word, save a working copy, and place the draft in its appropriate sections. Check the case facts and exception language against the sources.

### Step 5: Draft an internal update - 3 minutes

**Reference:**

- `Workout_Case_Review_Request_Correspondence.docx`
- The reviewed case brief created in Step 4, or the guidelines and tracker

```text
Using the verified findings in this conversation and Workout_Case_Review_Request_Correspondence.docx for context, draft a concise internal email to Theresa Lindqvist.

Summarize how many cases are organized for each preliminary review queue, which cases need underwriter attention, and the main open questions.

Make clear that these are preliminary case facts for underwriter review, not eligibility decisions. Do not invent recipient details, commitments, dates, or case facts. Label the email as a draft for human review and do not send it.
```

### What to check

- Every case in the tracker is accounted for.
- Sections 8.1 and 8.2 are considered together where relevant.
- Case facts and preliminary queues are supported by the guidelines and tracker.
- Missing information is flagged for the underwriter.
- No output states that a borrower qualifies or does not qualify.

### Optional: Define a reusable skill

Use the same conversation and reference the reviewed case brief if needed.

```text
Turn the workout case-preparation workflow we just completed into a reusable skill definition.

Include a name, purpose, trigger, required inputs, steps, output schema, source-validation checks, and human-review guardrails. Generalize it so it can accommodate different workout guidelines and exception types.

The skill must organize facts and flag questions for an underwriter. It must not determine eligibility, approve or deny cases, or draft borrower-facing communication. Identify approvals needed before live use.
```

### Optional: Sketch a custom agent

Use the same conversation and reference the reviewed case brief if needed. This exercise does not require the optional skill step.

```text
Draft a design for a custom agent that helps a lending operations team prepare workout cases for underwriter review.

Provide a name, description, instructions, suggested knowledge sources, three example prompts, and guardrails for citations, missing information, sensitive data, and human approval. The agent must not determine eligibility, approve or deny cases, draft borrower-facing communication, or send messages automatically.

Identify Compliance, Legal, and technology approvals needed before deployment.
```

**Guardrail:** All eligibility determinations belong to a qualified underwriter. Borrower communications require the appropriate review before they are sent.
