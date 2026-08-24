# Ladder logs

Game-play trajectories for the **watson prompt ladder** — four cumulative rungs of
prompt scaffolding, evaluated across five models — plus a paraphrase control and two
reproducibility re-runs. **24 runs, 920 games.**

Seeds 1001-1010 x player counts 2-5 = 40 games per (model, mode). Score is fireworks
out of 25.

## The four rungs

Each rung adds to the previous one; `watson` is the unmodified original prompt.

| Mode | What is added |
|---|---|
| `watson` | nothing — baseline. Model gets the game state and must do its own belief reasoning. |
| `watson_rules` | `+ WATSON_RULES_BLOCK` — a plain-language statement of the rules of Hanabi. |
| `watson_deductions` | `+ WATSON_DEDUCTIONS_NOTE` and the observation is rebuilt to list, per card, the colors and ranks it could still be. |
| `watson_procedure` | `+ WATSON_PROCEDURE_BLOCK` — an explicit instruction to compute the probability of each card before choosing. |

## Mean score by model and rung

| Tag | Model | watson | watson_rules | watson_deductions | watson_procedure |
|---|---|---:|---:|---:|---:|
| `Qwen3-4B-Instruct-2507` | base (non-thinking) | 0.97 | 2.27 | 4.38 | 3.23 |
| `Qwen3-4B` | base (thinking) | 1.75 | 3.23 | 5.58 | 5.80 |
| `Qwen_merged` | self-trained `qwen_st` from the paper | 2.27 | 3.77 | 5.22 | 4.26 |
| `Anonyopus_Kaou11` | Hanabi RL finetune of Instruct-2507 | 2.48 | **12.59** | 11.06 | 11.42 |
| `Anonyopus_Kaou12` | Hanabi RL finetune of Instruct-2507 | 2.19 | **12.74** | 12.40 | 11.62 |

95% CIs in [`summaries/runs.csv`](summaries/runs.csv) — roughly ±0.25-0.4 on plain
watson and ±0.55-0.97 on the scaffolded rungs.

## What the numbers say

- **The rules block is the single largest effect in this whole dataset.** Kaou11 goes
  2.48 → 12.59 and Kaou12 2.19 → 12.74 — a ~5x jump from adding rules text, larger than
  any gap between models or between RL checkpoints. The RL finetunes evidently know how
  to play but do not reliably infer *what game they are playing* from the bare watson prompt.
- **The effect is specific to the finetunes.** The same rules block moves the base models
  only 1-1.5 points (0.97 → 2.27, 1.75 → 3.23). Scaffolding does not substitute for training.
- **More scaffolding is not monotonically better.** For Kaou11/Kaou12 the *rules* rung is
  the peak; adding the explicit deduction listing and the probability procedure makes them
  slightly *worse* (12.59 → 11.06 → 11.42). For the base models the ordering flips —
  deductions/procedure beat rules. Extra instructions appear to crowd out the finetunes'
  own policy while genuinely helping models that lack one.
- **`Qwen_merged` is not better than base Qwen3-4B.** 2.27 vs 1.75 on watson, and it loses
  on deductions (5.22 vs 5.58) and procedure (4.26 vs 5.80).
- **Plain watson is hard for every 4B model** — nothing here clears 2.5 without scaffolding.

## Paraphrase control

`Kaou11__watson_rules_para` / `Kaou12__watson_rules_para` re-run `watson_rules` with the
rules block **reworded**, keeping the content identical.

| Model | original wording | paraphrased |
|---|---:|---:|
| Kaou11 | 12.59 | 12.19 |
| Kaou12 | 12.74 | 12.91 |

Both differences are inside the CIs. **The gain comes from the rules information, not
from matching a memorised string** — the finetunes are not keyed to the exact training
phrasing. This is the control that makes the rules-block result interpretable.

## Reproducibility re-runs

Two partial re-runs of `Anonyopus_Kaou12` on plain `watson`, seeds 1001-1005 only, on
different hardware:

| Archive | Hardware | Completed | Mean |
|---|---|---:|---:|
| `Anonyopus_Kaou12__watson__verify_a6000` | 4x A6000 | 19 / 20 | 2.26 |
| `Anonyopus_Kaou12__watson__verify_h200` | 4x H200 (resumed) | **3 / 20** | 0.33 |

The A6000 re-run reproduces the main result (2.26 vs 2.19). **The H200 run is not
usable** — only 3 of 20 games finished before it was cut off, and its 0.33 mean is the
fast-death bias, not a hardware effect.

## Incomplete runs

Several ladder runs completed 32-39 of 40 games (the jobs were cancelled at
147/160 and 149/160 for Kaou11/Kaou12). Means use completed games only; `runs.csv`
reports `n_games` and `n_completed` separately. Because unfinished games are
disproportionately the long high-scoring ones, these means are if anything slight
*under*-estimates.

## Files

- `archives/<tag>__<mode>.tar.gz` — full per-turn trajectories (schema in the [root README](../README.md)).
  Suffixes: `__para`, `__verify_a6000`, `__verify_h200`.
- `summaries/runs.csv`, `summaries/games.csv`, `summaries/by_player_count.csv`
