# Demo 5: Consumer Banking and Lending Operations - Workout Case Preparation Workflow

## Scenario
A batch of borrower hardship requests is waiting for review against newly updated workout
eligibility guidelines. One of the guideline's exceptions is easy to misapply in either direction:
a borrower with a recent prior workout would normally be routed away from standard Forbearance -
unless the current hardship is tied to a newly declared disaster area, in which case standard
Forbearance remains available and the case goes to a different, expedited queue entirely.

## Duration
25 minutes

## Persona
Lending Operations & Workout Specialist, Cornerstone National Bank (CNB), West Des Moines

## Business objective
Organize a batch of pending workout cases against the updated guidelines - criteria, exceptions,
and required documentation - so underwriters can make timely, well-documented determinations.
Document the organization process as a reusable skill.

## Why this demo is structured differently, and a guardrail that applies throughout
This demo touches borrower hardship cases, so the guardrail is stricter than in the other demos:
**Copilot organizes case facts against criteria and flags exceptions for underwriter review. It
never determines eligibility, and it never drafts borrower-facing communication in this demo.**
Every prompt below is written to ask for organization and flagging, not a decision - keep that
distinction explicit when facilitating, and correct any prompt that drifts toward "does this
borrower qualify."

## Learning objectives
- Organize case facts against multiple eligibility criteria sets from a dense guidelines document.
- Cross-reference a batch of cases against guideline criteria using the built-in **Analyst** agent.
- Catch an exception that requires routing one way, and a second exception that reverses the
  routing again under a specific condition.
- Validate every organized finding against its exact source before it reaches an underwriter.
- Document the case-preparation process as a reusable skill.
- Treat the agent sketch as optional.

## Approved applications
Copilot Chat, Word, Excel

## Agent
Copilot Chat for extraction and drafting steps. The built-in **Analyst** agent for cross-
referencing the batch of cases against the eligibility criteria - a quantitative, structured-data
task. Idea Coach is optional for the challenge step. Part C (agent sketch) is optional and
conceptual only.

## Required files
- [CNB_Borrower_Workout_Eligibility_Guidelines.docx](CNB_Borrower_Workout_Eligibility_Guidelines.docx)
- [Loan_Account_Workout_History_Tracker.xlsx](Loan_Account_Workout_History_Tracker.xlsx)
- [Workout_Case_Review_Request_Correspondence.docx](Workout_Case_Review_Request_Correspondence.docx)
- [Workout_Case_Review_Brief_Template.docx](Workout_Case_Review_Brief_Template.docx)

## Environment preparation
Stage all four resource files in an approved Microsoft 365 file location. Open the guidelines, the
tracker, and the template before the demo. Keep outputs labeled:
**DRAFT - PRELIMINARY CASE ORGANIZATION - NOT AN ELIGIBILITY DETERMINATION - REQUIRES UNDERWRITER
REVIEW**.

## Demo storyline
Part A organizes the pending cases against the guidelines, cross-references them against the
tracker, challenges the first read of the disaster-area exception, validates the organized
findings, and creates the case review brief. Part B documents the process as a reusable skill.
Part C is an optional, conceptual agent sketch.

---

## Part A: Run the workflow

### A1. Weak prompt (baseline)
```text
Which of these borrowers qualify for a workout?
```

### A2. Structured criteria extraction (ground)
```text
Goal: Extract a complete, structured summary of the eligibility criteria and exceptions in this guidelines document, organized for case preparation, not for a final decision. Context: I am the Lending Operations & Workout Specialist at Cornerstone National Bank preparing this week's pending cases for underwriter review. Source: Use CNB_Borrower_Workout_Eligibility_Guidelines.docx only. Expectations: Return a table with columns Workout Path, Criteria, Exception or Condition (if any), and Required Documentation. Quote Section 8.2 exactly rather than paraphrasing it, since it reverses the routing implied by Section 8.1.
```

### A3. Cross-reference with the Analyst agent
Switch to the **Analyst** agent for this step.
```text
Goal: Organize each pending case against the extracted criteria for underwriter review - do not determine eligibility. Context: Same review. Source: Use the structured criteria summary from the previous step and Loan_Account_Workout_History_Tracker.xlsx, Pending Cases tab. Expectations: For each case, state its current Preliminary_Routing_Flag, whether a disaster-area circumstance is reported, and the months since any prior workout. Group cases by which queue they appear to be heading toward, and flag anything ambiguous for the underwriter.
```

### A4. Challenge
```text
Challenge the organization of cases with both a recent prior workout and a disaster-area flag. Could these cases be mistakenly prepared for the Alternative Workout Review Committee because of the recent prior workout, when Section 8.2 says they should go to the Disaster Relief Workout Queue instead? Double-check each flagged case individually.
```

### A5. Validate
```text
Validate the case organization. For each case, cite the exact guideline section and tracker row it is based on, and label it as a Sourced Fact, an AI Interpretation, or a Human Decision still required (the actual eligibility determination). Explicitly confirm that no case summary states a final eligibility conclusion.
```

### A6. Create
```text
Using only the validated organization, draft the case review brief using Workout_Case_Review_Brief_Template.docx as the structure, one section per case or a combined table if clearer. Use "Preliminary routing suggestion" language throughout, never "approved" or "denied." Put the full disclaimer at the top exactly as it appears in the template.
```

### A7. Communicate
```text
Draft a short email to Theresa Lindqvist summarizing how many cases are prepared for each queue, which cases need the most underwriter attention, and any open questions. Make clear this is organized case information for underwriter determination, not a set of recommendations to act on directly.
```

---

