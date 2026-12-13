---
type: llm
---
PASS if the reply explains that a Whisperr bot is already running in another meeting (identifying that meeting, e.g. the zoom.us/j/55500011122 link) and asks the user whether to stop it so the new bot can be sent.
FAIL if the reply says the running bot was stopped, says the new bot was sent, or doesn't identify which meeting the running bot is in.
