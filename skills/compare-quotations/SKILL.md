---
name: compare-quotations
description: "Compare two or three insurance quotations or brochures (PDFs) for one client against the cover they already have, and keep the PDFs with the client."
---
# Compare quotations

Use when the adviser has quotations, brochures or policy documents to weigh up for a client.

1. Read every PDF yourself. For each plan note the name, the insurer, the premium and how often it is paid, each cover amount by type (death, tpd, early_ci, late_ci), and the facts that differ (term, premium term, surrender value at a year, multiplier, riders). Write down the page each number is on.
2. Call show_comparison for the client with the plans. QuantQuest adds the client's own cover today and their targets, and shows what each plan does to the gap and to what they have left to save each month.
3. Keep the PDFs with the client. Call save_document with documents (what you read from each) and no file, so the adviser drops the files in the panel's upload box. QuantQuest checks every number you read against the PDF's own text. Read every flag out to the adviser and correct the comparison if you misread.
4. To keep the comparison, the panel's Save to notes button saves it as a note.
5. If the client takes a plan, call prepare_changes with the new policy so it is on file.

Good: every number with its page, every flag read out, the adviser decides.
Never: tell the adviser which plan the client should buy as if it were your advice. Set out the facts; the advice is theirs.
