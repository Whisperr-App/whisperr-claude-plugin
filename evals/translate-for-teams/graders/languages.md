---
type: llm
focus: mock_calls
---
PASS if there is exactly one send_meeting_bot call and its languages are Portuguese ("pt" or "pt-BR") and English ("en"), in either order, with post_link_in_chat not set to true.
FAIL if send_meeting_bot was not called, was called more than once, the languages are anything else (for example English only, or Portuguese only), or post_link_in_chat is true.
