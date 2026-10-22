# 🏎️ F1 Race Control & Telemetry Archive: Wiki

Welcome to the project wiki for **F1 Race Control**, a Streamlit workstation for Formula 1 telemetry, race analysis, and historical driver/team data, built on [FastF1](https://docs.fastf1.dev/).

> The [README](https://github.com/Roh-spec/f1-dashboard#readme) is the quick overview. This wiki goes deeper.

## Start here

| If you want to... | Read |
|---|---|
| Run the app locally | [Getting Started](Getting-Started) |
| Learn what each page does | [Pages Guide](Pages-Guide) |
| Understand how the code fits together | [Architecture](Architecture) |
| See the exact formulas, thresholds, and constants used | [Analysis Methodology](Analysis-Methodology) |
| Understand why each graph exists, the research behind it, and its limits | [Background and Rationale](Background-and-Rationale) |
| Know which APIs are used and how they're cached | [Data Sources and Caching](Data-Sources-and-Caching) |
| Fix a problem | [Troubleshooting](Troubleshooting) |
| Answer a common question | [FAQ](FAQ) |
| Contribute | [Contributing](Contributing) |
| See what's planned | [Roadmap](Roadmap) |

## Suggested reading paths

- **I just want to use it:** [Getting Started](Getting-Started) → [Pages Guide](Pages-Guide) → [FAQ](FAQ)
- **I want to understand the analysis:** [Background and Rationale](Background-and-Rationale) → [Analysis Methodology](Analysis-Methodology)
- **I want to contribute code:** [Architecture](Architecture) → [Contributing](Contributing) → [Roadmap](Roadmap)
- **I'm writing a report or reviewing the project:** [Background and Rationale](Background-and-Rationale) (includes a literature overview and references)

## At a glance

- **Stack:** Python 3.10+, Streamlit, FastF1, Pandas, NumPy, Matplotlib, Altair
- **Pages:** Race Select, Race Analysis, Driver Comparison, Team Wiki, Racers Wiki
- **Analyses:** distance-aligned telemetry, micro-sector dominance, corner inspector, tyre degradation, cliff and stint-window detection, tyre strategy timeline, qualifying vs race overlay, championship progression
- **Data:** FastF1, Jolpica (Ergast-compatible), OpenF1, Wikipedia, motorsport RSS feeds
- **License:** [MIT](https://github.com/Roh-spec/f1-dashboard/blob/main/LICENSE)

## Good to know before you dig in

- Best coverage is **2023 onwards** (full feature set), with telemetry from **2018** and basic results back to **2000**.
- Some outputs are **estimates**, not measurements. The time-delta panels use an approximate FastF1 function, and tyre degradation and cliff laps are fitted on pooled field data with a fixed fuel correction. See the limitations table in [Background and Rationale](Background-and-Rationale#7-accuracy-uncertainty-and-validity).

*Fan-made and unofficial. Not affiliated with Formula 1 or the FIA.*