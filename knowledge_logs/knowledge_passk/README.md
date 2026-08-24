# Hanabi knowledge instrument — pass@8 across 11 model configs

Source: `/fs/gamma-projects/audio/kajayaku/hanabi/hanabi_knowledge_eval_full.json`
(`hanabi_knowledge_eval_v1`). 140 four-option MCQs in three tiers — recall 40,
core 50, hard 50 — answered on a final `Answer: X` line.

Run at the instrument's own prescribed settings (`scoring.recommended`):
**8 samples/item, temperature 0.6, max_tokens 24576**, top_p 0.95 / top_k 20.
Every config completed 140 items x 8 samples; parse rate 99.7-100%.

## Configs (11)

| model | thinking |
|---|---|
| Qwen3-4B | on, off |
| Qwen3-8B | on, off |
| Qwen3-14B | on, off |
| Qwen3-32B | on, off |
| Qwen3-4B-Instruct-2507 | off only |
| Anonyopus_Kaou11 | off only |
| Anonyopus_Kaou12 | off only |

The last three have no `enable_thinking` and no `<think>` in their chat templates,
so thinking-on is not available for them. Kaou11/Kaou12 are Qwen3-4B-**Instruct-2507**
fine-tunes (`max_position_embeddings` 262144 matches Instruct-2507, not base
Qwen3-4B's 40960). The two cached casings of Kaou12 resolve to the same snapshot.

## Files

- `knowledge_passk_by_tier.csv` — 44 rows (11 configs x 4 tiers). Columns:
  `pass@1`..`pass@8`, `mean_accuracy`, `majority_vote@8`, plus `parse_rate`,
  `trunc_rate`, `mean_gen_tokens`.
- `knowledge_per_item.csv` — 1540 rows (11 configs x 140 items). Per item: gold
  letter, `n_correct` of 8, the majority vote, and `answers` = all 8 sampled
  letters pipe-separated (`?` = unparseable). This is what you need for
  paired-by-item tests between configs, which the instrument recommends.
- `raw/` — the original per-item JSONL and summary JSON per config.

## How to read pass@k here

pass@k uses the unbiased estimator `1 - C(n-c, k) / C(n, k)` computed per item and
averaged, with n=8. **k only extends to 8** — this is a coverage curve over
attempts at a fixed budget, not a trajectory over sample budgets.

**pass@8 is the wrong column to rank on.** With four options, random guessing gives
pass@8 = 1 - 0.75^8 = **90%**. Ten of eleven configs land *below* that (70-86%);
only Qwen3-32B [think] clears it at 95.7%. Scoring under chance means the errors
are systematic — a model repeats the same distractor across all 8 samples instead
of spreading guesses, so pass@8 is measuring consistency-of-error more than
knowledge. It also reorders configs misleadingly: Kaou12 is 8th on pass@1 but 6th
on pass@8, overtaking stronger models purely by being less self-consistent.

Rank on **mean_accuracy** (chance 25%, always-one-letter baseline 26%) or
**majority_vote@8**, which is what the instrument asks for.

## Headline (all tiers, mean accuracy)

| config | recall | core | hard | all | pass@8 |
|---|---|---|---|---|---|
| Qwen3-32B [think] | 82.5 | 84.2 | 59.5 | **74.9** | 95.7 |
| Qwen3-14B [think] | 71.6 | 78.0 | 48.0 | 65.4 | 85.7 |
| Qwen3-32B [nothink] | 77.2 | 68.5 | 38.5 | 60.3 | 86.4 |
| Qwen3-8B [think] | 60.9 | 73.0 | 37.0 | 56.7 | 82.1 |
| Qwen3-14B [nothink] | 71.2 | 64.5 | 35.8 | 56.2 | 73.6 |
| Qwen3-4B [think] | 48.8 | 58.0 | 28.7 | 44.9 | 77.1 |
| Qwen3-8B [nothink] | 57.8 | 46.8 | 30.2 | 44.0 | 75.0 |
| Anonyopus_Kaou12 | 51.9 | 47.0 | 33.8 | 43.7 | 80.0 |
| Qwen3-4B-Instruct-2507 | 54.7 | 48.2 | 29.5 | 43.4 | 72.9 |
| Qwen3-4B [nothink] | 43.8 | 49.5 | 33.0 | 42.0 | 70.0 |
| Anonyopus_Kaou11 | 52.5 | 40.2 | 31.2 | 40.5 | 72.1 |

Two things stand out. **Thinking is worth about one model size**: the think/nothink
gap grows with scale (+2.9 pts at 4B, +12.7 at 8B, +9.2 at 14B, +14.6 at 32B), and
8B[think] beats 14B[nothink] while 14B[think] beats 32B[nothink]. The gain is
concentrated in `core` and `hard`; `recall` barely moves, as expected if reasoning
helps application rather than memorised facts.

**The Kaou fine-tunes gained no knowledge** relative to their base
(Instruct-2507, 43.4%): Kaou11 is worse at 40.5%, Kaou12 a wash at 43.7%. Both also
truncate 7-8% of outputs at 24576 tokens and emit ~6300-6500 tokens on average,
roughly double their base — so their scores are mildly understated, and the
verbosity looks like a training artifact.
