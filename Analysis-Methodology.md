# Analysis Methodology

This page is the **precise specification** of every calculation in the dashboard: inputs, steps, constants, and the conditions under which an analysis is skipped. Every value here is read from the source code.

> For the reasoning behind each analysis, the research context, and worked examples, see [Background and Rationale](Background-and-Rationale). If you change a constant in the code, update the table in Section 1.

---

## 1. Parameter reference

| Constant | Value | Used in | Purpose |
|---|---|---|---|
| Clean-lap track status | `"1"` | `charts.py` (tyre functions) | Keep only laps with a clear track for the whole lap |
| Pit in / pit out | must be empty | `charts.py` (tyre functions) | Exclude in-laps and out-laps |
| Minimum laps per compound | 10 | `charts.py` (tyre functions) | Skip compounds with too little data |
| Outlier window | ±3.5 s around the compound median | `charts.py` (tyre functions) | Trim slow or fast outliers |
| Minimum laps after trimming | 8 | `charts.py` (tyre functions) | Skip compounds that become too sparse |
| Quick-lap fallback | 1.15 × median | `charts._pick_quicklaps` | Used when FastF1's `pick_quicklaps` is unavailable (needs 5 or more laps) |
| Micro-sector count | 25 | `charts.plot_micro_sector_dominance` | Number of equal-distance sectors |
| Minimum telemetry rows per lap | 50 | micro-sector map | Skip if telemetry is too sparse |
| Minimum usable distance | 500 m | micro-sector map | Skip if the distance range is invalid |
| Apex speed window | apex − 70 m to apex + 50 m | `charts.compute_corner_telemetry_matrix` | Where to look for minimum speed |
| Braking search window | apex − 250 m to apex | corner matrix | Where to look for first brake application |
| Fuel adjustment | 0.055 s per lap | `charts.get_tyre_strategy_matrix` | Added to the observed slope |
| Cliff threshold | 0.7 s | tyre strategy matrix | Residual above the linear fit that marks a cliff |
| Cliff search range | last 7 tyre ages, starting no lower than age 10 | tyre strategy matrix | Ages examined for the cliff |
| Stint window | cliff − 5 to cliff + 1 | tyre strategy matrix | Lower bound 8, upper bound the maximum observed age |

Results of the corner matrix and the tyre matrix are cached in memory for the running process, keyed by session name, event name, and (for corners) the two drivers.

---

## 2. Lap selection and cleaning

### 2.1 Clean racing laps (tyre analysis)

A lap $(d,l)$ of driver $d$ on lap $l$ is kept when:

$$
\text{TrackStatus}_{d,l}=\text{"1"}\ \wedge\ \text{PitIn}_{d,l}=\varnothing\ \wedge\ \text{PitOut}_{d,l}=\varnothing\ \wedge\ t_{d,l}\neq\varnothing
$$

A lap with even a brief yellow flag has a status other than `"1"` and is excluded.

### 2.2 Per-compound trimming

For each compound $c$ with at least 10 clean laps, let $\tilde t_c$ be the median clean lap time. Keep laps with

$$
|t-\tilde t_c|\le 3.5\ \text{s}
$$

If fewer than 8 laps remain, the compound is skipped. Compounds are processed in the order Soft, Medium, Hard, Intermediate, Wet.

### 2.3 Quick laps and fastest laps (qualifying and pace helpers)

- `_pick_quicklaps` uses FastF1's `pick_quicklaps` when it works. Otherwise, if there are at least 5 valid laps, it keeps laps with $t\le 1.15\,\tilde t$.
- `_pick_fastest` uses FastF1's `pick_fastest` when it works. Otherwise it takes the minimum valid lap time.

---

## 3. Distance-aligned waveform telemetry

*Functions: `plot_top_2_telemetry`, `plot_driver_telemetry_comparison`.*

**Inputs:** the fastest lap of each of two drivers (or the fastest qualifying lap and fastest race lap for one driver).

**Steps:**

1. Load telemetry for both laps.
2. Call `fastf1.utils.delta_time(reference_lap, compare_lap)`, which returns a delta series along the reference lap's distance axis, plus the two telemetry tables resampled consistently.
3. Plot Speed, Throttle, Brake (shown as ON/OFF), Gear, and the delta, all against distance on a shared x-axis.

The delta is

