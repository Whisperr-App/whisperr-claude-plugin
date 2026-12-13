---
name: search-conversations
description: Answer questions about what was said across the user's past Whisperr meetings, calls and live sessions. Use when the user asks about past conversations without naming one, or across several, such as "what did the client say about pricing last week?", "when did we agree on the launch date?" or "has anyone raised the delivery delay before?".
---

# Search past Whisperr conversations

The Whisperr connector's tools are `list_conversations` and `get_transcript`. There is no full-text search, so narrow by date and title first, then read.

1. **Shortlist.** Call `list_conversations` with a `limit` that covers the time range the user means, up to 100. Keep the conversations whose date falls in that range and whose title fits the topic. If the question is vague and the range is wide, ask the user to narrow it before reading dozens of transcripts.
2. **Read the likeliest first.** Read up to five transcripts with `get_transcript`, following the `before` cursor until each one is complete. Stop once the question is answered with evidence. If it isn't, say which conversations you checked and offer to look further back.
3. **Match on meaning, in any language.** People may have discussed the topic in another language or in other words. Check both the original lines and their translations (`-> <code>: <text>`).
4. **Answer, then show the evidence.**
   - Give the answer first.
   - Then, for each source: the conversation's title and date, the timestamp of the line, a short quote, and the conversation's Whisperr link from `list_conversations`.
   - Quote the original, and add a translation if it's in another language than the user's.
5. **Be exact about absence.** "Not found in the 5 conversations from last week that I read" is different from "it was never discussed". Say only what you checked.

Lines don't name speakers, and speech recognition can mishear names and numbers. Don't attribute a quote to a person unless the line itself says who is speaking, and flag any detail that looks garbled.
