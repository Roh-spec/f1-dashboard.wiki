# Roadmap

Planned work, taken from the project README. Nothing here is guaranteed or time-boxed.

## Telemetry and visualisation
- [ ] **Cockpit HUD playback:** virtual steering wheel with lap scrubber, RPM LEDs, gear, throttle/brake bars, DRS and ERS status
- [ ] **Radar telemetry and delta analyser:** polar radar of driving characteristics, plus continuous delta-time traces along the lap
- [ ] **Command palette:** `Ctrl/Cmd+K` jump-to for seasons, races, drivers, with fuzzy search
- [ ] **Tyre wear circuit overlay:** predicted degradation zones and pit crossover deltas on the map

## Infrastructure
- [ ] **Remote cache bootstrap:** preload yearly FastF1 cache archives from Hugging Face storage to cut cold starts on hosted deployments
- [ ] **Offline cache warmer** (`scripts/warm_cache.py`): pre-fetch new Grand Prix data outside user sessions
- [ ] **Data layer split:** break `sessions.py` into `fastf1_loader.py`, `ergast_client.py`, `openf1_client.py`, `wikipedia_client.py`, `news_client.py`
- [ ] **Move CSS** from `ui.py` to `assets/styles.css`
- [ ] **Dynamic calendar handling:** detect completed vs upcoming rounds and default to the latest completed race

## Ideas welcome
Open an [issue](https://github.com/Roh-spec/f1-dashboard/issues) to suggest features.