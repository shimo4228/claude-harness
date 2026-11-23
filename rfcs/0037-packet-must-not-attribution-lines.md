---
state: accepted 2026-11-23
review-when: Claude Code の cloud session が、packet の指示が無くても commit と PR 本文に attribution 行を付けなくなったと確かめられたとき
---
## Summary

task-triage の kickoff packet の雛形（`skills/task-triage/references/packet-template.md`）の `## Must-not` に、「commit message と PR 本文に attribution 行（`Co-Authored-By:`・`Generated with …` の類）を書かない」を 1 行足す。受入条件: 雛形の Must-not 節にその 1 行があり、`.claude/verify.sh` が通る。

## Motivation

2026-11-02 の harness-stocktake の cloud build（PR #4）は、3 commit すべてに attribution 行を付けた。著者の harness は attribution 行を付けない運用だが、build は packet が契約の全部で（雛形の冒頭「この packet が契約の全部で、外側に規約は無い」）、cloud session は `~/.claude` を読まない。だから packet に書いていないことは build に届かない。2026-11-23 時点で雛形に attribution の語は無い（`grep -i attribution` 0 件）。

この修正は 2026-11-02 の handoff（`.notes/` の非公開ファイル）に後回しの項目として残っていたが、handoff は台帳ではないので、誰も拾わなかった。triage 2026-11-22 の棚卸しで見つけ、著者の digest 承認で起票した。

## Reference-level explanation

- 置き場は `## Must-not` の、push・merge の行の近く。cloud 付録の「（Must-not に足す）」は PR の扱いだけを書いているので、本体の Must-not に置けば local の Agent build にも cloud build にも効く
- skill の diff なので、無人 cycle では dispatch まではしてよいが、merge の前に著者の OK を取る（rule `boundary.md`）

## Rationale and alternatives

- **何もしない**: cloud session の system 側が attribution を止めるようになった可能性はあるが、確かめていない。止まっていれば review-when で外せばよい

## Status

**2026-11-23 accepted** — triage digest 2026-11-22（t-01）の承認で起票した。

## Next action

次の triage cycle で、1 行修正の Agent build を dispatch する。merge は著者の OK を取ってから。
