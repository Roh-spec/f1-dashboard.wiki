# Analysis Methodology

How the main derived metrics are computed. Implementations live mainly in `charts.py`.

## Lap selection

Raw laps are filtered before any pace analysis:

- `pick_quicklaps`: removes slow laps (in-laps, out-laps, Safety Car laps)
- A **1.15 × median** threshold removes remaining outliers
- `pick_fastest`: picks each driver's best lap for qualifying comparisons

## Distance-aligned telemetry

Telemetry from two drivers is compared against **distance around the lap (metres)**, not time. Comparing by time drifts after the first braking zone because the cars are never at the same place at the same moment. FastF1's `delta_time` utility provides the aligned delta.

## Micro-sector dominance (track map)

1. Take the P1 and P2 qualifying laps.
2. Split the lap into **25 equal-distance sectors**.
3. Interpolate each driver's elapsed time at the sector boundaries.
4. The driver with the smaller time in a sector "wins" it; the map colors that stretch in their team color.
5. The summary bar reports `N sectors (X%)` per driver.

## Corner telemetry inspector

Using the circuit's corner positions (`circuit_info.corners`), for each corner and driver:

- **Braking onset distance**: where the brake first engages before the corner
- **Apex speed**: minimum speed through the corner
- **Gear** at the apex
- **Throttle pickup**: where throttle application resumes

`compute_corner_telemetry_matrix` assembles these into a table, and the advantage cards summarise who is better where.

## Tyre degradation

- Per compound and stint, lap time is regressed against tyre age.
- **Fuel correction:** about **0.055 s per lap** is added back to account for the car getting lighter, so degradation isn't hidden by fuel burn.
- Output is both an *observed* slope and a *fuel-adjusted* slope (seconds lost per lap of tyre age).

## Thermal cliff detection

A "cliff" lap is flagged when a lap time exceeds the model's predicted pace by more than **0.7 s** on top of expected degradation. This feeds the **pit window matrix** (`get_tyre_strategy_matrix`).

## Qualifying vs race pace

Compares a driver's single-lap qualifying attack with the **median** of their clean race stint laps, to show how much one-lap pace translated into race pace.

## Caveats

- Estimates depend on how many clean laps exist. Short stints or heavy Safety Car periods give noisy slopes.
- The fuel constant (0.055 s/lap) is a generic approximation, not team-specific.
- Pre-2018 telemetry is often incomplete, which limits these analyses.