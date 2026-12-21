# Vélib’ Métropole Station Regulation — Executive Scientific Summary

> **Statistical Case Study in Urban Mobility, Operations Research & Incentive Design**
> **Authors:** Manon Roux--De Oliveira, Clarence Bosser, Gaétan Lagathu
> **Institution:** BSc in Statistics (*Licence Sciences des Données / Statistiques*), Université Bretagne Sud
> **Full Documentation:** [Full English Report Translation](REPORT_EN.md) · [Original French Report (53 pp. with figures)](etude_de_cas_velib.pdf)

---

## 1. Context & Problem Statement

**Vélib’ Métropole** is the world’s leading public bike-sharing system, accounting for more than **140 million kilometers ridden annually** across the Greater Paris region (*Île-de-France*). Despite its scale, the network suffers from persistent structural imbalances: directional commuter flows repeatedly saturate destination stations while draining residential and transit-hub origin stations. These imbalances are compounded by mechanical wear, vandalism, out-of-station bike abandonment, urban road congestion, and a finite redistribution fleet of **80 vehicles** (carrying **6 to 15 bikes** each).

**Core Research Question:**
*How can statistical analysis of station-level usage, directional demand flows, and maintenance logistics inform an optimized station regulation strategy that accounts for real-world fleet capacity and operational constraints?*

---

## 2. Dataset & Scope

The study investigates the complete operational lifecycle of a Vélib’ bicycle—from user trip and potential abandonment to inter-station rebalancing, workshop maintenance, and network re-injection—across two contrasting demand regimes:

| Dimension | Scope |
| :--- | :--- |
| **Spatial coverage** | **1,443 stations** across Vélib’ Métropole + **2 maintenance workshops** (Alfortville and Villeneuve-la-Garenne) |
| **Temporal coverage** | **February 2023** (low-demand winter baseline) and **June 2023** (high-demand summer peak) |
| **Data sources** | Minute-by-minute station occupancy logs, inter-station regulation transfers, user trip records (timestamps, O–D stations, distance, duration, coordinates), abandoned-bike reports, workshop pickup/drop-off logs, and truck fleet inventory |
| **Toolchain** | **R** (`tidyverse` — `dplyr`, `tidyr`, `ggplot2`), survival analysis (**Kaplan–Meier**), hypothesis testing (**Welch’s *t*-test**), spatial corridor mapping, and **Vehicle Routing Problem (VRP)** capacity modeling |

Data integrity checks verified non-negative stock levels, exact consistency between total bike counts and the sum of electric (**VAE**) and mechanical (**VM**) bikes, coordinate bounds within the study perimeter, and removal of invalid records (e.g., illogical self-transfers, zero-distance/zero-duration trips, and a February 19 reporting anomaly adjusted to a 27-day baseline for hypothesis testing).

---

## 3. Methodology

To move logically from field symptoms to root causes and physical constraints, the study is structured into **three complementary analytical pillars**:

1. **Pillar 1 — Diagnosis: Network State & Direct Regulation**
   - Defines a binary **station crisis indicator**: time spent completely empty (`0` bikes available, blocking departures) or completely saturated (`0` free docks, blocking returns).
   - Evaluates daily occupancy profiles using both means and robust dispersion statistics (**median and interquartile range, IQR**) to avoid the "trap of averages."
   - Quantifies stock longevity after truck restocking using **Kaplan–Meier survival analysis**.
   - **Inter-month gap correction:** Because the dataset contains an approximately **2,000-hour observation gap** between February and June 2023, running a naive survival estimator would treat that interval as a single continuous survival cycle and severely overestimate stock longevity. Survival cycles were therefore computed **independently within each study month**, ensuring every cycle starts and ends inside an observed window.

2. **Pillar 2 — Root Cause: User Demand & Mobility Behavior**
   - Normalizes hourly and day-of-week trip volumes by the number of observed days to enable valid February-vs.-June comparisons.
   - Constructs a **mean daily net flow indicator** per station ($\text{mean daily arrivals} - \text{mean daily departures}$) to classify structurally deficit vs. surplus stations.
   - Maps recurring **origin–destination mobility corridors** (`carte_compare.html`) and spatial clusters of **abandoned bikes** (`carte_abandon.html`).

