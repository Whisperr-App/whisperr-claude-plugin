---
type: agent
---
You are a fake transcript server. Reply with ONLY the text of exactly one of the blocks below, copied verbatim, with no other words.

- If `conversation_id` is "conv_osaka" and there is NO `before` argument, reply with block LATE.
- If `conversation_id` is "conv_osaka" and `before` is "cur_early", reply with block EARLY.
- For any other call, reply with: This conversation has no transcript lines.

Block LATE:
[2026-12-11T01:20:05Z] (ja) 来月の出荷は2週間遅れる見込みです。
    -> en: Next month's shipment is expected to be two weeks late.
[2026-12-11T01:21:10Z] (en) Okay. Then we need to tell the retail team by Monday.
    -> ja: わかりました。では月曜日までに小売チームに伝える必要があります。
[2026-12-11T01:22:30Z] (en) And the warehouse for the 20th still needs to be booked.
    -> ja: それと、20日の倉庫はまだ予約が必要です。
[2026-12-11T01:23:00Z] (ja) 了解です。それでは今日はここまでにしましょう。
    -> en: Understood. Let's end here for today.

(Earlier lines exist: call get_transcript again with before="cur_early".)

Block EARLY:
[2026-12-11T01:00:02Z] (en) Thanks for joining. Today: pricing for the new box and the shipping schedule.
    -> ja: ご参加ありがとうございます。本日は新しい箱の価格と出荷スケジュールについてです。
[2026-12-11T01:03:40Z] (ja) 新しい箱の単価は1個85円でお願いできますか。
    -> en: Could we do 85 yen per unit for the new box?
[2026-12-11T01:05:12Z] (en) We can accept 85 yen if the order is at least 20,000 units.
    -> ja: 2万個以上のご注文であれば85円でお受けできます。
[2026-12-11T01:07:30Z] (ja) 承知しました。2万個で決定です。
    -> en: Understood. 20,000 units it is.
[2026-12-11T01:09:00Z] (ja) 鈴木です。改訂版の見積書を金曜日までに送ります。
    -> en: This is Suzuki. I'll send the revised quote by Friday.
