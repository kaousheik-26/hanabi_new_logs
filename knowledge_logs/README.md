# Knowledge logs

**These are not games.** Everything here is a static instrument: the model is asked
questions about Hanabi and scored on accuracy, rather than playing a hand. Scores are
percentages and have no relation to the fireworks scores in `checkpoint_logs/` and
`ladder_logs/`.

## Contents

| Subfolder | What it is |
|---|---|
| [`instrument/`](instrument/) | `hanabi_knowledge_eval_full.json` — the benchmark itself (`hanabi_knowledge_eval_v1`): 140 four-option MCQs in three tiers (recall 40, core 50, hard 50), plus its own system prompts and prescribed scoring settings. |
| [`knowledge_mcq/`](knowledge_mcq/) | Per-config raw results: one JSONL of all generations + one summary JSON, for 11 model configs. |
| [`knowledge_passk/`](knowledge_passk/) | Scored pass@k analysis across all 11 configs — CSVs plus its own detailed [README](knowledge_passk/README.md). **Start here.** |
| [`state_tracking/`](state_tracking/) | A separate instrument: can the model track its own hand state? 6 result sets across sharding/retry variants. |

## The knowledge instrument

Run at the instrument's own prescribed settings: **8 samples/item, temperature 0.6,
max_tokens 24576**, top_p 0.95 / top_k 20. All 11 configs completed 140 items x 8 samples
= 1,540 generations each (**15,400 total**); parse rate 99.7-100%.

### Ranking (mean accuracy, all 140 items)

| Config | mean acc | majority@8 | pass@8 |
|---|---:|---:|---:|
| Qwen3-32B [think] | **74.9** | 78.6 | 95.7 |
| Qwen3-14B [think] | 65.4 | 67.1 | 85.7 |
| Qwen3-32B | 60.3 | 62.9 | 86.4 |
| Qwen3-8B [think] | 56.7 | 59.3 | 82.1 |
| Qwen3-14B | 56.2 | 57.9 | 73.6 |
| Qwen3-4B [think] | 44.9 | 44.3 | 77.1 |
| Qwen3-8B | 44.0 | 43.6 | 75.0 |
| Anonyopus_Kaou12 | 43.7 | 45.7 | 80.0 |
| Qwen3-4B-Instruct-2507 | 43.4 | 47.1 | 72.9 |
| Qwen3-4B | 42.0 | 44.3 | 70.0 |
| Anonyopus_Kaou11 | 40.5 | 37.9 | 72.1 |

Chance is 25%; an always-one-letter baseline is 26%.

### Two things to know before quoting these numbers

- **Do not rank on pass@8.** With four options, random guessing gives
  pass@8 = 1 − 0.75⁸ = **90%**. Ten of eleven configs land *below* chance (70-86%) — which
  means their errors are systematic: a model repeats the same distractor across all 8
  samples instead of spreading guesses. pass@8 therefore measures consistency-of-error
  more than knowledge, and it reorders configs misleadingly (Kaou12 is 8th on pass@1 but
  6th on pass@8, purely by being less self-consistent). Rank on `mean_accuracy` or
  `majority_vote@8`. Full argument in [`knowledge_passk/README.md`](knowledge_passk/README.md).
- **Thinking helps, and the benefit grows with scale.** +2.9 points at 4B, +12.7 at 8B,
  +9.2 at 14B, +14.6 at 32B. This is the most consistent finding in the file.

### The finetunes do not know more Hanabi

`Anonyopus_Kaou11` (40.5) and `Kaou12` (43.7) sit at or *below* their own base model,
`Qwen3-4B-Instruct-2507` (43.4) — despite Kaou11/Kaou12 outscoring it roughly 5x when
actually *playing* (12.59 / 12.74 vs 2.27 on `watson_rules`, see
[`../ladder_logs/`](../ladder_logs/)). **Declarative Hanabi knowledge and Hanabi playing
skill are decoupled here.** The RL finetuning bought policy, not facts. This is the main
reason both instruments are in this repo.

## State tracking

A different question: given a hint history, can the model state what its own cards could be?
Reported as `exact_match` (whole hand correct) and `card_acc` (per-card correct).

| Set | Contents |
|---|---|
| `eval_state_tracking/` | Qwen3-8B, think + nothink, 30 items per player count |
| `eval_state_tracking_4b/` | Qwen3-4B-Instruct-2507, incl. a `maxtok2048` variant |
| `eval_state_tracking_passk/` | pass@k, sharded — 4B-Instruct-2507 and 8B (think + nothink) |
| `eval_state_tracking_passk_full120/` | Qwen3-8B [think], full 120 items |
| `eval_state_tracking_passk_partial128/` | Qwen3-8B, partial run |
| `eval_state_tracking_passk_backup_1012/` | earlier snapshot of the 8B pass@k results, kept for comparison |

Each set has `summary.json` or `*_merged.json` with the scored numbers, and
`*_shard*_examples.json` with the raw generations. Whole-hand `exact_match` is very low
(Qwen3-8B nothink: 3-7%) while per-card accuracy is around 58% — the models get most
individual cards but rarely the entire hand, which is the accuracy that actually matters
for play.

**Note on overlap:** `passk`, `passk_full120`, `passk_partial128` and
`passk_backup_1012` are partly re-runs of the same configs at different completeness.
Prefer `full120` for Qwen3-8B [think]; treat `partial128` and `backup_1012` as historical.