$$
\Delta t(s)=t_{\text{cmp}}(s)-t_{\text{ref}}(s)
$$

so a negative value means the compared lap reached that point sooner (this follows the sign convention in FastF1's own example).

**Accuracy note:** FastF1 documents `delta_time` as deprecated since version 3.0.0 and not very accurate, and advises checking it against sector-time differences. The delta panel is a guide to *where* time changes hands, not a precise measurement.

**Skipped when:** either driver has no valid fastest lap, or the delta calculation fails (an information message is shown instead).

---

## 4. Micro-sector dominance

*Function: `plot_micro_sector_dominance`.*

**Inputs:** the fastest lap telemetry (distance $s$ and elapsed time $t$) for two drivers.

**Steps:**

1. Drop rows with missing values. Require at least 50 rows per lap.
2. Set the usable distance $D=\min(D_1,D_2)$ and require $D>500$ m.
3. Define $N=25$ sectors with boundaries

$$
s_k=\frac{k}{N}D,\qquad k=0,1,\dots,N
$$

4. Interpolate each driver's elapsed time at every boundary (NumPy `interp`, piecewise linear).
5. Time in sector $k$:

$$
\tau_k=t(s_{k+1})-t(s_k)
$$

6. Sector winner: the driver with the smaller $\tau_k$. **Exact ties go to Driver 1.**
7. Each driver's share:

$$
\text{share}_i=\frac{n_i}{N}\times100\%
$$

8. The circuit outline is drawn from **Driver 1's GPS positions** (rotated by the circuit's rotation angle), and each sector's stretch is coloured with the winner's team colour. If both drivers share a team colour, Driver 2 is switched to white (or amber if Driver 1 is white).

**Check:** because boundary times telescope, $\sum_k(\tau_{1,k}-\tau_{2,k})$ equals the difference in total elapsed time over $[0,D]$.

**Meaning of the output:** the share counts how many sectors a driver won, not by how much. A driver can win most sectors and still lose the lap.

---

## 5. Corner telemetry inspector

*Function: `compute_corner_telemetry_matrix`.*

**Inputs:** fastest lap telemetry for two drivers and the circuit's corner table (`circuit_info.corners`, each corner having a track distance $d_c$).

**For each corner, per driver:**

Apex speed (minimum speed in the window) and the gear at that moment:

$$
v_{\text{apex}}=\min_{\,s\in[\,d_c-70,\ d_c+50\,]}\ v(s)
$$

Braking onset distance, measured from the first sample with the brake on in the 250 m before the apex:

$$
b=d_c-s_{\text{brake}},\qquad s_{\text{brake}}=\min\{\,s\in[\,d_c-250,\ d_c\,]:\ \text{Brake}(s)>0\,\}
$$

Speed difference and advantage:

$$
\Delta v=v_{\text{apex},1}-v_{\text{apex},2}
$$

- $\Delta v>0$: advantage to Driver 1
- $\Delta v<0$: advantage to Driver 2
- $\Delta v=0$: tie

The result also counts how many corners each driver wins.

**What the table contains:** apex distance, apex speed for each driver, speed difference, gear at the apex, braking distance for each driver, and the advantage. It does **not** compute throttle pick-up. The throttle trace is available in the waveform panels (Section 3).

**Skipped when:** no corner table is available, or a corner's window has no telemetry for either driver (that corner is omitted). If braking is never detected in the window, the braking cell shows "-".

---

## 6. Tyre degradation curves

*Function: `plot_tyre_degradation_curves`.*

**Inputs:** the race lap table with `Compound`, `TyreLife`, `LapTime`, `TrackStatus`, `PitInTime`, `PitOutTime`.

**Steps** (per compound, after the cleaning in Section 2):

1. Let $a_i$ be tyre age and $t_i$ lap time in seconds.
2. Fit a degree-1 least-squares line (NumPy `polyfit`):

$$
\hat k=\frac{\sum_i (a_i-\bar a)(t_i-\bar t)}{\sum_i (a_i-\bar a)^2},\qquad
\hat b=\bar t-\hat k\,\bar a
$$

3. Plot the scatter of laps and the fitted line, labelled with $\hat k$ in s/lap.
4. Return, per compound: base pace $\hat b$ (fitted lap time at tyre age 0), degradation rate $\hat k$, the maximum tyre age, and the number of laps used.

