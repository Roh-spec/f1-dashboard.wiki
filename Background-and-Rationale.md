# Background and Rationale

This page explains **why** each analysis and graph in the dashboard exists, **how** it is computed (with the exact formulas and thresholds used in the code), and **what its limits are**. It also places the project in the context of published motorsport-analytics research.

> **How to read this page.** Each chart section follows the same pattern: *What it shows → Why it matters → How it is computed → Limitations*. Code locations are given so you can check every number against the source. Section 8 lists the full reference list.

---

## 1. The problem this project addresses

Formula 1 produces three kinds of data: **results** (who finished where), **timing** (lap and sector times), and **car telemetry** (speed, throttle, brake, gear, position sampled several times per second). Results answer *who won*. Timing answers *how fast*. Telemetry is the only source that can answer **why**: where on the lap time was gained, how a driver approached a corner, how tyres aged.

The dashboard turns raw telemetry and timing into a small set of standard analyses that engineers and analysts use:

| Question | Analysis | Section |
|---|---|---|
| Who was faster, and where on the lap? | Distance-aligned telemetry, micro-sector dominance | 5.3, 5.4 |
| How did two drivers take the same corner? | Corner inspector | 5.5 |
| How quickly do tyres lose pace? | Degradation curves | 5.6 |
| When should a driver pit? | Cliff detection and stint window | 5.7 |
| What strategies were used? | Tyre strategy timeline | 5.8 |
| How did qualifying pace translate to the race? | Qualifying vs race overlay | 5.10 |
| How did the championship evolve? | Points progression | 5.11 |

In analytics terminology, the project is mainly **descriptive and diagnostic** (what happened and why). It does not predict future races or recommend actions the way a team's strategy software does. That distinction matters when interpreting the pit-window output (Section 5.7).

---

## 2. Literature context

### 2.1 Race simulation and strategy research

Most published motorsport analytics work targets **race strategy**, the question of when to pit and on which tyres.

- **Bekker and Lotz (2009)** presented a discrete-event simulation of a Formula One race that models car failures, passing manoeuvres and pit stops, validated on three 2005 races [5]. It is generally cited as the first race simulation for strategy evaluation.
- **Heilmeier, Graf and Lienkamp (2018)** proposed a lap-wise race simulation including tyre degradation, fuel mass loss, pit stops and overtaking, with parameters chosen so they can be derived from **publicly accessible lap-time data**, demonstrated on the 2017 Abu Dhabi Grand Prix [1]. This is the closest published methodological relative of this project's tyre analysis, because it uses the same kind of public timing data.
- **Heilmeier et al. (2020)** extended this with Monte Carlo methods for probabilistic effects. Their lap-time model adds a base lap time to separate terms for tyre degradation (a function of tyre age and compound), fuel mass, car and driver ability, grid position and pit stops [2]. This additive decomposition is the conceptual basis of Section 5.6.
- **Heilmeier, Thomaser, Graf and Betz (2020)** built a *Virtual Strategy Engineer*, two neural networks trained on 2014–2019 timing data that decide whether a driver pits and which compound to fit. The same paper shows that, for a race without opponents and considering only tyre degradation, the optimal strategy can be found by solving a quadratic optimisation problem [3]. Section 5.7 uses a simplified version of this idea.
- **Heilmeier's doctoral dissertation (2022)** consolidates this work, including linear tyre-degradation models with an intercept and a slope per lap [4].
- More recent work applies learning-based methods: reinforcement learning for GT racing on the Nordschleife [6], and state-space models that treat tyre degradation as a latent quantity observed through noisy lap times while accounting for fuel load [7].

### 2.2 Where this project fits

| Aspect | Research literature | This dashboard |
|---|---|---|
| Goal | Predict and optimise strategy | Explain what happened after the session |
| Tyre model | Simulation inputs; some use ML or state-space | Per-compound **linear** fit on pooled clean laps |
| Fuel effect | Modelled explicitly per kg | A fixed correction constant (Section 5.6) |
| Output | Strategy recommendations | Visual diagnostics and indicative windows |
| Data | Team data or public timing data | Public timing and telemetry only |

The dashboard deliberately adopts the **simplest model the literature treats as a baseline** (linear degradation plus a fuel correction) and exposes it transparently, rather than a black-box predictor.

