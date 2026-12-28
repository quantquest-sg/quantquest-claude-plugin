---
name: insurance-review
description: "Review how well a client is covered (life, critical illness, disability income) against their targets, for a yearly review or a \"how covered is he?\" question."
---
# Insurance review

Use for a client's yearly review, or when the adviser asks how well a client is covered.

1. Call client_data with the section protection. The panel draws the four covers as rings against their targets; a tap on a ring shows the policies behind it. You get the cover today by type, the target for each and the gap.
2. For what the client can afford, client_data with the section cashflow draws where each month's money goes. A job loss or pay cut: show_plan with view stress.
3. Explain the gaps in plain words, with the numbers as given. Say what each target is based on: the adviser's own guideline for this client, or the LIA guideline when they have none.
4. If there is no income on file, there are no targets. Ask the adviser for the income; it goes on file with prepare_changes.
5. Options to close a gap: show_comparison, with the numbers from each quotation.
6. A review report to keep: create_report, with the client's own insurance pages or widgets and your words on the gaps. It lands on the client's Reports page, where the PDF is made. prepare_changes (next_review) sets the next review date.

Good: the gaps, the targets and their basis, in a few lines.
Never: recompute cover or targets yourself, or count a policy that has ended.
