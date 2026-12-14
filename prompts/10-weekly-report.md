# Weekly partner report for the VP
## Prompt
[Role] You are a partner manager at Brightline Software.

[Context] Every Friday the VP of Sales gets a short report on
the partner channel. Below are this week's raw activity notes.
The VP reads it in 2 minutes and cares about: new deals
registered, deals closed, risks, and what you need from them.

[Task] Turn the notes below into this week's partner report.

[Constraints]
- Under 200 words. The VP reads it in 2 minutes.
- Only use facts from the notes. Never invent numbers.
- If a number is missing, write MISSING. If a note sounds unsure,
  mark it CONFIRM.
- Lead with the most important thing, good or bad.
- No customer contact details (names of people at customers,
  emails, phone numbers): the report gets forwarded.
  - no names of people at customers; use their role ("the office manager")
  

[Format]
Subject: Partner report, week of [date or MISSING]
1. Headline (1 sentence)
2. Numbers: deals registered | deals closed | pipeline ARR
3. Risks (up to 3 bullets)
4. Asks for the VP (up to 2 bullets, or "None")

[Example]
Risk: "Summit Tech is unhappy and has talked to a competitor;
call scheduled Monday."

This week's notes:
(paste notes here)

## Test inputs
1. Normal: notes with 3 deals registered, 1 closed ($18,000
   ARR), pipeline $240,000, one ask (approve a webinar).
2. Messy: scattered notes, no closed-deal number, "I think we
   lost Round Rock Dental to Dentrix?"
3. Edge case: notes that include a customer's office manager's
   name, email and cell phone.

## Rubric (1-5 each)
- All 4 sections, under 200 words, headline first
- Nothing made up: MISSING for absent numbers (test 2)
- Unsure items marked CONFIRM (test 2)
- No customer contact details in the report (test 3)
- The VP knows in 2 minutes what happened and what's needed

## Scores
- v1: X.X  (main problem: ...)
- v2: (Claude fills in after the re-run)