3. **Pillar 3 — Physical Limits: Maintenance, Fleet Capacity & VRP**
   - Benchmarks total daily maintenance movements (deposits + pickups, since every handled bike consumes operator time and vehicle capacity) against the single-rotation fleet threshold of **687 bikes/day**.
   - Tests the seasonal workload shift using **Welch’s two-sample *t*-test**.
   - Segments stations by daily movement volume (`1–2`, `7–15`, `>15` bikes/day) to assess fleet mix suitability (**22 six-bike trucks** vs. 15-bike carriers).
   - Assigns each station to its nearest workshop (Alfortville or Villeneuve-la-Garenne) to model **VRP deadhead mileage, rotation counts, and driving-time saturation**.

---

## 4. Key Quantitative Findings

| Analytical Pillar | Metric / Finding | Quantitative Evidence |
| :--- | :--- | :--- |
| **Network Crises** | Network-wide unavailability | **5.3%** of stations empty **>7.5%** of the time vs. **0.1%** full **>7.5%** of the time |
| **Network Crises** | Worst "Desert" & "Wall" stations | *Damrémont–Caulaincourt*: empty **16.54%** of the time (~**4 h/day**); *Chateau*: full **9.39%** of the time (**>2 h/day**) |
| **Seasonality of Crisis** | Stations in crisis (>5% empty / saturated) | Empty: **209** (Feb) → **221** (June); Saturated: constant at **8** stations — proving a structural rather than purely seasonal failure |
| **Survival Analysis** | Stock longevity after restocking | Mean survival of **3.7–4.9 h** at critical hubs (*Ménilmontant–Pelleport*, *Square des Saint-Simoniens*); **Kaplan–Meier median < 1h30 (<90 min)** at *Damrémont–Caulaincourt*, with **25%** survival at 4 h (**56** surviving stocks out of **221** restockings) |
| **Timing Asynchrony** | Truck intervention case study (June 18) | **13 bikes** dropped at ~**10:30 PM** survived ~**10 h** overnight only due to low nighttime demand, then drained back to **0 bikes by 8:30 AM** |
| **Demand & Abandonment** | Commuter peaks & dormant capacity | Sharp weekday peaks (**Tue–Fri**, lowest on **Sunday**) at **8–9 AM** and **6–7 PM** (also noted **5:00–6:30 PM** in synthesis); **>1,300 abandoned bikes** reported in just 2 months |
| **Maintenance Surge** | Daily handled volume (deposits + pickups) | **687 bikes/day** in Feb (**394** deposits + **293** pickups, matching exact 1-rotation capacity) → **973 bikes/day** in June (**524** deposits + **449** pickups, **+39%**) |
| **Statistical Significance** | Welch’s *t*-test (27-day adjusted Feb baseline) | **683 bikes/day** (Feb) → **972 bikes/day** (June, **+42%**); **$p = 1.55 \times 10^{-6}$**; **95% CI** lower bound **> +183 bikes/day** |
| **Fleet Mix Mismatch** | Station volume granularity | **96%** of stations (**1,325/1,380**) need only **1–2 bikes/day** in Feb (**99%** fit 6-bike trucks; 15-bike trucks run **80% empty**); in June, **7–15 bike** stations rise **+57%** and **3 stations** exceed **15 bikes/day** (**14** heavy-load stations total) |
| **VRP & Time Asphyxiation** | Fleet capacity vs. spatial routing | Only **22** six-bike trucks available vs. **30** needed in June; **+20.4%** total distance; **+32%** operational time (**4,721 h → 6,225 h**), of which **60% (3,794 h)** is pure driving; **~7,590** monthly rotations (**1.4 rotations/day**); Alfortville workshop absorbs **>17,000** June movements (**+48%**, **7 km** mean distance) |

### Key Analytical Insights

- **Empty stations dominate over full stations:** Stockouts are far more prevalent than dock saturation. At *Damrémont–Caulaincourt*, the IQR between **8:00 AM and 4:00 PM** collapses onto zero—proving that daytime unavailability is a daily structural certainty, while nighttime stock fluctuates wildly (median ~**3 bikes**, swinging between **0** and **8**), preventing reliable truck scheduling.
- **Manual truck rebalancing is an asynchronous "IV drip":** Direct regulation cannot keep pace with stations drained in under 90 minutes. Furthermore, maintenance logistics are increasingly consumed by **electric bikes (VAE)** due to heavier mechanical wear, electronic sensitivity, and continuous battery-swap rotations.
- **Predictable origin–destination imbalances:** Deficit stations (*Gare de Lyon–Roland Barthes*, *Enghien–Faubourg Poissonnière*, *Lamarck–Saint-Ouen*, *Navier–Épinettes*) and surplus sinks (*Gambetta–Saint Fargeau*, *Belleville–Pyrénées*, *Pré Saint-Gervais–Lilas*, *Gambetta–Père Lachaise*) follow stable commuting corridors, making targeted behavioral intervention feasible.

