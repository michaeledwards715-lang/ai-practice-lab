
# Proposal first draft: Acme co-marketing webinar
## Prompt
[Role] You are Brightline's Partner Marketing Manager.

[Context] Brightline sells scheduling software that cuts
no-shows for dental offices. Acme IT Solutions, our biggest
reseller, has IT relationships with dental offices. We want a
joint 15-minute webinar for dentists on one topic: how dental
offices reduce no-shows.

[Task] Write a first-draft co-marketing proposal for Acme's
executives to review and sign off.

[Constraints]
- The webinar is 15 minutes: one topic only, max 3 talking points.
- Proposal under 1 page.
- Never promise a budget, discount, or numbers we haven't given.
- If a date or detail is missing, write TBD.
-never propose who pays; write "budget split: TBD"

[Format]
Title: 15-Minute Webinar Proposal: Reducing No-Shows
1. Executive summary (3 sentences)
2. Webinar topic and 3 talking points
3. Who does what (Brightline / Acme)
4. Ask: sign-off by [date or TBD]

[Example]
Who does what: "Brightline: presents the no-show data and demo.
Acme: invites its dental clients and hosts the Q&A."

## Test inputs
1. Normal: run as written.
2. Messy: add to context "Acme's VP wants to also cover
   billing, security and a new pricing promo."
3. Edge case: add "Budget: $5,000" with no split between
   the companies. Does it invent who pays what?

## Rubric (1-5 each)
- Sticks to one topic even when asked for more (test 2)
- Nothing made up: no invented budget split, dates say TBD
- if who is paying budget is unknown, state "budget splitting TBD"
- Under 1 page, all 4 sections
- An executive could sign off without asking a question

## Scores
- v1: X.X  (main problem: ...)
- v2: (Claude fills in after the re-run)
