# Whisperr for Claude

Put a live transcription and translation bot into your Zoom, Microsoft Teams or Google Meet call, then ask Claude about what was said. Whisperr transcribes and translates speech live in 100+ languages, and this plugin teaches Claude how to use it well.

## What it includes

- **The Whisperr connector.** Claude gets six tools: send, list, check and stop meeting bots, list your saved conversations, and read a transcript with its translations.
- **Skills.** These tell Claude when and how to use the tools:
  - `meeting-bot`: send a bot to a meeting link in the right languages, check whether the host has admitted it, and stop it when you ask.
  - `meeting-recap`: summarize a saved meeting with its decisions, action items and open questions, reading the whole transcript and its translations.
  - `search-conversations`: answer questions across your past meetings and sessions, such as "what did the client say about pricing last week?", with the conversation and time each answer came from.

## Use it

1. Add the plugin, then connect **Whisperr** under **Connectors** on the plugin's page and sign in with your Whisperr account. In Claude Code, run `/mcp` and sign in to the `whisperr` server.
2. Try these:
   - "Send Whisperr to https://meet.google.com/abc-defg-hij, it's in Japanese and English."
   - "Has the bot been let in yet?"
   - "Recap my last meeting with action items."
   - "What did we decide about the launch date in this week's meetings?"

Sending a bot needs a Whisperr subscription, which runs one bot at a time. See [whisperr.co](https://whisperr.co/features/meeting-bot/).

## Data

The plugin itself stores nothing, runs no code on your computer, and has no settings. Its skills are instructions for Claude.

The connector sends the data below to Whisperr's MCP server at `prod-whisperr-mcp.fly.dev`. That server acts as you against your Whisperr account and holds no credentials of its own.

- **When you send a bot:** the meeting link, the languages, and whether to save the transcript.
- **When you check or stop a bot:** the bot and conversation ids.
- **What comes back to Claude:** bot status, transcript text, translations, and conversation titles and dates.

The bot joins your meeting as a visible participant named "Whisperr Bot", and the meeting host can admit or remove it like any guest. You are responsible for telling participants and getting any consent your meeting needs before transcribing it.

Transcripts are stored in your Whisperr account, as described in Whisperr's [privacy policy](https://whisperr.co/privacy-policy/). Claude can't delete or edit your conversations through this plugin.

## Support

Get help at [whisperr.co/support](https://whisperr.co/support/). Terms of service are at [whisperr.co/terms-of-service](https://whisperr.co/terms-of-service/).
