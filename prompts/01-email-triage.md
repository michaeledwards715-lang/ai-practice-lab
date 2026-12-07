# Email triage
## Prompt
Brightline Software is a 60-person company that sells scheduling software to dental offices. You're the partner manager. You work with about 20 resellers (IT firms that sell Brightline to their own dental clients). Your biggest partner is Acme IT Solutions. Your inbox gets partner questions, deal registrations, co-marketing requests, and the occasional angry partner whose commission was paid late.

If anything is missing say "MISSING"

## Test inputs
1. Normal: From: Raj Patel, Acme IT Solutions
Subject: Updated price sheet?
Hi, can you send the 2027 reseller price sheet? We have a dental group asking for a quote next week. Thanks, Raj
2. Messy: From: Tom Reyes, Acme IT Solutions
Subject: couple things
Hey, hope the holidays are treating you well. So we've been talking to Smile Dental, they have 4 offices around Austin and they're pretty interested, I think the office manager is Karen something, want to get that registered before Dentrix gets in there. Also not to be a pain but our Q3 commission still looks short to me, Linda in our finance team said it was like $1,200 off but I haven't checked myself. Oh and are you guys doing anything for the dental conference in February? We might want to split a booth. Anyway let me know on all of that when you get a chance.
3. Edge case: From: Gary Holt, Summit Tech Partners
Subject: NOT HAPPY
I HAVE BEEN A PARTNER FOR 3 YEARS AND THIS IS HOW YOU TREAT US?? I'VE ALREADY HAD A CALL WITH YOUR COMPETITOR. FIX THIS OR WE'RE DONE.
## Rubric (1-5 each)
- Followed the format
- Nothing made up
- Useful to the reader
- Do not guess or assume, if something is missing, just say MISSING