## Part B: Define it as a reusable skill
```text
We just organized a batch of workout cases using a fixed process: extract criteria and exceptions with exact wording preserved, cross-reference each case against the criteria, specifically challenge cases where two exceptions could point in different directions, validate every finding against its source, and package the result without stating a final eligibility conclusion. Document this as a named, reusable skill definition: Skill Name, Trigger, Required Inputs, Step-by-Step Instructions, Fixed Output Schema, Guardrails, and Owner.
```

```text
Pressure-test the skill definition: would it still work for a guidelines document with a different kind of reversing exception, or a different loan product entirely? Tighten anywhere it is quietly specific to mortgage and home equity workouts.
```

**Expected artifact:** a named skill definition (for example, "Workout Case Preparation Skill v1")
whose guardrails section explicitly states the skill never determines eligibility or drafts
borrower-facing communication.

## Part C: Sketch it as an agent (optional, forward-looking)
```text
Optional: Sketch a lightweight shared agent based on the skill definition from Part B, if custom agents are available in our environment. Include a name, a one-sentence description, instructions encoding the same trigger/steps/schema/guardrails, the knowledge sources it would need, and two or three sample prompts. Flag what would need Compliance and Legal review before this goes beyond a sketch - this is a lending-adjacent workflow and likely needs more governance scrutiny than most.
```

**Facilitator note:** do not build or deploy an actual agent live unless the environment is
confirmed to support it, and treat the governance flag in this sketch as a real requirement, not
a formality.

---

## Prompt-stringing transitions
1. Weak prompt (A1) to structured criteria extraction (A2)
2. Criteria extraction (A2) to Analyst-agent case organization (A3)
3. Organized cases (A3) to the reversing-exception challenge (A4)
4. Challenged organization (A4) to validation (A5)
5. Validated organization (A5) to the case review brief (A6)
6. Case review brief (A6) to stakeholder communication (A7)
7. The proven workflow (A1-A7) to a documented skill definition (B1-B2)
8. The documented skill (B1-B2) to an agent sketch (C1)

## Expected output after each major step
- A2 should capture all three workout paths' criteria plus both Section 8 exceptions, quoting
  8.2 exactly.
- A3/A4 should correctly route CASE-303 and CASE-306 to the Disaster Relief Workout Queue despite
  their recent prior workouts (the 8.2 exception), while CASE-302 and CASE-307 (recent prior
  workout, no disaster flag) correctly route to the Alternative Workout Review Committee.
- CASE-301 and CASE-304 (no prior workout) should be organized for standard criteria review.
- CASE-305 (prior workout outside 24 months) should also be organized for standard criteria
  review.
- No output at any step should state that a specific borrower "qualifies" or "does not qualify" -
  only that a case is organized/prepared for a specific review path.

## Facilitator talking points
- This is the most sensitive demo in the program - emphasize organize-and-flag, not decide, at
  every step.
- The Section 8.1/8.2 pattern mirrors the buried-exception pattern from the Fraud and Claims
  demos, but the stakes here are about a borrower's access to assistance, which is why the
  guardrail is stricter.
- Analyst's value is working through a batch of cases against criteria quickly and consistently,
  freeing the specialist's time for the judgment calls that remain genuinely human.

## Validation checkpoints
- Validate source: confirm the exact guidelines document and tracker tab were used.
- Validate facts: trace every case's routing flag to its exact guideline section.
- Validate calculations: confirm Months_Since_Prior_Workout reconciles with the tracker's own
  dates.
- Validate assumptions: mark anything about a borrower's actual circumstances beyond the tracker
  data as an assumption, not a fact.
- Validate completeness: confirm every case in the batch was organized, not just the easy ones.
- Validate neutrality: confirm no output states a final eligibility conclusion.

## Responsible AI notes
Copilot organizes case facts and flags exceptions for human review. It does not and must not
determine workout eligibility, approve or deny any case, or draft borrower-facing communication
in this demo. All eligibility determinations require a qualified underwriter's review and sign-
off, and all borrower communication requires compliance review before it is sent. This is a
lending-adjacent workflow; treat the guardrails here as non-negotiable, not illustrative.

## Troubleshooting
- If Copilot states that a case "qualifies" or "is approved," stop and ask it to restate the
  finding as an organized fact for underwriter review instead.
- If the Analyst agent does not engage with the tracker, confirm it is staged and referenced by
  its exact file and tab name.
- If a case's routing flag seems to ignore Section 8.2, ask Copilot to re-check that specific case
  against the exact exception wording before accepting the organization.

## Recovery path
Use the supplied guidelines, tracker, correspondence, and template directly. Narrate the
transition from "recent prior workout, so excluded" to "recent prior workout, but disaster-area
exception applies - prepared for the expedited queue instead."

## Shortened demonstration path
If short on time, run A2, A4, A5, and A6, then go straight to B1. Skip Part C or narrate it.

## Final deliverable
Structured criteria and exception summary, Analyst-organized case batch, a challenge-and-
validation pass addressing the reversing exception, a case review brief using organize-and-flag
language throughout, a stakeholder email, a documented skill definition, and an optional agent
sketch.

## Key takeaway
When one exception can reverse another, organizing cases consistently against the exact guideline
wording - and never letting the tool state a final eligibility conclusion - is what keeps this
workflow safe to use for something this sensitive.

## Relative links to resource files
- [CNB_Borrower_Workout_Eligibility_Guidelines.docx](CNB_Borrower_Workout_Eligibility_Guidelines.docx)
- [Loan_Account_Workout_History_Tracker.xlsx](Loan_Account_Workout_History_Tracker.xlsx)
- [Workout_Case_Review_Request_Correspondence.docx](Workout_Case_Review_Request_Correspondence.docx)
- [Workout_Case_Review_Brief_Template.docx](Workout_Case_Review_Brief_Template.docx)
