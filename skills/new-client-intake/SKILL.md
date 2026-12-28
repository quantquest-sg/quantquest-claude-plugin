---
name: new-client-intake
description: "Add someone new to the adviser's QuantQuest book from a chat, a name card, a referral or a first meeting, without making a duplicate."
---
# New client intake

Use when the adviser met, or was referred to, someone who is not in their book yet.

1. Check the book first. Call show_client_card with the name the adviser gave as query. If someone listed is the same person, work on that client instead of making a new one.
2. Show the new client. Call create_client without confirm, with everything the adviser gave: name, and if known email, phone, date_of_birth (YYYY-MM-DD), gender, occupation, company, and a short note on how the adviser knows them ("Mei Lin's colleague"). Nothing is made yet: the panel checks the book for the same name, email or phone, and the adviser taps Create client. Call create_client with confirm true yourself only when the chat has no panels, after the adviser confirms.
3. Fill in what you learnt. If the adviser told you about income, policies, savings, loans, family or goals, call prepare_changes for the new client_id so they tick and save it all at once. Take only what the client has today. Never write recommendations or needs-analysis numbers into the file.
4. Set the next step. A follow-up date goes in prepare_changes as next_review; a to-do goes in the same tick list as a follow_up item with its due day.

Good: one client, no duplicate, every fact the adviser gave saved in one Save, nothing invented.
Never: an identity number (NRIC or FIN), or medical details, in any field or note.
