---
state: blocked 2026-10-25
review-when: 振り分けが終わったとき。または ADR-0085 の 2026-10-11 の計測で plan の記録層そのものが見直されたとき
---
## Summary

global の legacy 置き場 `~/.claude/plans/` にある過去の plan（2026-09-27 時点で 253 本）を、それぞれ作られた repo の plan 置き場へ振り分ける。公開 repo は `docs/plans/`、除外 repo（contemplative-agent は `.notes/plans`、zenn-content は `planning/plans`）は非公開の置き場へ。

## Motivation

ADR-0085 で新しい plan は repo の `docs/plans/` に残るようになったが、過去の plan は repo と切り離されたまま global に溜まっている。過去の ADR / RFC の多くは plan mode を通っていて、その原本（実装前の意図と検証手順）が辿れない。ADR-0009 のように既に消えた plan もあり、置き場が 1 か所で repo に属さない状態が続くほど失われる。

## Reference-level explanation

- **どの repo の plan か**: 253 本すべてについて、plan のファイル名を含む会話ログ（`~/.claude/projects/<cwd>/<session>.jsonl`）が見つかる（2026-09-27 実測）。会話ログのディレクトリ名がセッションの cwd を表すので、そこから repo を決める
- **公開 repo へ入れる plan は点検を通す**: legacy の plan は公開前提で書かれていない。秘密・第三者の本文・私的な戦略・`$HOME` 実値を点検し、出せないものは非公開の置き場に残すか除外する
- **ADR / RFC からのリンク**: 振り分けた plan が特定の ADR / RFC の原本なら、その ADR / RFC に日付付きの注記でリンクを足す（任意）

## Drawbacks

- ADR-0085 Decision 6（既存 255 本は移さない — 中身の点検なしに repo へ入れない）を開き直す。点検の手間がそのまま費用になる
- 点検をすり抜けた機微が公開される危険。公開は撤回できない
- worktree・`/private/tmp`・repo でない cwd で作られた plan は、振り分け先が一意に決まらない

## Rationale and alternatives

- **何もしない（ADR-0085 の既定）**: 過去の判断の原本が辿れないまま残る
- **全部を各 repo の非公開置き場へ**: 点検の手間は消えるが、公開の照合可能性は増えない。公開 repo に出すのは点検を通った分だけ、という中間案が本 RFC

## Unresolved questions

- 点検を人がやるか、エージェントの一次仕分け + 人の確認にするか
- 承認されなかった・放棄された plan をどう扱うか（ADR-0085 では commit しなくてよい）
- worktree 由来の plan を元の repo に寄せるか

## Status

**2026-09-27 draft** — 著者の起票指示。親は RFC-0027（指摘と Eval の照合可能な公開）。着手時に ADR-0085 Decision 6 へ日付付き注記が要る。

**2026-09-27 対応表** — 255 本すべてが会話ログと一致（未一致 0）。セッション cwd の git toplevel（worktree は common dir の親）で数えると:
~/.claude 74 / contemplative-agent 76（消えた worktree 6 を含む）/ zenn-content 48 / authorship-strategy 10 / agent-knowledge-cycle 10 / daily-research 8 / aeon-shop 7（worktree 1 を含む）/ shimo4228 4 / attention-not-self 3 / agent-attribution-practice 2 / edge-frontier 2 / claude-harness・zafu-ios・lab-charter 各 1 / repo でない cwd 6（~/MyAI_Lab 3・Obsidian Vault・~/.config/moltbook・~/.claude-ralph）。
複数 repo のセッションから参照された plan が 24 本あり、最多参照の cwd を採った（要確認）。
非公開置き場へ行く除外 repo（contemplative-agent・zenn-content）が 124 本で全体の約半分 — 点検が要るのは残り約 125 本。

**2026-09-27 移設** — plan: [tranquil-hugging-bear](../docs/plans/tranquil-hugging-bear.md)。点検 238 本（PUBLIC 170 / FIX 28 / WRONG_REPO 25 / PENDING_ARTICLE 7 / PRIVATE 8）の後、237 本を 17 repo の `docs/plans/` と非公開置き場へ移して repo ごとに commit した。CA と zenn-content も点検で分ける形にした（ADR-0085 注記）。legacy に残したのは 16 本（repo でない cwd・端末設定・deep-research 結果・非公開判定）。legacy の元ファイルは消していない。公開 repo への push と harness-sync は著者の GO 待ち。

**2026-09-28 blocked** — triage で照合: 公開 repo の push と harness-sync は済んでいた（claude-harness `401796e`、他の公開 repo は origin/main と一致）。残りは 2 件。akc-cycle の plan commit（`570e788`）は build ブランチに載ったまま未 push で、repo がプラグイン申請中のため申請が終わるまで触らない（main への cherry-pick を試みて著者の指示で取りやめ、push 前に復元済み）。zenn の `planning/plans` の 11 本は記事公開待ち。

再開条件: akc-cycle のプラグイン申請が終わる（著者が告げる）、または zenn の該当記事が公開される
照合先:   著者への確認（申請の状態は repo から機械で読めない）と zenn-content の `published: true` の記事
成立時:   accepted（akc-cycle は `570e788` を main へ cherry-pick して push、zenn は該当 plan を `docs/plans/` へ移す）

triage 2026-10-11: 著者からの申請終了の告知なし。zenn の該当 11 本は今 cycle では未照合（著者確認と同時に見る）。未成立。

