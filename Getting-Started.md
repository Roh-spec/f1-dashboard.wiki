# Getting Started

## Requirements

- Python **3.10 or newer**
- `pip`
- An internet connection (all data is fetched live from public APIs)
- Roughly 1 to 3 GB of free disk space if you plan to browse many seasons, because FastF1 caches telemetry locally

## Install

```bash
git clone https://github.com/Roh-spec/f1-dashboard.git
cd f1-dashboard

python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# Linux / macOS
source .venv/bin/activate

pip install -r requirements.txt
```

## Run

```bash
streamlit run app.py
```

Open <http://localhost:8501>.

## First-time walkthrough

1. Land on **Race Select**. Pick a season and a Grand Prix.
2. Click through to **Race Analysis**. The first load of a session downloads telemetry and can take a while.
3. Explore the weekend tabs (Practice, Qualifying, Sprint, Race), then the telemetry sections lower on the page.
4. Use the top navigation to jump to **Driver Comparison**, **Team Wiki**, or **Racers Wiki**.

> **Tip:** Start with a recent season (2023 or later). It has the richest data, including OpenF1 weather and race control messages. See [Data Sources and Caching](Data-Sources-and-Caching).

## Where the cache lives

Set up in `sessions.py` (`setup_fastf1_cache`):

| Environment | Cache location |
|---|---|
| Linux / macOS / hosted (Streamlit Cloud) | `<system temp dir>/fastf1_cache` |
| Windows (local) | `f1_cache/` in the project folder |

All of these are git-ignored. Deleting the folder is always safe; it just gets re-downloaded.

## Deploying

The app is a standard Streamlit app, so it works on Streamlit Community Cloud: point it at `app.py` and `requirements.txt`. Expect slow cold starts, because the cache is ephemeral there (see the cache bootstrap item in the [Roadmap](Roadmap)).