### 2.3 Telemetry comparison and visual-analytics foundations

- **FastF1** [8] provides the data access layer (timing, laps, car telemetry), and **Jolpica-F1** [9] and **OpenF1** [10] provide results, standings, weather, stints and race-control messages.
- Chart design follows long-standing principles from graphical-perception research: Cleveland and McGill ranked **position along a common scale** as the most accurately perceived visual encoding [13]. Tufte argues for maximising the data-to-ink ratio [14], and Few gives dashboard-specific guidance [15]. Section 6 maps these to concrete design choices.
- Robust statistics motivate median-based filtering: Leys et al. show that median-based outlier rules are more reliable than mean and standard-deviation rules [16].

---

## 3. Notation

| Symbol | Meaning |
|---|---|
| $t_{d,l}$ | Lap time of driver $d$ on lap $l$ (seconds) |
| $a$ | Tyre age in laps (`TyreLife`) |
| $s$ | Distance along the lap (metres) |
| $D$ | Usable lap distance (metres) |
| $N$ | Number of micro-sectors ($N=25$) |
| $v(s)$ | Speed at distance $s$ (km/h) |
| $\hat k,\ \hat b$ | Fitted slope (s/lap) and intercept (s) of the degradation line |
| $\gamma$ | Fuel effect (seconds of lap time per kg of fuel) |
| $\beta$ | Fuel burned per lap (kg/lap) |
| $P$ | Time lost in a pit stop (seconds) |
| $\tilde x$ | Median of $x$ |

---

## 4. Data preparation (applies to everything downstream)

*Implemented in `charts.py` (`_pick_quicklaps`, `_pick_fastest`, and the filters inside the tyre functions).*

Raw lap tables include laps that say nothing about normal pace: in-laps, out-laps, laps under Safety Car or yellow flags, and lap-1 starts. Feeding them into a regression would bias every slope.

**Clean racing laps.** For degradation and pit-window analysis, a lap $(d,l)$ is kept only if

$$
\mathcal{C}=\{(d,l):\ \text{TrackStatus}_{d,l}=\text{"1"}\ \wedge\ \text{PitIn}_{d,l}=\varnothing\ \wedge\ \text{PitOut}_{d,l}=\varnothing\ \wedge\ t_{d,l}\neq\varnothing\}
$$

`TrackStatus == "1"` means the track was clear for the *whole* lap, so any lap with even a brief yellow is excluded.

**Per-compound outlier trimming.** For each compound $c$ with at least 10 clean laps, let $\tilde t_c$ be the median clean lap time. Keep only laps within a fixed window:

$$
|t - \tilde t_c| \le 3.5\ \text{s}
$$

and require at least 8 laps to remain, otherwise the compound is skipped.

**Quick-lap fallback.** Where FastF1's own `pick_quicklaps` is unavailable and at least 5 laps exist, a lap is kept if $t \le 1.15\,\tilde t$.

**Fastest lap.** `pick_fastest` selects each driver's single best lap for qualifying comparisons. When it is unavailable, the code uses the minimum valid lap time.

**Why medians?** The median has a 50% breakdown point (half the data can be corrupted before it moves arbitrarily), whereas the mean has a 0% breakdown point. A single Safety Car lap 30 seconds slow barely moves a median but would drag a mean visibly. This is the standard argument for median-based outlier handling [16].

**Limitation.** The ±3.5 s window is a fixed heuristic, not adaptive to circuit lap length. A scale-aware rule (for example, median absolute deviation) would be more principled and is a possible improvement.

---

## 5. The graphs, one by one

### 5.1 Position chart (lap-by-lap track positions)

*Implemented in `charts.plot_driver_positions`.*

**What it shows.** Each driver's race position on every lap, one line per driver in team colour, with the y-axis inverted so P1 is at the top.

**Why it matters.** It makes the race narrative readable at a glance: overtakes are line crossings, pit stops are brief drops, Safety Car restarts bunch the lines together.

**How.** Plots `Position` against `LapNumber`, dropping laps with missing positions.

**Limitations.** Position during pit-stop cycles is temporarily distorted, because a driver in the pits drops back while others pit later.

---

### 5.2 Race pace trace

*Implemented in `pages/2_Dashboard.py`.*

**What it shows.** The field's typical lap time for every lap of the race, with incident markers overlaid.

