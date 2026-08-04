# Runbook: 60 Minutes

Surfaces: **App** (Streamlit), **NB** (`workshop.ipynb`), **FI** (Future AGI), **QUI** (Qdrant Cloud Web UI). Times are ceilings.

## Run Of Show

| Time | Beat | Owner | Surface | Must land |
|---|---|---|---|---|
| 0:00-0:05 | Intro + one correct question | Dylan | App | Correct cited answer, retrieval panel visible |
| 0:05-0:10 | Cold open: "Does Steel resist Ghost and Dark?" | Dylan | App | Wrong answer; stale `typechart-steel-gen5` fills the agent's top-5; current gen6 visible below the panel cutoff |
| 0:10-0:14 | Trace + judge calibration | Rishav | FI | Cold-open trace on screen; custom judge marks it wrong |
| 0:14-0:19 | Decay curve | Dylan | NB §1 | recall@5 falls 0.67 → 0.39 as the dex grows |
| 0:19-0:28 | Fix #1: dedup | Dylan → Rishav | NB §2 → QUI → FI | duplicate rate 0.67 → 0.00; 22.9k → 8.4k points |
| 0:28-0:35 | Fix #2: embedding migration | Dylan → Rishav | NB §3 → FI | MiniLM vs bge A/B: recall 0.64 → 1.00 |
| 0:35-0:43 | Fix #3: hybrid + rerank | Dylan → Rishav | NB §4 → App → FI | recall 0.78 → 0.89; NDCG 0.61 → 0.77 |
| 0:43-0:48 | Cold-open close: `is_current` filter | Dylan | NB §5 → App | corrected answer; metadata fixes staleness |
| 0:48-0:51 | Multi-hop trace | Rishav | NB §6 → FI | two retriever spans from one compound question |
| 0:51-0:57 | Experiments view | Rishav | FI | before/after scoreboard across the fixes |
| 0:57-1:00 | Close + Q&A buffer | both | n/a | measure → locate layer → fix → re-measure |

If running late: shorten the 0:51 recap, compress fix #2 to flip → score → commit, then skip the second Web UI look after dedup. Keep the multi-hop trace and cold-open close.

## Expected Numbers

Verified 2026-07-21 on the full-dex corpus. If a live number is wildly off, use the backup notebook output.

| Check | Expected |
|---|---|
| Decay curve | recall@5 0.67 → 0.45 → 0.39; dup-rate@5 0.44 → 0.51 → 0.52 |
| Corpus sizes | Gen 1: 1,314 pts; Gen 1-4: 8,351 pts; full: 22,946 pts |
| Fix #1 | duplicate rate 0.67 → 0.00; `pokemon_webinar` 22,946 → 8,416; `pokemon_viz` 240 → 95 |
| Fix #1 demo query (Gengar) | duplicate rate@5 0.80 → 0.00 (all five slots are `gengar-gen1-types` copies) |
| Fix #2 | n=14; MiniLM recall@5 0.64 → bge 1.00 |
| Fix #3 | n=18; recall 0.78 → 0.89; NDCG@5 0.61 → 0.77; MRR 0.55 → 0.73 |
| Fix #3 attribution | pool at rank 20 holds the gold doc for 0.94 of queries; fusion-only top-5 drops to 0.72 (below pure dense 0.78); the ColBERT rerank delivers the win |
| Fix #3 wobble | hybrid recall can print 0.89 or 0.94 (one gold doc flips rank 5↔7 on RRF ties); both are a clear win — don't restart the cell chasing the exact number |
| Cold open | stale Gen 5 chart wins until the `is_current` filter; Gen 6 wins after. Baseline panel on the steel search: 8 stale copies, current gen6 at rank 9 below the cutoff |
| Steel answer by stage | baseline: "Yes" (wrong) → dedup: hedges ("depends on the generation" — both charts now in top-5) → bge: "Yes" (wrong) → hybrid: hedges → filter: "No" (right). The judge fails the hedges by design; only the filter row goes green |
| Searches per question | 2.00 → 1.59 → 1.19 → 1.14 → 1.16 across the five stages (16 → 9 → 4 → 3 → 3 questions need 2+ searches). The baseline agent papers over bad retrieval by re-searching; traces show the hidden cost |
| Answer correctness by stage | 0.68 → 0.81 → 0.95 → 0.92 → 0.95 (fails 12 → 7 → 2 → 2 → 2). The 0.92/0.95 come from the judge-only pass (`data/judge-iter4/5.jsonl`, n=37 each); the canonical re-run fills the pending iter4/iter5 trace columns and re-confirms them |

App demo queries, with what actually changes on screen (verified 2026-07-21):

