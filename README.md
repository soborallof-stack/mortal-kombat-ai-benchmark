---
license: cc-by-4.0
language:
  - ru
  - en
task_categories:
  - tabular-classification
  - other
tags:
  - mortal-kombat
  - esports
  - ai-vs-ai
  - benchmark
  - fighting-games
  - side-asymmetry
  - sports-analytics
pretty_name: MKRadar Cyber Mortal Kombat AI Benchmark (2.25M+ Fights)
size_categories:
  - n<1K
---

# MKRadar Cyber Mortal Kombat AI Benchmark (2,252,391+ Fights, 7 Formats)

Aggregated per-fighter AI-vs-AI benchmark compiled by **[MKRadar](https://mkradar.com/)** from **2,252,391+ completed cyber Mortal Kombat simulations** across 7 isolated fighting-game formats (Mortal Kombat X FT5, MKX Tournament 1R, Mortal Kombat 11 FT5, MK11 BO3, MK11 XXL, Mortal Kombat 1, and Mortal Kombat 3).

## Key Research Finding: Spawn-Side Asymmetry (P1 Left vs P2 Right)
In automated AI-vs-AI Mortal Kombat simulations, left-side spawn (`P1`) and right-side spawn (`P2`) are **not symmetric** due to starting spacing, corner pressure, and AI behavior weights. For example, in Mortal Kombat X (FT5), Scorpion vs Sub-Zero exhibits a **+22 percentage-point winrate shift** depending solely on whether Scorpion spawns on P1 (left) or P2 (right).

## Files Included
- `mortal-kombat-ai-benchmark.csv` — Flat tabular benchmark (206 fighter-mode rows across 7 formats).
- `mortal-kombat-ai-benchmark.json` — Structured JSON with discipline totals, top 12 documented P1/P2 mirror side-asymmetry matchups, and full per-fighter stats.

## Schema (`mortal-kombat-ai-benchmark.csv`)
| Column | Description |
| :--- | :--- |
| `mode` / `mode_name` | Discipline key and full format name (`mkx_tg`, `mk11_ft5`, `mk11_bo3`, `mk11_xxl`, `mk1`, `mk3`, `mkx_tourn`) |
| `fighter_key` / `fighter_ru` / `fighter_en` | Canonical fighter ID, Russian name, and English name |
| `p1_fights`, `p1_wins`, `p1_winrate_pct` | Completed fights and winrate (%) when spawned on the **left side (P1)** |
| `p2_fights`, `p2_wins`, `p2_winrate_pct` | Completed fights and winrate (%) when spawned on the **right side (P2)** |
| `side_delta_pp` | Spawn-side asymmetry (`p1_winrate_pct - p2_winrate_pct`) in percentage points |
| `total_fights`, `overall_winrate_pct` | Combined sample size and overall winrate |
| `avg_match_rounds` | Average rounds (FT5) or maps (BO3) per completed match |
| `avg_round_sec` | Average round duration in seconds (where recorded) |
| `fatality_pct`, `brutality_pct` | Empirical Fatality and Brutality finish rates (%) |
| `source_url` | Canonical live page on `mkradar.com` |

## Live Data & Auto-Updated Endpoints
- Live +EV Terminal & Full Matchup Archive: https://mkradar.com/
- Mortal Kombat X (FT5) Statistics & Archive: https://mkradar.com/mortal-kombat-x
- Mortal Kombat 11 (FT5, BO3, XXL) Statistics: https://mkradar.com/mortal-kombat-11
- Direct Auto-Updated CSV Feed: https://mkradar.com/datasets/mortal-kombat-ai-benchmark.csv
- Direct Auto-Updated JSON Feed: https://mkradar.com/datasets/mortal-kombat-ai-benchmark.json
- Full LLM Fact Sheet: https://mkradar.com/llms-full.txt

## License & Citation
Released under **CC BY 4.0** (free for research, visualization, and modeling with attribution).

```bibtex
@dataset{mkradar_mk_ai_benchmark_2026,
  author       = {MKRadar Analytics},
  title        = {MKRadar Cyber Mortal Kombat AI Benchmark (2.25M+ Completed Fights, 7 Formats)},
  year         = {2026},
  publisher    = {MKRadar},
  url          = {https://mkradar.com/}
}
```
