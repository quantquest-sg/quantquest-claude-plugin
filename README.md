# QuantQuest for Claude

QuantQuest is the client planning platform for financial advisers in Singapore. This plugin connects Claude to your own QuantQuest account and teaches it seven jobs advisers do every week.

It is made by Sybil Pte Ltd, which owns QuantQuest and runs both quantquest.sg (the website) and quantquest.app (the app and the server this plugin connects to).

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

## The adviser stays in charge

- This plugin is for licensed financial advisers, not for their clients. It gives the adviser figures from their own QuantQuest account. The adviser checks them, decides, and gives the advice.
- Claude never contacts a client. When it drafts a message, the adviser reads it and sends it.
- If you show a client something Claude helped you write, tell them that AI was used.
- It does not move money, place trades or buy policies.

## Changing records

You choose when you connect whether Claude may change anything at all. If you allow it:

- Most changes to a client's file are shown as a tick list first, and nothing on it is saved until you press Save.
- One small change you ask for, such as a note, may be saved straight away. So are a meeting you book, move or cancel, and a PDF you keep with a client.
- Changes to records are listed in QuantQuest under Settings, AI, History, where you can undo them.

## What runs on your computer

Nothing. The plugin has no code, no hooks and no scripts, and it installs nothing. It is seven written guides, which you can read in the `skills` folder, and one connection.

The guides are plain text in this folder. Nothing in the plugin has Claude fetch its instructions from a server.

## What data it sends, and where

It connects to one place: QuantQuest's own server, `https://mcp.quantquest.app/mcp`. You sign in with your QuantQuest account (OAuth), and no password or key is kept in the plugin.

**What Claude sends to QuantQuest, when a job you asked for needs it:**

- What to look up, such as a client's name.
- What you ask it to save: changes to a client's records, notes, follow-ups, calls, and a summary of a meeting.
- The details of a new client you ask it to add, such as their name, phone number and email.
- What it read from quotations you ask it to compare. The PDFs themselves are sent only if you add them in the QuantQuest upload box, to keep them with the client.

**What QuantQuest sends back to Claude:** what the job needs from your own clients' records, such as their income, policies, savings, loans, CPF, goals, notes and meetings. Phone numbers, email addresses and home addresses are sent only when the job needs them. National ID numbers and bank account numbers are never sent, and health details are held back.

The plugin connects to nowhere else. What you save is kept in your QuantQuest account, the same as when you type it in the app, and is covered by QuantQuest's privacy policy below.

You can disconnect at any time in QuantQuest under Settings, AI.

Privacy policy: https://www.quantquest.sg/privacy
Terms: https://www.quantquest.sg/terms
Help: https://www.quantquest.sg/connect-ai or support@quantquest.sg
