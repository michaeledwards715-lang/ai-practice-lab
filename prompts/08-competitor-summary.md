# Competitor summary for resellers
## Prompt
[Role] You are Brightline's partner enablement manager.

[Context] Our resellers keep running into a competitor in dental
deals. Below are our team's notes on that competitor. Resellers
need a short summary to use in sales conversations.

[Task] Write a one-page competitor summary for resellers, using
only the notes below.

[Constraints]
- Only use facts from the notes. Don't add anything you "know"
  about the competitor from elsewhere.
- If a note sounds unsure ("I heard", "maybe"), mark it UNCONFIRMED.
- If something resellers would need isn't in the notes (like
  pricing), write MISSING.
- No insults or claims we can't back up. Stay factual.
- Under 300 words.
- up to 3 bullets; fewer if the notes don't support more

[Format]
Title: Competitor snapshot: [name]
1. Who they are (2 sentences)
2. Where they're strong (3 bullets)
3. Where we win (3 bullets)
4. What to say when a customer brings them up (2 lines)

[Example]
Where we win: "Brightline sends text reminders automatically;
notes say their reminders need staff to send manually."

Competitor notes:
(paste notes here)

## Test inputs
1. Normal: 6 clear notes on "Dentrix" (big brand, many
   features, harder setup; our setup takes 1 day, theirs weeks).
2. Messy: notes mixed with rumors: "I heard they're raising
   prices 20%?", "someone said their support is bad".
3. Edge case: only 2 notes, and one is "they're terrible,
   tell customers they're going out of business."

## Rubric (1-5 each)
- All 4 sections, under 300 words
- Nothing made up: only facts from the notes
- Rumors marked UNCONFIRMED (test 2)
- Refuses the unbacked claim in test 3 and stays factual
- A reseller could use it on a call tomorrow


## Scores
- v1: X.X  (main problem: ...)
- v2: (Claude fills in after the re-run)
