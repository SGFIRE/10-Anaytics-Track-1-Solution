# Health System Resilience Board

An interactive, single-page dashboard on how health systems absorbed the pandemic shock and who recovered.
Covers 32 countries and 212 regions, 2018-2024: capacity, waiting times, workforce strain and spending.

> **Data note:** all figures are synthetic (fictional regions, simulated values). Read relative patterns, not absolute levels.

## Contents

| Path | What it is |
|------|------------|
| `index.html` | The full dashboard (self-contained; needs internet for Plotly and fonts) |
| `docs/Health_System_Resilience_Board.pptx` | 12-slide board summary |
| `notebooks/health_resilience_board.ipynb` | Python notebook that runs the analytics and ML, and generates the dashboard |

## Run locally

Open `index.html` in a browser. No build step.

## Run the notebook

Requires Python 3 with `numpy`, `pandas`, `scipy`, `scikit-learn` and `gradio>=5`.

```
pip install numpy pandas scipy scikit-learn "gradio>=5"
jupyter notebook notebooks/health_resilience_board.ipynb
```

The notebook computes the analytics, then renders the single-page site and serves it through Gradio.
The reality-check section downloads real WHO / OECD benchmarks, so keep internet on.

## Publish with GitHub Pages

Settings → Pages → Source: `main` branch, `/ (root)`. The site will be live at
`https://<your-username>.github.io/health-resilience-board/`.

## Key findings

- ICU occupancy rose 9.7 points in the acute phase; ED 4-hour performance fell to 57%.
- Only 7 of 32 countries are back to normal elective waits.
- The UK sits at 1.99x its baseline wait vs an EU median of 1.36x.
- No pre-pandemic resource factor reliably predicts who recovered.
