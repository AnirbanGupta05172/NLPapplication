# Customer Feedback Intelligence System using LLMs

**Course:** NLP Applications (S1-26_AIMLCZG519) — Assignment 1 PS-1
**Platform:** BITS Prayogshala Remote Desktop
**LLM backend:** Hosted Claude API (`claude-opus-4-7`)

### Group Members

| Name | BITS ID | Email |
|---|---|---|
| Anirban Gupta | 2025AA05172 | 2025AA05172@wilp.bits-pilani.ac.in |
| Mocktic Joshi | 2025AA05758 | 2025AA05758@wilp.bits-pilani.ac.in |
| Jay Hiteshkumar Prajapati | 2025AA05018 | 2025AA05018@wilp.bits-pilani.ac.in |
| Anjum Rizvi | 2024AD05491 | 2024AD05491@wilp.bits-pilani.ac.in |

## Files

| File | Purpose |
|---|---|
| `nlp_feedback_intelligence.ipynb` | Full pipeline — load, preprocess, classify, sentiment, themes, insights, charts, challenge task |
| `customer_feedback.csv` | 60 raw feedback entries (58 unique non-empty after preprocessing) |
| `README.md` | This file |
| `prayogshala_credentials.png` | Screenshot of the Prayogshala lab session showing BITS ID (proof of access) |

Outputs produced by the notebook:

| File | Purpose |
|---|---|
| `analysis_per_feedback.csv` | Per-row category, sentiment, themes, concern, suggestion |
| `final_outputs.json` | Aggregate insights + challenge-task JSON |
| `fig_category_sentiment.png` | Category bar + sentiment pie |
| `fig_sentiment_by_category.png` | Stacked bar of sentiment per category |
| `fig_top_themes.png` | Top 15 recurring themes |

## Why a hosted API

- The Prayogshala NLP lab is a remote Linux desktop with **no GPU**, so running a local LLM is impractical.
- A hosted API returns high-quality structured JSON in milliseconds per call.
- Schema-constrained decoding (`output_config.format`) guarantees valid JSON — no parsing failures, no bracket-matching workarounds.
- The API key is read from the `ANTHROPIC_API_KEY` environment variable, **never hardcoded** in source.

## Prerequisites — on the Prayogshala Remote Desktop

- The lab's shipped Python environment (`conda activate ml_env` gives Python 3.10 with pandas/matplotlib/seaborn preinstalled; the base Python 3.13 also works).
- Internet access from the desktop (confirmed — Firefox + `curl https://pypi.org` both work).
- A valid Anthropic API key (your own).

## How to run

1. **Open Terminal Emulator** on the Prayogshala desktop.
2. **Activate the course env** (optional but tidy):
   ```bash
   conda activate ml_env
   ```
3. **Export your API key for the session:**
   ```bash
   export ANTHROPIC_API_KEY='sk-ant-...'
   ```
4. **Make a working directory and move the three files in** (via the shared clipboard, Firefox download, or GitHub clone — whichever your RDP supports):
   ```bash
   mkdir -p ~/workspace/nlp_assignment1 && cd ~/workspace/nlp_assignment1
   # place nlp_feedback_intelligence.ipynb, customer_feedback.csv, README.md here
   ```
5. **Launch Jupyter from the same terminal** (so it inherits `ANTHROPIC_API_KEY`):
   ```bash
   jupyter notebook
   ```
6. In the browser tab, open `nlp_feedback_intelligence.ipynb` → **Cell → Run All**.

Cell 1 pip-installs `anthropic` into the notebook's kernel and asserts the API key is set. Total runtime: ~1 minute for all 60 entries (one network round-trip each, roughly 300–800 ms per call).

## No API keys in source

The notebook calls `Anthropic()` with no arguments — the SDK reads `ANTHROPIC_API_KEY` from the environment. Grep the notebook for `sk-ant` and you'll find zero matches.

## Dataset summary

60 raw entries covering the five required categories and three sentiments, with edge cases that exercise preprocessing:

- One empty string (tests missing-value drop)
- One exact duplicate (tests dedup)
- One noisy string with repeated symbols like `@@@` and `<3<3<3` (tests character cleaning)
- One ambiguous entry (`"Can't decide if I like it or not"`) to probe the sentiment schema
- The challenge-task multi-aspect entry is included in the main dataset as well

After preprocessing: 58 unique, non-empty entries (comfortably above the 50-entry minimum).

## Deliverable mapping to the rubric

| Rubric item | Where it lives |
|---|---|
| Dataset collection and preprocessing (1) | Sections 3 + 4 |
| LLM integration and prompt engineering (2) | Sections 5 + 6 + 7 |
| Classification and sentiment identification (2) | Section 7 |
| Key theme extraction (1.5) | Section 7 (`themes` field) + Section 8 (aggregate) |
| Insight generation and visualization (1.5) | Sections 8 + 9 |
| Challenge task (2) | Section 10 |

## Model choice

`claude-opus-4-7` is used as default for best quality on the challenge task's multi-aspect reasoning. Edit the single `MODEL` constant in Section 5 to switch:

- `claude-sonnet-4-6` — ~5x cheaper, still very strong at structured JSON
- `claude-haiku-4-5` — ~10x cheaper, best for high-volume batch jobs
