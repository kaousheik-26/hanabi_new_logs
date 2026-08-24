# Checkpoint logs

Game-play trajectories for RL training checkpoints and base-model baselines, on the
three original prompt modes. **30 runs, 1,103 games.**

Seeds 1001-1010 x player counts 2-5 = 40 games per (model, mode). Score is fireworks
out of 25.

## Mean score by model and mode

| Tag | Model | watson | sherlock | mycroft |
|---|---|---:|---:|---:|
| `base_4b_thinking` | Qwen3-4B (thinking) — baseline | 1.52 | 8.65 | 6.55 |
| `base_8b` | Qwen3-8B — baseline | 2.25 | 8.20 | 6.65 |
| `hanabi-qwen3-8b-rl-step100` | 8B RL, step 100 | 2.33 | 9.12 | 7.90 |
| `step115` | 8B RL, step 115 | 3.62 | 9.60 | 9.85 |
| `step145` | 8B RL, step 145 | 4.03 | 9.78 | 9.80 |
| `step185` | 8B RL, step 185 | 3.80 | 9.12 | 10.55 |
| `step220` | 8B RL, step 220 | 4.92 | 9.25 | 10.15 |
| **`step220_init30`** | **8B RL step 220, 30-turn init, thinking** | **4.12** | **12.00** | **12.10** |
| `hanabi-qwen3-32b-lora-step70` | 32B LoRA, step 70 | **10.20** | 12.45 | 9.03 |
| `8b_base` | aborted run — 0 of 23 games completed | — | — | — |

95% CIs are in [`summaries/runs.csv`](summaries/runs.csv); they run roughly ±0.5 on
watson and ±0.8-1.4 on sherlock/mycroft, so differences under ~1.5 points between
adjacent checkpoints are not resolvable at n=40.

## What the numbers say

- **RL training works on sherlock/mycroft.** The 8B base scores 8.20 / 6.65; by step 220
  it is 9.25 / 10.15, and `step220_init30` reaches 12.00 / 12.10. Mycroft nearly doubles.
- **Watson barely moves.** 2.25 → 4.92 across 220 steps of RL, and `init30` actually
  *regresses* to 4.12. Watson asks the model to do the belief reasoning itself rather
  than reading a provided deduction, and RL on the other modes does not buy that.
- **`step220_init30` is the best 8B checkpoint** on the two modes it improves, by a wide
  and statistically clear margin on sherlock (12.00 ±1.19 vs 9.25 ±1.13).
- **The 32B LoRA is the only model that plays plain watson well** (10.20, vs ≤4.92 for
  every 8B checkpoint). It is *worse* than `step220_init30` on mycroft (9.03 vs 12.10).
  Whatever watson needs appears to come from scale, not from this RL recipe.
- **Checkpoint progression is not monotonic.** step145 > step185 on watson and sherlock;
  step115 ≈ step145 on mycroft. Individual step-to-step gaps are inside the noise.

## Per-player-count

Full pivot in [`summaries/by_player_count.csv`](summaries/by_player_count.csv). The
general pattern is that sherlock and mycroft improve with more players (2p is hardest —
fewer hints in flight, less information per round) while watson stays flat. Examples:

| Tag | mode | p2 | p3 | p4 | p5 |
|---|---|---:|---:|---:|---:|
| `step220_init30` | sherlock | 8.8 | **14.7** | 11.7 | 12.8 |
| `step220_init30` | mycroft | 10.8 | 13.4 | 12.2 | 12.0 |
| `step220_init30` | watson | 4.1 | 4.3 | 3.8 | 4.3 |
| `step220` | mycroft | 7.0 | 12.3 | 10.7 | 10.6 |

## Files

- `archives/<tag>__<mode>.tar.gz` — full per-turn trajectories (schema in the [root README](../README.md))
- `summaries/runs.csv` — per (tag, mode): `n_games`, `n_completed`, `mean_score`, `ci95`,
  `mean_turns`, `end_out_of_lives`, `end_deck_exhausted`
- `summaries/games.csv` — per game: `seed`, `players`, `final_score`, `end_condition`,
  `turns`, `lives_end`, `deck_end`
- `summaries/by_player_count.csv` — tag x mode x player-count pivot

`8b_base` is an aborted run: 23 game logs, none finished. Its turn data is real; it has
no score. Excluded from every mean above.
