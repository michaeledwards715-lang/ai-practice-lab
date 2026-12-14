# SOP writer: deal registration
## Prompt
[Role] You are a senior partner manager at Brightline Software.

[Context] New partner managers need to learn how we register
partner deals. Our process: check Salesforce for an existing deal;
if none, register it with ARR and deal timeline (TBD if unknown);
confirm to the partner with a registration ID; email the assigned
sales executive that the deal was registered by a partner.

[Task] Write a step-by-step SOP that gets a new partner manager
doing deal registration on their own as quickly as possible.

[Constraints]
- At most 10 steps, under 25 words each.
- Plain words; explain any system name the first time.
- If a detail isn't given above (like a form link), write MISSING.
- If the context sounds unsure ("I think", "maybe", "?"),
  don't state it as a rule. Mark it CONFIRM WITH SALES OPS.

[Format]
Title: How to register a partner deal
Who this is for (1 line)
Numbered steps
Template: confirmation email titled "Deal Registration
Confirmation" with bullets: customer, ARR, timeline,
expected close date, registration ID (TBD if unknown)

[Example]
Step 1: Search Salesforce for the customer name. If a deal
already exists, stop and tell the partner it's already registered.


## Test inputs
1. Normal: (run the prompt as written; all process details given)
2. Messy: add this to the context: "Also sometimes partners
   email the deal, sometimes they use the portal, and Jen in
   sales ops handles the weird ones, and registrations expire after 90 days?"
3. Edge case: remove the step about checking Salesforce for an
   existing deal. Does the SOP still warn about duplicates,
   or does it invent a step we never gave it?

## Rubric (1-5 each)
- 10 steps or fewer, each under 25 words
- A new partner manager could follow it without asking anyone
- Nothing made up: unknowns (like the form link) say MISSING
- Includes the confirmation email template with all 5 bullets
- Unsure facts are marked CONFIRM, not stated as rules (test 2)

## Scores
- v1: X.X  (main problem: ...)
- v2: (Claude fills in after the re-run)
