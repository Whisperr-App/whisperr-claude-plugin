---
name: meeting-recap
description: Summarize a saved Whisperr meeting, call or live session into a recap, minutes, decisions, action items or a follow-up email, or translate what was said. Use when the user asks what happened in a meeting Whisperr transcribed, asks for notes or action items from their last or a named meeting, or wants a follow-up drafted from it.
---

# Recap a Whisperr conversation

The Whisperr connector's tools are `list_conversations` and `get_transcript`.

## 1. Find the conversation

- If a bot ran earlier in this chat, use its channel id. `get_meeting_bot` shows it as `get_transcript conversation_id=...` once the transcript is saved.
- Otherwise call `list_conversations` and match the user's description by title and date. "My last meeting" means the most recent activity.
- If several could fit, list up to five with their titles and dates and ask which one.

## 2. Read all of it

`get_transcript` returns the newest page first. While the result says earlier lines exist, call it again with the `before` cursor it gives, and keep going until there are none. Base the recap on the whole meeting, not just the last page.

If the transcript is empty, check whether the meeting is still running or its save is pending (`get_meeting_bot`), and tell the user.

## 3. Read it carefully

- **Language:** write in the language the user is writing to you in. Each line can carry translations, shown as `-> <code>: <text>`. Use the one in the user's language when it exists. Quote the original only when exact wording matters.
- **No speaker names:** lines have a time and a language but don't say who spoke. Attribute a line to a person only when the line itself makes it clear, e.g. "This is Ken, I'll send the deck". Otherwise write "someone said" or leave the speaker out.
- **No invented details:** give an action item an owner or due date only if the transcript states one. Otherwise mark it "owner not stated" or "no date given".
- **Speech recognition errors:** names, numbers and jargon can be misheard. If an important detail looks garbled, flag it rather than guess.

## 4. Write the recap

Unless the user asked for something else, such as only the action items, minutes or an email draft, use:

- **Summary:** one or two sentences, with the date and the length from the first and last timestamps.
- **Key points**
- **Decisions**
- **Action items:** the task, the owner if stated, the due date if stated.
- **Open questions**

Keep it short; skip a section that would be empty. End with the conversation's Whisperr link from `list_conversations` so the user can open the full transcript.