- Fix #1: `Tell me the Pokedex entry for Gengar` — before: top-5 is five copies of one doc; after: five distinct documents. Answer visibly richer.
- Fix #2: `the electric mouse Pokemon that stores electricity in the pouches on its cheeks` — ANSWER FLIPS: before, MiniLM's top-5 is all lookalikes and the agent names the wrong one (Pichu; re-verified with Haiku 2026-08-03); after, it says Pikachu.
- Fix #3: `A Pokemon that lives in dark caves and uses sound waves to navigate and hunt.` — no answer flip (several bats genuinely match); the tell is the panel filling with echolocation bats and the scored A/B.
- Cold-open close: `Does the Steel type resist Ghost and Dark attacks?` — answer flip: wrong "yes" → correct "no".
- Multi-hop: `What does Drowzee eat, and is that Pokemon weak to Bug-type attacks?`

Worth saying out loud at fix #2: the grounding prompt forbids the agent from guessing a name and searching to confirm it. Even so, the agent masks retrieval rot by *re-searching with new wordings* — at baseline it averages 2.0 searches per question and still gets many answers right. The answer stays right while retrieval decays; only traces show the cost. By the end the agent runs 42% fewer retrieval loops. Say "fewer retrieval loops", not milliseconds or dollars — we measured search counts, not wall-clock latency or tokens per stage.

## Pre-Show Checklist

1. Restore if needed: `uv run python snapshot.py restore`. Rebuild with `ingest.py` + `prep.py` only if the corpus or golden set changed.
2. Confirm `cat data/.retrieval_state.json` prints `{"mode": "minilm", "current_only": false}` (a missing file means the same default).
3. Run `uv run python verify_arc.py --baseline-only`; expected flaws stay red.
4. Confirm collections: `pokemon_webinar` = 22,946 points, `pokemon_viz` = 240 points.
5. Start the app, let models warm, ask one throwaway question, confirm the badge reads `minilm`, then restart for clean history.
6. Restart notebook kernel and run only the setup cell. Keep the executed backup notebook open.
7. FI: logged in; the five stage projects (`pokedex-webinar`, `…-fix1-dedup`, `…-fix2-bge`, `…-fix3-hybrid`, `…-fix4-filter`) bookmarked; Experiments view ready. Ad-hoc app/notebook traffic lands in `pokedex-rag`. QUI: `pokemon_viz` Visualize tab ready with `{"limit": 1000}`.
8. Screen: App + notebook on shared display; FI ready to swap in; bookmarks hidden; 125% zoom; notifications off.

## Fallbacks

- Notebook cell fails: switch to the executed backup tab and narrate from output.
- Cold open answers correctly: show that stale retrieval still won; call it a generator lucky break and continue.
- Qdrant Cloud or Anthropic hiccup: use the backup notebook numbers and the three prepared screenshots: wrong cold open, duplicate-crowded panel, corrected answer.
- FI score behaves oddly: Rishav uses the notebook's local gold-label number and reconciles later.
- Multi-hop collapses to one retrieval: use the bookmarked rehearsal trace; do not retry live.

## Rehearsal Gates

- Run `verify_arc.py` before the dry run. It is destructive; restore afterward.
- Save the successful executed notebook as the backup.
- Bookmark a rehearsal trace where the Drowzee question produces two-plus retriever spans.
- Check `pokemon_viz` in Qdrant Cloud: duplicate clusters should be visible before dedup and thinner after.
- Confirm Future AGI dashboard reads with Rishav. SDK measurements so far: `groundedness` can stay green through retrieval failures, `context_relevance` dips but does not collapse, and `chunk_utilization` measures answer use of context rather than duplication.
- Recapture the notebook's seven referenced screenshots on the current FI account (the committed ones show the old account's runs, and two beats changed): `iter1-baseline-traces` = baseline traces with multi-hop searches and the wrong Steel answer (no refusals — Haiku answers everything); `iter2-steel-trace-wrong` = the post-dedup Steel HEDGE trace, grounded in both charts; `iter2-steel-row-all-green` = that trace's eval row, trace metrics passing (attribution may trip on the citation) with the judge red; `iter2-cheekpouch-lookalikes` = the Pichu answer with no Pikachu doc in context; `iter3-cheekpouch-pikachu-first`; `iter4-steel-judge-red` / `iter5-steel-judge-green` = the answer-correctness judge rows. `iter4-multihop-trace-tree` = the Drowzee multi-hop trace. `iter3-spikyball-tool-span`, `iter4-cheekpouch-stitched-answer`, and `iter4-cheekpouch-hallucination-flag` are no longer referenced — delete them.
- Capture a before/after pair of the `pokemon_viz` point cloud into `images/` as the fallback for the Visualize beat — it is one of two purely visual moments and currently has no backup.