**Important properties:**

- The fit is **linear** and **pooled** across all drivers and stints of that compound.
- The plotted line and points are the **observed** values. The fuel adjustment below is applied only to the reported figure in the strategy matrix.

---

## 7. Fuel adjustment, cliff detection, and stint window

*Function: `get_tyre_strategy_matrix`.*

### 7.1 Fuel-adjusted wear

As fuel burns off, laps get faster, which masks wear. The matrix adds a fixed correction to the observed slope:

$$
\text{Fuel-Adj Wear}=\hat k_{\text{obs}}+0.055
$$

The value 0.055 s/lap is a generic approximation (roughly 0.03 s per kg of fuel times about 1.8 kg burned per lap). It is not fitted per race, and it assumes a race without refuelling.

### 7.2 Cliff onset

Let $L$ be the maximum tyre age observed for the compound and $\bar t(a)$ the median clean lap time at tyre age $a$. For each age $a$ from $\max(10,\,L-6)$ up to $L$:

$$
r(a)=\bar t(a)-\big(\hat b+\hat k\,a\big)
$$

The cliff lap is the **first** age with $r(a)>0.7$ s. If no age qualifies, the cliff defaults to $L$.

### 7.3 Stint window

$$
\big[\ \max(8,\ \text{cliff}-5),\ \ \min(L,\ \text{cliff}+1)\ \big]
$$

### 7.4 Output columns

| Column | Meaning |
|---|---|
| Compound | Tyre compound |
| Base Pace | $\hat b$ formatted as `m:ss.mmm` |
| Observed Deg | $\hat k$ in s/lap |
| Fuel-Adj Wear | $\hat k+0.055$ in s/lap |
| Stint Window | Indicative range of tyre ages (Section 7.3) |
| Cliff Onset | The detected cliff lap |
| Laps Logged | Laps used in the fit |

**What the window is:** a descriptive range of tyre ages that the pooled data suggests were usable before performance dropped. It is **not an optimal pit lap**. Real pit decisions also depend on pit-loss time, traffic, Safety Car timing, and tyre-allocation rules.

---

## 8. Pace traces and the qualifying vs race overlay

### 8.1 Race pace trace

For every lap number, the line shows the median lap time across all drivers, and the headline metric is the median of that series:

$$
\tilde t_l=\mathrm{median}_{d}\left(t_{d,l}\right)\qquad\qquad \text{Median Race Pace}=\mathrm{median}_{l}\left(\tilde t_l\right)
$$

### 8.2 Qualifying vs race overlay

For each of the top three qualifiers (selectable by driver), the fastest qualifying lap and the fastest race lap are compared with the same procedure as Section 3. The panels are Speed, Throttle, Brake, Gear and a delta labelled "Δ Qualifying − Race".

This overlay compares **two single laps**. It does not use stint medians and does not describe average race pace. If no Qualifying (or Sprint Qualifying) session, or no Race (or Sprint) session, can be loaded, an "insufficient data" message is shown.

---

## 9. Championship progression

*Function: `get_driver_championship_progression`.*

For each round $r$ of the season, the code reads the driver's official standings points from Jolpica:

$$
P_d(r)=\text{points shown in the standings after round } r
$$

If a round has no entry, the previous value is carried forward. If standings are unavailable, it falls back to a cumulative sum of per-race points:

$$
P_d(r)=\sum_{i=1}^{r}p_{d,i}
$$

The gap between two drivers after round $r$ is $P_1(r)-P_2(r)$.

---

## 10. When an analysis is skipped

The dashboard prefers showing a message over crashing. Typical reasons a chart is empty:

| Situation | Effect |
|---|---|
| No lap or telemetry data for the session | Information message in place of the chart |
| Fewer than 50 telemetry rows per lap, or usable distance of 500 m or less | Micro-sector map skipped |
| No circuit corner table | Corner inspector skipped |
| No `Compound` or `TyreLife` columns, or too few clean laps | Degradation curves and strategy matrix skipped |
| A compound with fewer than 10 clean laps (or fewer than 8 after trimming) | That compound is omitted |
| Season before 2018 | Telemetry and compound data are often incomplete |

See also: [Data Sources and Caching](Data-Sources-and-Caching) and [Troubleshooting](Troubleshooting).