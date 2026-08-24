# Hanabi evaluation logs

Raw per-turn trajectories and scored summaries for every Hanabi LLM evaluation run
in this project. **2,023 games**, ~4.1 GB of JSON, stored as 54 gzipped archives
(830 MB) plus browsable CSV summaries.

## Cheat sheet — where is what

| Folder | What it holds | Runs | Games | Browse without downloading |
|---|---|---|---|---|
| [`checkpoint_logs/`](checkpoint_logs/) | Game-play trajectories for **RL training checkpoints** and their base-model baselines, on the 3 original prompt modes (watson / sherlock / mycroft) | 30 | 1,103 | [`summaries/runs.csv`](checkpoint_logs/summaries/runs.csv) |
| [`ladder_logs/`](ladder_logs/) | Game-play trajectories for the **watson prompt ladder** (watson → +rules → +deductions → +procedure) across 5 models, plus the paraphrase and reproducibility runs | 24 | 920 | [`summaries/runs.csv`](ladder_logs/summaries/runs.csv) |
| [`knowledge_logs/`](knowledge_logs/) | The **static MCQ / state-tracking instruments** — not games. `hanabi_knowledge_eval_full.json` (140 MCQs) answered by 11 model configs at 8 samples/item, plus hand-tracking evals | 11 configs + 6 state-tracking sets | 15,400 MCQ generations | [`knowledge_passk/knowledge_passk_by_tier.csv`](knowledge_logs/knowledge_passk/knowledge_passk_by_tier.csv) |

**Two different kinds of measurement live here.** `checkpoint_logs` and `ladder_logs`
are *behavioural* — the model actually plays Hanabi and the number is the fireworks
score out of 25. `knowledge_logs` is *declarative* — the model answers multiple-choice
questions about Hanabi and the number is accuracy. They do not move together, and the
score scales are unrelated.

## Quick answers

- **Best checkpoint?** `step220_init30` — mycroft 12.10, sherlock 12.00, watson 4.12.
- **Best single number anywhere?** `Anonyopus_Kaou12` on `watson_rules` — 12.74, and the
  32B LoRA at `watson` 10.20 (the only model that plays plain watson well).
- **Biggest single effect in the whole dataset?** Adding the rules block to the watson
  prompt: Kaou11 goes 2.48 → 12.59, Kaou12 goes 2.19 → 12.74. A ~5x score change from
  prompt text alone, larger than any difference between models or checkpoints.
- **Does prompt-mode difficulty rank consistently?** No. For checkpoints, watson is by far
  the hardest mode (~4 vs ~10-12). For the ladder models, plain watson is also worst
  (~1-2.5) but any ladder rung lifts them to 3-13.

## Layout

```
checkpoint_logs/
  archives/<tag>__<mode>.tar.gz       # full per-turn trajectories
  summaries/runs.csv                  # one row per (tag, mode): mean score, CI, end conditions
  summaries/games.csv                 # one row per game: seed, players, score, turns, lives, deck
  summaries/by_player_count.csv       # tag x mode x {p2,p3,p4,p5} pivot
ladder_logs/                          # same three files
knowledge_logs/
  instrument/hanabi_knowledge_eval_full.json
  knowledge_mcq/                      # per-config JSONL + summary (8 samples/item)
  knowledge_passk/                    # pass@k CSVs + raw, with its own README
  state_tracking/                     # hand-state tracking evals
```

### Archive naming

`<model-tag>__<prompt-mode>.tar.gz`, expanding to `<tag>__<mode>/p<N>/seed<S>_<N>p_<mode>_<timestamp>.json`.
Suffixed variants: `__para` (paraphrased rules), `__verify_a6000` / `__verify_h200`
(reproducibility re-runs on different hardware).

```bash
tar xzf checkpoint_logs/archives/step220__watson.tar.gz
```

## Trajectory JSON schema

Each game log is one JSON object:

| Field | Meaning |
|---|---|
| `seed`, `num_players`, `mode`, `game_params` | run identity |
| `status` | `completed`, or `running` if the job was cut off mid-game |
| `final_score`, `end_condition` | score /25; `out_of_lives` or `game_terminal` (deck exhausted) |
| `turns[]` | one entry per move — see below |

Per turn: `user_prompt` (the exact text sent), `model_response` (the exact text back),
`legal_moves`, `programmatic_deduction` (ground-truth card possibilities per hand),
`parsed_move_ratings` (the model's score for every legal move), `chosen_move_index`,
`chosen_move_string`, `model_deduction`, and post-move state
`lives_after` / `info_tokens_after` / `fireworks_after` / `deck_size_after` / `current_score`.

Scoring is `final_score_mode: fireworks`, `max_turns: 100`, judge disabled, seeds 1001-1010,
player counts 2-5, so every complete run is 40 games.

## Caveats

- **Three runs are incomplete, and their means are not comparable.**
  `8b_base` (23 games, **0 completed** — aborted early, kept for the raw turn data only),
  `Anonyopus_Kaou12__watson__verify_h200` (3 of 20 completed), and
  `Anonyopus_Kaou12__watson__verify_a6000` (19 of 20). Some ladder runs completed
  32-39 of 40 games; `runs.csv` reports `n_games` and `n_completed` separately, and
  means use completed games only.
- **A mean over partly-finished runs is biased downward**, because fast-dying games
  finish first. This was measured: `step220` mycroft read 7.52 at 51/120 games and
  finished at 10.15.
- **Not included here:** the static MCQ benchmarks that are not the knowledge
  instrument (`hard.jsonl`, `hard_2`/`hard_3`/`hard_4`, the terse variants, the 50-item
  subset) and the training code. Ask if those should be added.
