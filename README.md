# QuantQuest for Claude

QuantQuest is the client planning platform for financial advisers in Singapore. This plugin connects Claude to your own QuantQuest account and teaches it seven jobs advisers do every week.

You need a QuantQuest adviser account on a paid plan, with two-step sign-in turned on. Clients cannot use it.

## What it can do

- **client-follow-up**: Keep on top of follow-ups with clients: log a call or message, set a follow-up with a due day, book the next meeting, and tick off what was promised.
- **compare-quotations**: Compare two or three insurance quotations or brochures (PDFs) for one client against the cover they already have, and keep the PDFs with the client.
- **daily-brief**: The adviser's morning brief: today's meetings, reviews waiting, fact-finds back, reviews due, follow-ups due and the day's dates, in a few lines.
- **insurance-review**: Review how well a client is covered (life, critical illness, disability income) against their targets, for a yearly review or a "how covered is he?" question.
- **new-client-intake**: Add someone new to the adviser's QuantQuest book from a chat, a name card, a referral or a first meeting, without making a duplicate.
- **retirement-and-cpf**: Work through a client's retirement and CPF: where they are heading, what CPF LIFE pays, and what a top-up, a transfer, a later retirement or more saving would change.
- **update-from-a-meeting**: Bring a client's QuantQuest file up to date after a meeting, call or chat, from a transcript, the adviser's notes or what they type.

## How to start

1. Install the plugin, then press Connect on QuantQuest.
2. Sign in to QuantQuest and press Allow. You choose whether Claude may change records or only read them.
3. Ask in your own words, for example:
   - "What does my day look like?"
   - "Brief me before I meet Tan Wei Ming."
   - "Here are my notes from today's meeting. Update the client's file."
   - "Compare these two quotations with the cover my client has now."

## Changing records

Claude shows most changes as a tick list first, and nothing on it is saved until you press Save. Every change is listed in QuantQuest under Settings, AI, History, where you can undo it.

## What data it sends

- The plugin has no code that runs on your computer. It holds written guides and the address of QuantQuest's server, `https://mcp.quantquest.app/mcp`.
- When Claude uses QuantQuest, it sends that server your request (for example a client's name, or the change to save). QuantQuest sends back what the job needs from your own clients' records, and Claude reads it.
- QuantQuest keeps national ID numbers, bank account numbers and health details out of what it sends back.
- It does not move money, place trades or buy policies.
- You can disconnect at any time in QuantQuest under Settings, AI.

Privacy policy: https://www.quantquest.sg/privacy
Terms: https://www.quantquest.sg/terms
Help: https://www.quantquest.sg/connect-ai or support@quantquest.sg
