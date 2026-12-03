# Log

> 直近 7 日分のみ。全件 compact 履歴は [log.txt](log.txt)、それより古い entry の詳細は `git log -- wiki/log.md` で参照。
> 更新は `python3 scripts/refresh_logs.py` で log.txt と log.md を再生成する。

## [2026-12-04 03:05] lint | 2026-11-07 の file back 2件の log 見出しを filing-back に揃え log.txt を再生成

- 機械 lint: 壊れた wikilink 0・index 漏れ 0・frontmatter 不備 0。孤立 1（sources/wishlist）は index から張られた取得待ち一覧で、意図どおりとして残した
- 2026-11-07 の2件が `file back`（空白入り）の型で書かれていて、refresh_logs.py の見出し正規表現 `[a-z-]+` に読まれず log.txt に載っていなかった。この wiki の語彙 `filing-back` に揃えて refresh_logs.py を回し、log.txt に2件が入った（log.md は7日窓で 2026-10-08 の entry が落ちた。詳細は git log）
- 意味的 lint: 2026-11-07 の Open Questions 突合・食い違い監査の Updates（Augmented-Deliberation・Ken-Suzuki・Takahiro-Anno・plurality-book ほか）を見た。Diia/mRiik、Team Mirai の年、Ken-Suzuki の件数とも他頁に古い言い方は残っていない。Augmented-Deliberation 本文の「77% of the rate…」は Updates で訂正済みで、本文を残し Updates で足すこの wiki の流儀に合っている
- この entry は lint 型なので、次に refresh_logs.py を回すと log.md から落ちる（設計どおり）

## [2026-11-07 20:30] filing-back | Open Questions の現状突合（Codex gpt-6.1-sol、閉じる 1・現状更新 7・継続 44・人の判断待ち 1）


- grasp-nishio のセッションから、Codex に `## Open Questions` の各項目を一次ソース（git blame・Updates・log・参照先の repo）で突合させ、別の Codex セッションが全判定を敵対的に検証した。報告は raw/open-questions-triage-2026-11-07.md・raw/open-questions-verify-2026-11-07.md

## [2026-11-07 20:30] filing-back | ページをまたいだ食い違いの監査（Codex gpt-6.1-sol、閉じる 1・現状更新 7・継続 44・人の判断待ち 1、本物 9・古い方が残っている 5・判定できない 3）


- grasp-nishio のセッションから、Codex にページ間の矛盾（数値・日付・決定・名前・状態）を探させ一次ソースでどちらが現状かを確かめさせ、別の Codex セッションが全件を敵対的に検証した。報告は raw/consistency-audit-2026-11-07.md・raw/consistency-verify-2026-11-07.md