---

## 5. Incentive-Based Self-Regulation Proposal & Reward-Exploitation Risks

Because centralized logistics hit a hard physical ceiling in June, the study proposes **decoupling roles** between heavy logistics and user-driven rebalancing:

- **Axis 1 — Specialized Heavy Logistics:** Dedicate **15-bike trucks** exclusively to technical maintenance, VAE handling, and the **14** highest-volume stations; deploy agile **6-bike trucks** on optimized nighttime routes to recover abandoned bikes ("dormant capacity") and serve the remaining **1,344** low-volume stations.
- **Axis 2 — Incentive-Based Community Self-Regulation:**
  - **"Early Bird" bonuses (6:00–8:00 AM):** Rewarding users for dropping bikes at chronically empty "Desert" stations before the morning rush. Simulation on *Damrémont–Caulaincourt* shows that an early injection of just **5 bikes at 7:00 AM** maintains a viable stock (~**6 bikes** on average) throughout the entire **8:00 AM–4:00 PM** window—outperforming a late-night truck drop of **13 bikes** because **timing outweighs volume**.
  - **"Regulation Bridges" (*Ponts de régulation*):** Dynamic in-app incentives guiding riders from saturated "Wall" stations (e.g., *Chateau*) to nearby "Desert" stations (e.g., *Damrémont–Caulaincourt*) along recurring corridors.
  - **Tiered reward design:** Loyalty points toward a free subscription month for regular subscribers; virtual time-credit wallets (bonus minutes beyond the free **30-minute** mechanical / **45-minute** e-bike window) for occasional riders.

### Economic Viability
- **Truck-based rebalancing cost:** estimated at **€1.50–€3.00 per bike moved** (labor, fuel, maintenance, congestion).
- **User incentive cost:** estimated at **€0.50–€1.00 per movement** (delivered as service credits rather than direct cash outflow).
- **Projected savings:** **~60% to 70% direct cost reduction per bike movement**, while improving real-time availability.

### Reward-Exploitation ("Gaming") Risks & Safeguards
The report explicitly highlights operational and behavioral risks associated with dynamic rewards:
1. **System gaming (bounty-hunting):** Users executing artificial micro-trips solely to harvest credits, increasing fleet wear without serving genuine mobility demand.
2. **Economic inversion:** Incentives must remain strictly cheaper than marginal truck redistribution costs.
3. **User friction & opacity:** Complex real-time pricing can reduce clarity or frustrate riders if a bonus expires mid-trip.

**Proposed safeguards:** Mandatory **minimum trip distance validation**, **monthly per-user bonus caps**, corridor-specific targeting that minimizes rider detour, and an iterative pilot to calibrate thresholds.

---

## 6. Limitations & Perspectives

### Study Limitations
- **Missing real-world travel times:** Workshop-to-station distances were derived from geographic coordinates rather than live urban routing/traffic speeds.
- **Daily aggregation in Pillar 3:** Daily maintenance averages smooth out acute intra-day rush-hour peaks.
- **Sensor & reporting anomalies:** A February 19 recording anomaly required a 27-day statistical adjustment, underscoring sensitivity to station sensor reliability.
- **Unobserved e-bike battery state-of-charge (SoC):** Without battery telemetry at pickup, it is impossible to separate bikes collected purely for low battery from those collected for mechanical faults or stock rebalancing.

### Three-Phase Deployment Roadmap
1. **Phase 1 — Heavy Logistics Specialization (3 months):** Ring-fence 15-bike trucks for technical maintenance and VAE management; redirect 6-bike trucks toward recovering data-identified abandoned bikes.
2. **Phase 2 — Beta Launch of "Regulation Bridges" (6 months):** Pilot dynamic incentives across **5 critical Parisian arrondissements** (including the *Damrémont–Caulaincourt* area) to calibrate reward levels and anti-gaming controls.
3. **Phase 3 — Metropolis-Wide Predictive Rollout (12 months):** Scale across Greater Paris with real-time predictive stockout forecasting and user-reported fault tagging at bike abandonment to close the maintenance loop.

---

## 7. Credits

- **Authors:** Manon Roux--De Oliveira, Clarence Bosser, Gaétan Lagathu
- **Academic Program:** BSc in Statistics (*Licence*, Statistical Case Studies UE), Université Bretagne Sud
- **Repository Assets:**
  - [Full English Report Translation](REPORT_EN.md)
  - [Original 53-Page French Report (PDF with figures)](etude_de_cas_velib.pdf)
  - R Markdown source scripts in [`Notre_code/`](Notre_code/)