triage 2026-10-18: 再開条件の akc-cycle 側が成立 — 著者が 2026-10-06 に「プラグイン化済んだから同期していいよ」と凍結を解いた（同日の session の記録）。`570e788` は branch `claude/akc-plugin-submission-status-2cvvz2` にだけあり、origin/main に未到達（`git merge-base --is-ancestor` で確認）。成立時に従い accepted。akc-cycle は公開 repo なので、cherry-pick と push は著者の OK 待ち（ローカル main には別作業の未 push commit `63b1c56` が 1 本載っており、push するとそれも出る）。zenn 側（`planning/plans` 12 本）は未照合のまま。

triage 2026-10-18（続き）: akc-cycle 側は完了 — 著者の OK（「もう申請終わったから PUSH していいよ」）で `570e788` を main へ cherry-pick して push した（akc-cycle `7bf7741`、同時に `63b1c56` も公開）。残りは zenn 側だけなので blocked に戻す。

再開条件: zenn の該当記事が公開される
照合先:   zenn-content の `planning/plans` の 12 本と、`published: true` の記事
成立時:   accepted（該当 plan を `docs/plans/` へ移す）

triage 2026-10-25: 再開条件が 1 本について成立 — zenn-content の `articles/claude-code-eval-concepts.md`（「Evalとレビューの違い、わかりますか？」）が 2026-10-12 に `published: true`（`fe1bb01`）。対応する plan は `planning/plans/quizzical-herding-squid.md`（「eval とレビューの分かれ目」）。成立時に従い accepted。zenn-content は公開 repo なので、`docs/plans/` への移設と push は著者の OK 待ち。残り 11 本は未成立のまま。うち 3 本（`scalable-mixing-backus` → `jev-vs-opus-skill-selection` 2026-09-21 公開、`title-emoji-atomic-hennessy` → `domain-knowledge-travelers-vocabulary` 2026-09-13 公開、`myai-lab-contem-graceful-moth` と重複の `users-…-graceful-moth` → 関連既刊の `small-llm-by-choice` は 2026-07-12 公開）は記事が 2026-09-27 の点検より前に公開済みで、記事待ち以外の理由で残った可能性がある（点検の判定は未照合）。

triage 2026-10-25（続き）: 著者の OK で `quizzical-herding-squid.md` を zenn-content の `docs/plans/` へ移して push した（zenn-content `22e9491`、`verify-public-detail.sh --llm` clean、term list は無し）。記事待ち以外の理由で残った可能性を挙げた 3 本は点検の上で移さない — `title-emoji-atomic-hennessy` は本文に著者の身元に触れる記述があり非公開が妥当、`scalable-mixing-backus` と `myai-lab-contem-graceful-moth`（重複の `users-…` 版と本文同一）は 2026-09-27 の判定表が見つからず、非公開のまま残す。残る 11 本の状態は記事待ち / 非公開が混ざるので blocked に戻す。

再開条件: zenn の該当記事が公開される（`cozy-pondering-hartmanis` → `log-readers-census`、`piped-conjuring-sunset` → `herdr-zed-review-surface`、`claude-code-claude-crystalline-pizza` → `embodiment-ai-feedback-loop` ほか）
照合先:   zenn-content の `articles/<slug>.md` の `published: true`
成立時:   accepted（該当 plan を `docs/plans/` へ移す）

triage 2026-11-08: 名指しの 3 本（`log-readers-census`・`herdr-zed-review-surface`・`embodiment-ai-feedback-loop`）は zenn-content の `articles/` にファイルが無い。2026-10-25 以降の公開は `harness-stocktake-after-doctor`（8e0dc1d、2026-11-02）だけで、`planning/plans` の 11 本に対応する plan は無い（grep）。未成立。

triage 2026-11-15: 名指しの 3 本（`log-readers-census`・`herdr-zed-review-surface`・`embodiment-ai-feedback-loop`）は zenn-content の `articles/` にまだファイルが無い。2026-11-07 以降に `articles/` へ足された記事は 0 本（`git log --diff-filter=A`）で、`planning/plans` は 11 本のまま。未成立。

triage 2026-11-22: 原稿の repo は 2026-11-15 に zenn-content から writing へ改名された（`~/MyAI_Lab/writing`、83bf489）。照合先はそこで見た。名指しの 3 本（`log-readers-census`・`herdr-zed-review-surface`・`embodiment-ai-feedback-loop`）は `articles/` にまだファイルが無く、2026-11-14 以降に `articles/` へ足された記事は 0 本（`git log --diff-filter=A`）、`planning/plans` は 11 本のまま。未成立。照合先の path を writing に書き直す案を digest の記帳に出した。

**2026-11-23 照合先の書き直し** — triage digest 2026-11-22（t-03）の承認。原稿の repo が 2026-11-15 に zenn-content から writing へ改名されたので（83bf489）、照合先の path と repo 名だけを直す。条件の中身は変えない。

再開条件: writing の該当記事が公開される（`cozy-pondering-hartmanis` → `log-readers-census`、`piped-conjuring-sunset` → `herdr-zed-review-surface`、`claude-code-claude-crystalline-pizza` → `embodiment-ai-feedback-loop` ほか）
照合先:   `~/MyAI_Lab/writing` の `articles/<slug>.md` の `published: true`（plan は同 repo の `planning/plans`）
成立時:   accepted（該当 plan を `docs/plans/` へ移す）

## Next action

上の再開条件のどちらかが成立したら、成立した側だけを片付ける。両方終わったら done。
