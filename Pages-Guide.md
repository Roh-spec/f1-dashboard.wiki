# Pages Guide

Navigation is a custom top bar (rendered by `ui.py`); Streamlit's default sidebar navigation is hidden.

## 1. Race Select (`pages/1_Race_Select.py`)

Choose a season and round, and read the **paddock news wire** (RSS headlines from Motorsport.com, RaceFans, and The Race). Choosing a race stores `selected_year`, `selected_race`, and `selected_event` in Streamlit session state so the other pages know what to load.

## 2. Race Analysis (`pages/2_Dashboard.py`)

The main page. For the selected weekend it shows:

- **Session archive ribbon:** how many practice, qualifying, sprint, and race sessions exist (sprint weekends are detected automatically).
- **Circuit intelligence:** GPS track outline with start/finish and corner numbers, track records, and a Wikipedia summary.
- **Weather and incidents:** air/track temperature, humidity, wind, plus Safety Car, VSC, Red Flag, and steward events (OpenF1, mostly 2023+).
- **Session tabs:**
  - *Free Practice*: fastest laps, compounds, gap to P1, lap counts
  - *Sprint / Sprint Qualifying*: classification and podium cards
  - *Qualifying*: Q1/Q2/Q3 tables plus top-3 podium cards
  - *Race*: classification, status, points, gap to leader
- **Qualifying telemetry:** track-map dominance, corner inspector, waveform traces
- **Race intelligence:** tyre strategy timeline, degradation curves, pit window matrix, and a qualifying-vs-race overlay of each top-3 qualifier's fastest laps
- **Championship standings:** WDC and WCC as of the selected round
- Previous / next race buttons for quick stepping through the calendar

## 3. Driver Comparison (`pages/3_Driver_Compare.py`)

Choose a season (this page has its own season selector, independent of Race Select) and two drivers. Shows career dossiers (starts, wins, podiums, points) and a round-by-round **championship points progression** chart (Altair). Arriving from the Racers' Wiki pre-selects Driver A.

## 4. Team Wiki (`pages/4_Team_Wiki.py`)

Season-scoped constructor profiles: team principal, base, debut, race starts, WDC/WCC totals, lineage, and current driver pairing, with team-colored styling.

## 5. Racers' Wiki (`pages/5_Racers_Wiki.py`)

Driver encyclopedia grouped by World Championship tier, with the active grid first. Includes starts, wins, poles, podiums, points, win/podium percentages, and Wikipedia bios.

## Module map for the Race Analysis page

| Module | Responsibility |
|---|---|
| `fps.py` | Free practice tables and cards |
| `qualifying.py` | Qualifying tables, sector dominance, corner telemetry |
| `races.py` | Race results, incidents, tyre intelligence |
| `track_analysis.py` | Circuit map, records, track facts |
| `charts.py` | All Matplotlib plotting and the telemetry calculations behind it |