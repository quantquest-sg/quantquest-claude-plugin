---
name: client-follow-up
description: "Keep on top of follow-ups with clients: log a call or message, set a follow-up with a due day, book the next meeting, and tick off what was promised."
---
# Client follow-up

Use after a call or message with a client, when the adviser promises something, or when they ask what they still owe someone.

1. Which client: show_client_card with the name as query if it could be more than one person.
2. What is open: my_day with view follow_ups and the client_id shows their follow-ups and what was promised in meeting reviews, each with a task_id.
3. A call or message just happened, or something to do by a day: prepare_changes with a call_log item (what it was about, and a follow-up with its due day if there is one) or a follow_up item (the adviser's words and the day). Confirm the day when they said something loose like "next week". The adviser presses Save; one Undo takes it back.
4. Done: prepare_changes with a follow_up item and its task_id (done true). done false opens it again; operation remove takes back one added by mistake.
5. A meeting to book or move: schedule_meeting with the day and the time (Singapore, 24-hour), or with the meeting_id to move it. Confirm the time first. A meeting that has not happened can be cancelled with schedule_meeting, its meeting_id and cancel true.
6. A message to send the client: write it in the adviser's voice, short, and leave the sending to them.

Good: every promise has a day, and the adviser can see it in QuantQuest.
Never: book or cancel a meeting without the adviser saying the day and time, or send anything to a client yourself.
