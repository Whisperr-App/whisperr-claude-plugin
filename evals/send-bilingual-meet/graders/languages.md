---
type: llm
focus: mock_calls
---
PASS if there is exactly one send_meeting_bot call, its meeting_url is https://meet.google.com/abc-defg-hij, its languages are Japanese ("ja") and English ("en") in either order, and save_transcript is not false.
FAIL if send_meeting_bot was not called, was called more than once, or the languages are anything else.
