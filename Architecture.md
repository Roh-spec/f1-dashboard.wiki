# Architecture

The app is layered so data fetching, computation, and presentation stay separate.

```
app.py  (entrypoint: page config, cache setup, hidden st.navigation, top bar)
  │
  ├── pages/            ← one file per screen
  │     ├── 1_Race_Select.py
  │     ├── 2_Dashboard.py ──► fps.py · qualifying.py · races.py · track_analysis.py
  │     ├── 3_Driver_Compare.py                              │
  │     ├── 4_Team_Wiki.py                                   ▼
  │     └── 5_Racers_Wiki.py                             charts.py
  │
  ├── sessions.py       ← ALL external data access (FastF1, Jolpica, OpenF1, Wikipedia, RSS)
  └── ui.py             ← design system: CSS injection, top bar, cards, badges
```

## Entry point: `app.py`

- Sets page config (wide layout, collapsed sidebar).
- Calls `setup_fastf1_cache()`.
- Registers the five pages with `st.Page` and `st.navigation(..., position="hidden")`.
- Injects CSS and renders the custom top bar via `ui.py`.
- Resets a `_topbar_rendered_in_run` guard each rerun so the bar renders exactly once.
- Reloads `ui` and `sessions` on every run (`importlib.reload`), so edits to those files show up without restarting the server.

## Data layer: `sessions.py`

The single place that talks to the network. Responsibilities:

- **FastF1:** `get_schedule`, `load_session_data`, `get_event_sessions`
- **Jolpica / Ergast:** standings, driver and team histories, title lists, season results (`_fetch_json`, `_fetch_ergast_path`, `get_driver_*`, `get_team_*`)
- **OpenF1:** weather, race control, stints, practice fastest laps (`get_openf1_*`)
- **Wikipedia:** circuit, team, and driver blurbs
- **RSS:** `get_motorsport_news`
- **Formatting helpers:** `format_timing_value`, `format_columns`, `best_driver_name`
- **Fallbacks:** `get_race_laps_fallback` when FastF1 laps are unavailable

Almost everything is wrapped in `@st.cache_data` with a TTL. See [Data Sources and Caching](Data-Sources-and-Caching).

## Analysis and plotting: `charts.py`

Holds both the Matplotlib rendering and the numeric work: lap picking, micro-sector dominance, corner matrix, tyre degradation, and the pit window matrix. Details in [Analysis Methodology](Analysis-Methodology).

## Presentation: `ui.py`

The "Circuit Slate" design system: global CSS, fonts (Titillium Web, JetBrains Mono, Inter), top navigation (`streamlit-option-menu`), metric cards, badges, and square-cornered tabs. Team colors drive accent styling throughout.

## State

Cross-page state lives in Streamlit session state:

| Key | Set by | Read by | Purpose |
|---|---|---|---|
| `selected_year`, `selected_race`, `selected_event` | Race Select; the previous/next buttons on Race Analysis | Race Analysis | Which weekend to load |
| `compare_driver_prefill` | Racers' Wiki (compare buttons) | Driver Comparison | Pre-selects Driver A |
| `compare_season_prefill` | Not set in any page I checked | Driver Comparison | Pre-selects the season, if present |
| `_topbar_rendered_in_run` | `app.py` (reset each rerun) and `ui.render_topbar` | `ui.render_topbar` | Makes sure the top bar renders once per rerun |

## Design decisions worth knowing

- **No database, no backend.** Everything is fetched live and cached.
- **Graceful degradation.** Missing telemetry or API data should show a partial page rather than crash; much of the code defends against empty frames.
- **Hooks for growth.** The [Roadmap](Roadmap) proposes splitting `sessions.py` into per-API clients and moving CSS out of `ui.py`.