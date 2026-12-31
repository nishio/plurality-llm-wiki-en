# Log

> 直近 7 日分のみ。全件 compact 履歴は [log.txt](log.txt)、それより古い entry の詳細は `git log -- wiki/log.md` で参照。
> 更新は `python3 scripts/refresh_logs.py` で log.txt と log.md を再生成する。

## [2026-12-31 15:03] lint | 頁末の Updates でだけ訂正されていた誤りを、5 ページの本文でも直した

- 2026-11-07 の監査の訂正は頁末に足され、本文は誤ったままだった。経緯は各頁の Updates に残っている
- 直した所: plurality-book（Tang の肩書き）、democracy-needs-civic-ai（会議の基調講演者に Weyl を挙げていた）、Immersive-Shared-Reality（Park of Aging は 5-1 の冒頭）、Cybernetics・Norbert-Wiener（本書には Wiener の専用の項がある）

## [2026-12-31 15:02] lint | AI-Anno の「77%」の説明を、11-07 の訂正に合わせて本文でも直した

- `Augmented-Deliberation` の本文に、訂正済みの誤り（人間 1 人の回答速度の 77%）が残っていた。原稿の脚注 AIAnno どおり「寄せられた質問の 77%」にした
- 本の引用を英語原稿（pluralitybook/plurality 5cca933）と機械で突き合わせた。一致 100、ずれ 31。ずれは、ほとんどが文中の省略・表記・リンクの差だった。本以外の出典の引用は照合していない

## [2026-12-25 03:10] lint | 本の引用として書かれていたが原稿に無い文と、人物・PR の事実の誤りを直した

- 見た範囲: 全 114 頁の引用文を、本の英語原稿（PDF 時点の tag と 2026-12 時点の HEAD）と機械で照合。本文は投票系・Plurality・Digital-Democracy・Policy などの概念ページの大半と、人物・組織のほぼ全部を読んだ。civic.ai と vitalik 系の出典の引用は、原文と照合していない
- 引用: [[Robin-Hanson]]・[[Futarchy]]・[[Charles-Dodgson]]・[[vTaiwan]]・[[Policy]]・[[Property-and-Contract]]・[[Adaptive-Administration]]・[[Commerce-and-Trust]]・[[Augmented-Deliberation]]・[[Takahiro-Anno]]・[[Audrey-Tang]] を原文に合わせるか、引用符を外した
- 事実: [[Sunflower-Movement]]・[[Audrey-Tang]] の Jaclyn Tsai と Tang の役の取り違え、[[Access]] の mRiik（Diia の後継ではなく、Diia に倣ったアプリ）、[[vTaiwan]] の事例（酒のネット販売は 2-2 章に無い）
- [[pluralitybook-upstream-2024-2026]]: PR #1055 の行数、#1056 の順と範囲、merge 日の説明を GitHub の記録に合わせ、2026-07 と 2026-09 の原稿の変更を足した
- 残したもの: 上流の 5-4 章は、2026-07-03 の Portals のリンク差し替え（f5010e1）で「cargo containers appeared in cities」の続きが消えている。[[wishlist]] の外部リンクに 404 がある
- 前回の点検は 2026-12-04。refresh_logs.py は lint の entry を落とすので、一覧の道具では「never」に見える

## [2026-12-25 00:06] filing-back | Liquid-Democracy の divicracy の説明を、同じ頁の脚注の引用に合わせた


- 「1 つの課題の中で複数の立場へ票を分ける」と読める文を、「票の委任に加えて、複数の政治課題へ票を分けられる」に直した。頁の Updates に引いてある脚注（splitting one's vote to multiple political issues）と食い違っていた
