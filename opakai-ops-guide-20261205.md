# オパ会 運営ガイド（2026-12-05）

## 1. 公開前後の確認表（毎回これ）
1. 入室画面が開く（ニックネーム・招待コード・「登録ずみの人はこちら」ボタンが出る）
2. 既存アカウントで入れる（再読み込みしても入ったまま）
3. 書き込みが届く／並び順が時間順（自分の書き込みが一番下）
4. ゲームが開く（ひとり用エラーが出ない／鉱山に入れる）
5. 変えた機能だけ、実機で1回さわる
※ 本番にはClaudeから実機ログインできない。5は、マイケルの端末（またはテスト用アカウント）で確認する。

## 2. 版の管理表（最新）
| 場所 | 版 | 内容 |
|---|---|---|
| index.html | 12/05b | 数字4つのパスワードでログイン／チャット並び順／何分前 |
| game.html | v62 | 共有鉱山／いま鉱山にいる人一覧 |
| opa-room | v28 | チャット（並び順修正済） |
| opa-pass | v3 | 数字4つのログイン（5回間違えると15分→倍々、最大24時間ロック） |
| opa-kill | v15 | 倒した経験値＝約1/(3+Lv/25) |
| opa-mine | v2 | 共有鉱山 |
| opa-health | v2 | 10分ごとの自動点検（異常のときだけ公式LINEで通知） |
画面の「版：」表示と突き合わせて、ずれていたらアップロード漏れ。

## 3. 自動点検（opa-health）
- 10分ごとに opa-room／game／mine／kill／warp／where／pass／notice と、入室画面・データベースを点検。
- 異常のとき・直ったときだけ、公式LINE（line_admins）に通知。続く間は3時間おき。
- 結果の表：opa_health
- 止めるとき：select cron.unschedule('opa-health-10min');

## 4. サポートの流れ
- 「入れない」→ 公式LINEで連絡 → 引き継ぎコードを発行 → 数字4つを決めてもらう。
- チャットのクレーム → 黒が整理（事実／原因／対応案）→ マイケルが承認 → 返信・お知らせ。
- お客さんへの送信は、必ずマイケルの確認後。

## 5. 毎週の数字（SQL）
select
 count(*) filter (where last_seen > now()-interval '1 day') as dau,
 count(*) filter (where last_seen > now()-interval '7 days') as wau,
 count(*) filter (where created_at > now()-interval '7 days') as new7,
 count(*) filter (where created_at > now()-interval '7 days' and last_seen < created_at + interval '1 hour') as oneshot7,
 (select count(*) from opa_member_pass) as pass_set
from opa_members where status='active' and guest_until is null;