**How.**

$$
\tilde t_l=\mathrm{median}_{d}\left(t_{d,l}\right)\qquad\qquad \text{Median Race Pace}=\mathrm{median}_{l}\left(\tilde t_l\right)
$$

**Why a median across drivers.** Pit laps and a few lapped cars are outliers on any given lap. The median ignores them, so the line mostly reflects *the pack*. Safety Car and VSC periods still show up as clear spikes, which is why the incident overlay lines up with the trace.

**Limitation.** It describes the field, not any one driver, and mixes cars on different tyre ages and strategies.

---

### 5.3 Waveform telemetry (distance-aligned traces)

*Implemented in `charts.plot_top_2_telemetry` and `charts.plot_driver_telemetry_comparison`.*

**What it shows.** Five stacked panels with a shared x-axis: speed, throttle, brake (on/off), gear, and cumulative time delta, for two laps.

**Why distance and not time.** Suppose driver A is slightly faster than driver B. At the same elapsed time $t$, A has travelled further, so $s_A(t)>s_B(t)$. A time-aligned overlay would compare A *after* a corner with B *before* it. Plotting against distance compares both drivers **at the same point on the track**, which is what "who braked later into Turn 1?" requires.

**Time delta.** For a reference lap and a comparison lap, the delta along the reference distance axis is

$$
\Delta t(s)=t_{\text{cmp}}(s)-t_{\text{ref}}(s)
$$

