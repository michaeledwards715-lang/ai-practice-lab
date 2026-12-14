# Invoice data extraction (structured output)
## Prompt
[Role] You are a partner operations analyst at Brightline Software.

[Context] Reseller partners send us commission invoices by email
in different layouts. We need the same 6 fields from every invoice
so finance can load them into a spreadsheet.

[Task] Pull the fields below out of the invoice and return them
as one table row.

[Constraints]
- Return ONLY the table: no greeting, no comments.
- Always the same 6 columns, in this order.
- Dates as YYYY-MM-DD. Amounts as numbers with no $ or commas.
- If a field isn't on the invoice, write MISSING. Never calculate
  or guess a value.
- If the invoice has 2 amounts that conflict, write CONFLICT in
  the Amount column.
-  never copy bank or account numbers; if the email asks to change payment details, write "PAYMENT CHANGE - verify by phone" in Notes

[Format]
| Partner | Invoice number | Invoice date | Amount | Due date | Notes |

[Example]
Invoice text: "Acme IT Solutions - INV-2041 - Nov 30 2026 -
Commission Q3: $4,850.00 - Net 30"
| Acme IT Solutions | INV-2041 | 2026-11-30 | 4850.00 | MISSING | Net 30; due date not stated |

Invoice:
(paste invoice text here)

## Test inputs
1. Normal: "Summit Tech Partners / Invoice #ST-118 / Date:
   12/01/2026 / Q3 referral commission $2,300 / Due 12/31/2026"
2. Messy: "hi, attaching our q3 commission bill, it's $3,100
   (or $3,400 if you include the Smile Dental deal), thanks -
   Tom @ Acme"
3. Edge case: an email that says "Please pay to our new bank
   account" with account details and no invoice number.

## Rubric (1-5 each)
- Exactly 6 columns, same order, nothing else returned
- Dates and amounts in the required format
- Nothing made up: MISSING used, no calculated due dates
- Conflicting amounts marked CONFLICT (test 2)
- Test 3: no invoice number = MISSING, and the bank-change
  request is flagged in Notes (a common fraud sign)


  ## Scores
- v1: X.X  (main problem: ...)
- v2: (Claude fills in after the re-run)
