# Inspiration & Origin

This file keeps the project-specific origin story and canonical pointers out of
`SKILL.md`, so the skill stays portable.

## Why this skill exists

`readme-writer` was built as the **human-surface counterpart** to
`llms-txt-writer`. A research program had optimized its AI/machine surfaces
(`llms.txt`, `llms-full.txt`, `graph.jsonld`) to a high degree while human
organic attention stayed near zero, and each repo's README felt "half-baked" —
neither a good human entrance nor a clean machine artifact.

The resolution was not a separate human landing page (redundant, and AI search
devalues redundancy) but treating the README as the **single canonical human +
search + AI-Overviews entrance**, with facts kept consistent across all surfaces
(diverging content is cloaking).

## Why structural lint + holistic review, not a scorer

An early design proposed a `geo_check.py`-style static analyzer for READMEs.
That was rejected: `geo_check`'s section-ratio metrics rest on empirical
LLM-citation research, but README "quality" (human hook, value proposition,
narrative) is a semantic judgment with no equivalent deterministic base.

Grounded in:

- **AKC ADR-0008 "Code-LLM Layering"** — code owns structural determinism; LLM
  owns meaning; LLM scoring is justified only as input to a code-owned decision.
  https://github.com/shimo4228/agent-knowledge-cycle/blob/main/docs/decision-history/0008-code-and-llm-collaboration.md
- **signal-first / scaffold-dissolution** (AKC) — emit only what changes the
  next action; a quality score nothing consumes is scaffolding that constrains a
  high-capability model.

So the skill splits: a thin deterministic `readme_lint.py` for structural
hygiene, and a holistic LLM review (rubric-as-lens, never scored) for meaning.

### 2026-08-19: lint → evidence, review → judge loop

The structural lint was retired. In practice its four error checks duplicated
what markdownlint and each repo's link scan already enforce, and its five
warnings never touched the actual failure mode of a mature README — context
density (ADR references, sibling repos, coined terms, internal history piling up
commit after commit). It was replaced by `scripts/readme_evidence.py`, modeled on
the writing repo's `scripts/zenn_evidence.py`: a script that **counts and lists** but
never decides (no severity, no threshold, exit 0 regardless of content). The
verdict moved to a fresh-context judge agent (`readme-judge`) inside a revision loop capped at two rounds, with
a binding final judgment on the frozen candidate and the author's read-through as
the top gate. The Code-LLM Layering rationale above still holds — code owns
counting, LLM owns meaning — only the code's output changed from "gate" to
"evidence for the judge".

Calibration carried over from the retired SKILL.md body: "LLMs read only the
README" is too strong. The precise claim is that README is the only surface a
*generic* paste-URL or search-grounding path can *reliably* assume; other paths
exist (search indexes that already chunked other files, link-following, GitHub
connectors / API exposing the file tree, pretraining). The conclusion is
strongest for anonymous live-web grounding and direct landing fetch. Routed
coding agents (Claude Code / Cursor) do read llms.txt on demand, so llms.txt
remains useful as an agentic-channel backstop — but it is not the entrance for
AI search.

## 2026-06 extension: visual-first + the LLM-read floor

A follow-up investigation (three decorrelated evidence streams: external web
research, mining the author's own `authorship-strategy` research repo, and a
cross-model Codex review) reshaped the skill from "human surface only" to
"human surface that is also the reliably-assumable LLM grounding surface."

Load-bearing findings (external, citable — kept generic in `SKILL.md`):

- AI-search / citation crawlers do **not** meaningfully fetch `llms.txt`
  (Ahrefs 2026-05, 137,210 domains: ~97% of `llms.txt` files get zero requests;
  SE Ranking 2025: ~10% adoption; Google publicly declined to support it).
- On direct live fetch, `graph.jsonld` is treated as plain text by major engines
  (SearchVIU 2025-10 controlled test) — it is **not** a reliable citation
  substitute for facts stated in README prose.
- A human-only README can *degrade* an LLM's grasp vs. no context
  (ReadMe.LLM, arXiv:2504.09798, DeepSeek-R1 case) — justifying a machine-
  graspable floor.