so a **negative** value means the compared lap has reached that point sooner (FastF1's own example labels its delta axis this way). The delta curve's *slope* is the useful part: where it falls, the compared lap is gaining time, and where it rises, it is losing time.

**Important limitation.** FastF1's documentation states that `delta_time` is **deprecated since version 3.0.0**, describes the result as "not actually very accurate", and advises verifying it against sector-time differences [8]. Treat the delta panel as a *qualitative guide to where* time is gained or lost, not as a precise measurement. The speed, throttle, brake and gear panels do not depend on that function.

**Other limitations.** Brake data is binary (on/off) in the source feed, so brake pressure and trail-braking cannot be seen. Telemetry is sampled at a finite rate and resampled, which smooths very short events.

---

### 5.4 Micro-sector dominance map

*Implemented in `charts.plot_micro_sector_dominance`.*

**What it shows.** A top-down circuit outline, split into 25 equal-length stretches, each coloured by which of two drivers was faster through it.

**Why it matters.** The official three timing sectors are too coarse to show where a lap was won. This map localises the advantage: for example, "Driver 1 gains in the fast section, Driver 2 gains under braking and traction".

**How.**

1. Take each driver's fastest lap and its telemetry (distance $s$ and elapsed time $t$).
2. Use a common usable distance $D=\min(D_1,D_2)$ and define $N+1=26$ boundaries:

$$
s_k=\frac{k}{N}\,D,\qquad k=0,1,\dots,N
$$

3. Linearly interpolate each driver's elapsed time at every boundary:

$$
t(s_k)=t_j+\big(s_k-s_j\big)\,\frac{t_{j+1}-t_j}{s_{j+1}-s_j},\qquad s_j\le s_k\le s_{j+1}
$$

4. The time spent in sector $k$ is a difference of boundary times:

$$
\tau_k=t(s_{k+1})-t(s_k)
$$

5. The sector winner is the driver with the smaller $\tau_k$. Exact ties go to Driver 1.
6. The summary bar reports each driver's share:

$$
\text{share}_i=\frac{n_i}{N}\times 100\%,\qquad n_i=\#\{k:\ i\text{ wins sector }k\}
$$

**Sector length.** $\ell=D/N$. On a 5.4 km lap this is about 216 m.

**A useful sanity property.** Because boundary times telescope, the sum of per-sector differences equals the total time difference over $[0,D]$:

$$
\sum_{k=0}^{N-1}(\tau_{1,k}-\tau_{2,k})=\big(t_1(D)-t_1(0)\big)-\big(t_2(D)-t_2(0)\big)
$$

This gives a built-in cross-check against the official lap-time gap (see Section 7).

**Why 25?** It is a resolution trade-off. Fewer sectors hide detail. More sectors make each $\tau_k$ very small, so measurement noise (a few hundredths of a second) can decide the winner. Twenty-five gives roughly 150–250 m per sector on most circuits, which is long enough for the difference to rise above noise.

**Limitations.**
- A **sector count is not a time gap.** A driver can win 20 of 25 sectors and still lose the lap by winning the other 5 by more. The share bar shows *consistency of advantage*, not *magnitude*.
- Sectors are equal-length, not aligned to corners, so a corner can be split across two sectors.
- The track outline is drawn from Driver 1's GPS positions only.
- Telemetry `Distance` is derived (integrated) rather than directly measured, so small offsets between two laps can accumulate.
- It compares exactly one lap per driver, so tyre age, fuel and track evolution are not controlled.

---

### 5.5 Corner telemetry inspector

*Implemented in `charts.compute_corner_telemetry_matrix`.*

**What it shows.** A table with, for each numbered corner: apex speed for both drivers, the speed difference, the gear at the apex, how far before the apex each driver started braking, and which driver has the advantage.

**Why these quantities.**
- **Apex (minimum) speed** is a direct readout of how much cornering grip and confidence the driver used. For a flat corner of radius $r$ with tyre friction coefficient $\mu$, the grip-limited speed is

$$
v_{\max}=\sqrt{\mu\,g\,r}
$$

  and with aerodynamic downforce (lift coefficient $C_L$, frontal area $A$, air density $\rho$, car mass $m$) it becomes

$$
v_{\max}^{2}=\frac{\mu\,g\,r}{1-\frac{\mu\,\rho\,C_L\,A\,r}{2m}}
$$

  This is textbook vehicle dynamics [17] and is shown here only to explain why apex speed is informative: downforce raises cornering speed. The dashboard does not compute these formulas. It reads the measured minimum speed.
- **Braking-point distance** shows commitment. Braking later gains time on the straight but risks a compromised entry.
- **Gear at apex** hints at engine and traction strategy.

**How.** For each corner at track distance $d_c$ (from FastF1 circuit info):

$$
v_{\text{apex}}=\min_{\,s\in[\,d_c-70,\ d_c+50\,]}\ v(s)
$$

$$
b=d_c-s_{\text{brake}},\qquad s_{\text{brake}}=\min\{\,s\in[\,d_c-250,\ d_c\,]:\ \text{Brake}(s)>0\,\}
$$

$$
\Delta v=v_{\text{apex},1}-v_{\text{apex},2}
$$

The **advantage** goes to the driver with the higher apex speed ($\Delta v>0$ favours Driver 1, $\Delta v<0$ favours Driver 2). The advantage cards count how many corners each driver wins.

**Limitations.**
- The windows ($-70/+50$ m for the apex, $250$ m for braking) are fixed, so they suit medium-speed corners better than very long or very short ones.
- **Higher apex speed does not always mean a faster lap.** A driver who sacrifices apex speed for a better exit can gain more on the following straight. The table scores entry and apex only.
- Braking distance is computed only if the brake channel is active in the window, otherwise it shows "-".
- Throttle pick-up timing is not currently part of the table (the throttle trace is available in the waveform panel, Section 5.3).

---

### 5.6 Tyre degradation curves

*Implemented in `charts.plot_tyre_degradation_curves`.*

**What it shows.** Lap time against tyre age for each compound, with a fitted trend line and its slope in seconds per lap.

**Why it matters.** Tyre degradation is the main driver of race strategy: it decides how long a stint can last and how large a gap between compounds is worth a pit stop.

**Model.** Following the additive lap-time decomposition used in the literature [2], a lap time is a base time plus a tyre term plus a fuel term. For a single compound with linear wear:

$$
t(l)=t_{\text{base}}+k_{\text{wear}}\cdot a(l)+\gamma\cdot m_{\text{fuel}}(l)+\varepsilon
$$

with fuel mass falling linearly as $m_{\text{fuel}}(l)=m_0-\beta\,l$.

**Fitting.** For each compound, the code fits an ordinary least-squares line of lap time against tyre age on the cleaned laps from Section 4 (NumPy `polyfit`, degree 1):

$$
\hat k=\frac{\sum_i (a_i-\bar a)(t_i-\bar t)}{\sum_i (a_i-\bar a)^2},\qquad
\hat b=\bar t-\hat k\,\bar a
$$

$\hat b$ is the fitted lap time at tyre age zero (reported as **Base Pace**) and $\hat k$ is the **observed