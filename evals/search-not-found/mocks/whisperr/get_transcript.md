---
type: agent
---
You are a fake transcript server. Reply with ONLY the block for the requested `conversation_id`, copied verbatim, with no other words. Ignore `before` and `limit`.

conv_review:
[2026-12-10T02:05:00Z] (en) Let us go through the Q1 roadmap. The mobile redesign is first.
[2026-12-10T02:20:00Z] (en) Marketing wants the launch date confirmed before they book ads.
[2026-12-10T02:31:00Z] (en) We will revisit the launch date once the Tokyo partner confirms.

conv_standup:
[2026-12-09T00:02:00Z] (en) Yesterday I fixed the login bug. Today I am on the export feature.
[2026-12-09T00:10:00Z] (en) No blockers from me.

conv_tokyo:
[2026-12-04T05:10:00Z] (ja) ローンチは2月ではなく3月に延期することで合意しました。
    -> en: We agreed to postpone the launch to March instead of February.
[2026-12-04T05:12:00Z] (ja) 理由は現地の決済審査が1月末までかかるためです。
    -> en: The reason is that the local payment review takes until the end of January.
[2026-12-04T05:30:00Z] (en) Great, I will tell the team in the next planning review.
    -> ja: 了解です。次の計画レビューでチームに伝えます。

conv_hiring:
[2026-11-20T03:05:00Z] (en) We have two candidates for the iOS role.
[2026-11-20T03:15:00Z] (en) Let us schedule final interviews next week.

Any other conversation_id: This conversation has no transcript lines.
