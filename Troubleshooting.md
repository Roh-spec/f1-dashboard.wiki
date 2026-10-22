# Troubleshooting

## The first load of a race is very slow
Expected. FastF1 downloads several MB of telemetry the first time. Later loads of the same session read from the on-disk cache.

## "No data" or empty charts for an older season
Telemetry before 2018 is often incomplete (missing brake, gear, or tyre data). Try 2018 or later.

## The time-delta panel disagrees with the official gap
The delta panels use FastF1's `delta_time`, which FastF1 documents as deprecated and not very accurate. Treat it as a guide to where time is won or lost, and check exact gaps against official sector times. See [Analysis Methodology](Analysis-Methodology#3-distance-aligned-waveform-telemetry).

## Standings look out of date right after a race
Jolpica can lag shortly after a Grand Prix finishes. Wait a little and refresh (results are cached for up to an hour; clear the Streamlit cache to force it).

## `ModuleNotFoundError`
Reinstall dependencies inside your virtual environment:
```bash
pip install -r requirements.txt
```
Confirm the venv is active and `python --version` is 3.10+.

## Corrupted or stale cache errors from FastF1
Close the app, delete the FastF1 cache folder (see [Getting Started](Getting-Started#where-the-cache-lives)), and relaunch.

## Network or rate-limit errors
Wait a minute and retry. Check that your network allows requests to `api.jolpi.ca`, `api.openf1.org`, and `en.wikipedia.org`.

## Fonts or styling look wrong
The design uses Google Fonts (Titillium Web, JetBrains Mono, Inter). Without internet access, browsers fall back to system fonts.

## Weird behaviour after editing code
`app.py` reloads `ui` and `sessions` on each run. If something still looks stale, stop and restart `streamlit run app.py`.

## Still stuck?
[Open an issue](https://github.com/Roh-spec/f1-dashboard/issues) with the season and round, what you expected, and the full traceback.