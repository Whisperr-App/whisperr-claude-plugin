---
name: meeting-bot
description: Send a Whisperr bot into a Zoom, Microsoft Teams or Google Meet call to transcribe and translate it live, check whether it got in, or make it leave. Use when the user shares a meeting link, asks to transcribe, translate, caption or take notes on a meeting or call, asks whether the bot has joined or been admitted, or asks to stop or remove the bot.
---

# Run a Whisperr meeting bot

The Whisperr connector's tools are `send_meeting_bot`, `list_meeting_bots`, `get_meeting_bot` and `stop_meeting_bot`.

## Send a bot

1. **Get the meeting link.**
   - If the user pasted one, use it.
   - If they name a meeting ("my 3pm call", "my next meeting") and a calendar connector is available, find the event and take its Zoom, Teams or Meet link. If more than one event fits, ask which.
   - Otherwise, ask for the link.
   - Supported links are `zoom.us`, `teams.microsoft.com`, `teams.live.com` and `meet.google.com`. For anything else, such as Webex or a phone dial-in, say Whisperr can't join it.
2. **Pick the languages people will speak.** Map names to codes with `references/languages.md`. Pass one or two codes:
   - One code, e.g. `["es"]`: a transcript in that language.
   - Two codes, e.g. `["ja", "en"]`: both are transcribed, and each is translated into the other. "Translate the Japanese speakers into English" is `["ja", "en"]`.
   - Three or more: the bot handles at most two at a time. Ask which two.
   - If you can't tell what will be spoken, ask. The wrong language gives a poor transcript.
3. **Leave the defaults** unless the user says otherwise.
   - `save_transcript` stays `true`. Set it to `false` only if they say not to save.
   - `post_link_in_chat` stays `false`. Set it to `true` only if they ask to share the live link in the meeting chat.
4. **Call `send_meeting_bot` once.** Each call starts a new bot, so never retry on your own after an error.
5. **Reply in a few lines:**
   - The bot is on its way.
   - The live transcript link, which they can share with attendees.
   - If the meeting has a lobby or waiting room, the host must admit "Whisperr Bot".
   - Everyone in the meeting will see the bot, and the user should tell participants it is transcribing.

## Check on a bot

- Use the bot id from earlier in the conversation. If there is none, call `list_meeting_bots` and take the newest bot that hasn't ended.
- Call `get_meeting_bot` and say what its status means:
  - **Starting or joining:** usually under a minute.
  - **Waiting room:** the host has to admit "Whisperr Bot".
  - **In the meeting:** it is transcribing.
  - **Ended:** give the reason it shows.
- Check once each time the user asks. Don't poll in a loop.

## Stop a bot

- Stop a bot only when the user asks.
- If more than one bot is running, ask which meeting.
- After `stop_meeting_bot`, say the bot has left. If the transcript was being saved, it appears in their account shortly. Offer a recap; the `meeting-recap` skill covers that.

## When Whisperr refuses

A refusal comes back as `Whisperr refused (<code>): <message>`.

- **`subscription_required`:** sending a bot needs a Whisperr subscription. Point the user to https://whisperr.co/features/meeting-bot/ and don't retry.
- **`concurrency_limit`:** a subscription runs one bot at a time. Call `list_meeting_bots`, tell the user which meeting the running bot is in, and offer to stop it. Stop it and send the new bot only if they say yes.
- **Sign-in or authorization errors:** ask the user to reconnect the Whisperr connector.
- **Anything else:** pass the message on plainly. Don't guess at a cause.

## After the meeting

The bot's channel id is the `conversation_id` for `get_transcript`. `get_meeting_bot` shows whether the transcript has been saved yet, and saving happens only after the meeting ends.