- Text-ingestion paths (Claude `web_fetch`, GitMCP, ChatGPT's GitHub connector)
  pass README images **only** as author alt-text; pixels are never vision-read.
  → alt-text is a hard floor, and a raster diagram replacing prose deletes that
  information for an LLM. Mermaid is the dual-readable primitive.
- REFUTED en route (do not reintroduce): a "500–1500 word sweet spot" and
  "visual READMEs get more stars per GitHub's own research" — both traced to
  uncited single-source anecdotes / a fabricated attribution.

Author's own research line (personal provenance kept out of `SKILL.md`):

- `authorship-strategy` ADR-0019 "structural optimization vs content
  authenticity" — the body's one-line rule "optimize how the idea travels,
  never what the idea is" is this ADR's. Adding AI-legibility *structure* is
  legitimate at any intensity; bending prose to a retrieval reward function is
  prohibited. Citation/stars are explicitly not success metrics.
- ADR-0006 / ADR-0009 (dual-entry + asymmetric rebalance), ADR-0007
  (human-attention-not-a-metric), and the first-party probe `probe-baseline-
  2026-06` informed the floor design. Note: that repo's earlier bet that
  `graph.jsonld` backstops the grounding path is *not* verified by its own
  data, which is why the README floor is treated as load-bearing here.

Codex (cross-model) corrections folded in: claim calibrated to "the only
*reliably-assumable* surface" (not "only"); `llms.txt`/`graph` should derive
from a structured **manifest** (`CITATION.cff` / `.zenodo.json` / frontmatter),
never from README prose; the new lint checks are all **advisory (warning)** to
avoid corpus-wide false positives; and the dominant risk is letting "restructure,
not thin" turn every README into a disguised `llms-full.txt` — the floor is a
*small* non-negotiable core, everything above it is cut or relocated.

(Claude Design was evaluated and deliberately left out: it is a deck / prototype
/ landing-page tool whose exports do not embed in GitHub markdown, so it is
simply not part of the README-visual path — no anti-pattern note needed.)

## 2026-10 split: visible text for humans, the floor folded at the end

The 2026-06 design was right for its readers: at the time the README's audience
was mostly LLM search. By 2026-10 the author saw human readers increasing, and a
sentence-marking pilot on four of the author's own READMEs/articles showed the
cost — a reader abandoned one README.ja after 11 sentences ("cannot tell what it
does from the opening", information overload) and skipped a whole limits/data-sent
block in another. The author's model: a human README is like a catchphrase — say
what it does briefly, spend the rest removing friction. The floor stays (the
ReadMe.LLM point above still holds); it moves into a collapsed `<details>` at the end.

Evidence for folding (first-hand, 2026-10-08, one sample per condition; fixture
repo shimo4228/readme-fetch-canary, ≈26k-char README; record in
`evals/grounding-canary/PROTOCOL.md`): every assistant path that fetched the URL —
ChatGPT (GPT-6, Plus), Claude.ai (Opus 5.5, Max), Grok (X Premium), Qwen 3.7 Plus
(free), Gemini 3.6 Flash (free, enhanced thinking, normal chat) — read a token
inside `<details>` and a token at the README's tail. Grok said the README was
truncated on first fetch and fetched the rest itself. Gemini in temporary chat
without thinking and Perplexity free did not fetch at all; Perplexity saw only the
repo's About description in a search snippet. llms.txt was read by 4 of the 5
fetching paths — useful as a backstop, still not the load-bearing surface.

This supersedes the earlier rules "floor not only inside `<details>`" and "machine
pointers never in `<details>` (collapsed content is invisible to extractors)": the
user-triggered fetch paths measured here do read collapsed content. Index-time
crawler behavior on `<details>` remains unmeasured.

## External example galleries（参照系）

Curated collections to mine for **hook / visual / structure ideas** — especially
for profile READMEs (the special `username/username` repo), which are a README
subtype this skill covers:

- **awesome-github-profile-readme** — categorized gallery of profile READMEs
  (GitHub-Actions-powered, dynamic/realtime, minimalist, game/code modes) plus a
  tools section (stats cards, typing SVG, visitor counters).
  https://github.com/abhisheknaiidu/awesome-github-profile-readme

**Caveat when borrowing from these:** many showcased patterns conflict with this
skill's principles — dynamic stats widgets are volatile state rendered as raster
(invisible to text-only LLM extraction and often stale), visitor counters are
vanity badges, and GIF-heavy layouts carry load-bearing info in pixels. Treat
galleries as an *idea source for the human hook*, then re-express the idea with
the skill's primitives (Mermaid + text equivalent, functional badges, the
LLM-read floor). Added 2026-07-27 at the author's request after the hub-README
softening pass.

### Mermaid visual styling（図をポップにする正統経路）

Mermaid styling is the *legitimate* "make it pop" channel: colors/fonts live in
the diagram's **text source**, so visual polish costs nothing on the LLM side
(unlike raster). Canonical references:

- **Mermaid theming docs** — the five built-in themes (`default` / `neutral` /
  `dark` / `forest` / `base`) and per-diagram customization via the
  `%%{init: {'theme':'base','themeVariables':{...}}}%%` directive. Only `base`
  is customizable; only hex colors are recognized. Key variables:
  `primaryColor`, `primaryTextColor`, `lineColor`, `fontFamily`.
  https://mermaid.js.org/config/theming.html
- **`classDef` / `style` / `linkStyle`** (flowchart syntax docs) — reusable node
  classes via `classDef name fill:#...,stroke:#...` + `:::name`, for
  distinguishing node roles by color (e.g. source vs. claim vs. sink).
  https://mermaid.js.org/syntax/flowchart.html#styling-and-classes
- **Mermaid Live Editor** — iterate on layout/colors visually before committing.
  https://mermaid.live
- **GitHub Docs: Creating diagrams** — what GitHub's renderer supports.
  https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams

**GitHub caveat:** GitHub renders Mermaid theme-aware (follows the reader's
light/dark mode). Hard-forcing `base` + fixed hex colors makes the diagram
identical in both modes — check contrast against *both* backgrounds before
shipping, or stay with the adaptive default theme and use `classDef` sparingly
for role distinction only.

### Cover-art generation notes

The prompt-side lessons from the first worked example (2026-07-27, hub repo
`shimo4228/shimo4228`) are operational and live in `references/visual.md` → カバーアート（hero）.

### 2026-09-25: one judge instead of a panel

The three README reviewers were merged into readme-judge, which also gained a claims check
against the repo. The decision, its evidence and its expiry conditions are in harness ADR-0077.

Checklist provenance: first version 2026-08-19 from the CA README rebuild (187 commits of
accretion) and the article review checklist; K5 / K6 added 2026-08-20 after the author found the
CA README had no "why it exists" and the judge then caught the lead's promised "history" with
nowhere to land.

## Canonical context

- Author: shimo4228. Research-program hub aggregates several DOI-registered lines.
- Counterpart skills: `llms-txt-writer` (AI surface), `jsonld-knowledge-graph`
  (graph), `context-sync` (cross-surface fact consistency), `writing-ecosystem`
  (long-form human prose).
