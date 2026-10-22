# Data Sources and Caching

The project stores no data of its own. Everything is fetched at runtime.

## Sources

| Source | Endpoint / library | Used for |
|---|---|---|
| FastF1 | `fastf1` Python package | Schedules, sessions, laps, car telemetry |
| Jolpica-F1 | `https://api.jolpi.ca/ergast/f1` | Results, standings, driver/team histories (Ergast-compatible) |
| OpenF1 | `https://api.openf1.org/v1/` (`sessions`, `weather`, `race_control`, `stints`, `laps`, `drivers`) | Weather, incidents, stints, practice data |
| Wikipedia | `wikipedia` package / MediaWiki API | Circuit, driver, and team summaries |
| RSS | Motorsport.com, RaceFans, The Race | News wire |

## Coverage by era

| Feature | Best coverage |
|---|---|
| Schedules, results, standings | 2000 to present (as offered in the app) |
| Full telemetry (speed, throttle, brake, gear) | 2018 onward |
| OpenF1 weather and race control | 2023 onward |
| Wikipedia summaries | Any, if an article exists |

## Cache layers

| Layer | Mechanism | Lifetime |
|---|---|---|
| FastF1 telemetry | On-disk (`fastf1.Cache`) | Persistent until deleted |
| Schedules / session loads | `@st.cache_resource` | 1 hour |
| Standings and most Jolpica queries | `@st.cache_data` | 1 hour |
| OpenF1 queries, Wikipedia blurbs, title lists | `@st.cache_data` | 24 hours |
| News feed | `@st.cache_data` | 30 minutes |

## Clearing caches

- **Streamlit caches:** use the app menu's *Clear cache*, or restart the server.
- **FastF1 disk cache:** delete the folder listed in [Getting Started](Getting-Started#where-the-cache-lives).

## Being a good API citizen

Jolpica and OpenF1 are free community services. The TTLs above exist to keep request volume low. If you fork this project, keep caching enabled and avoid tight request loops.