# Topic 2: Vélib’ Métropole Hackathon — Station Regulation

> **Complete English Translation of the 53-Page Statistical Case Study Report**
> **Authors:** Clarence Bosser, Manon Roux--De Oliveira, Gaétan Lagathu
> **Original Document:** [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf) (French, 53 pages with charts and maps)
> **Executive Summary:** [SUMMARY_EN.md](SUMMARY_EN.md)

---

## Table of Contents

- [Introduction](#introduction)
- [Part 1 — The Diagnosis: Analysis of Network State and Direct Regulation](#part-1--the-diagnosis-analysis-of-network-state-and-direct-regulation)
  - [Methodology (Part 1)](#methodology-part-1)
  - [Results and Analysis (Part 1)](#results-and-analysis-part-1)
  - [Conclusion and Perspectives (Part 1)](#conclusion-and-perspectives-part-1)
- [Part 2 — The Cause: Analysis of Demand and User Behavior](#part-2--the-cause-analysis-of-demand-and-user-behavior)
  - [Methodology (Part 2)](#methodology-part-2)
  - [Results and Analysis (Part 2)](#results-and-analysis-part-2)
  - [Conclusion and Perspectives (Part 2)](#conclusion-and-perspectives-part-2)
- [Part 3 — The Limits: Analysis of Maintenance and Logistics](#part-3--the-limits-analysis-of-maintenance-and-logistics)
  - [Methodology (Part 3)](#methodology-part-3)
  - [Results and Analysis (Part 3)](#results-and-analysis-part-3)
  - [Conclusion and Perspectives (Part 3)](#conclusion-and-perspectives-part-3)
- [Cross-Study Synthesis](#cross-study-synthesis)
- [General Conclusion](#general-conclusion)

---

## Introduction

*Project context, problem statement, objectives, general methodology, and synthesis*

### Project Context

Vélib’ Métropole, the world leader in self-service bike sharing with more than **140 million kilometers ridden annually**, is a pillar of sustainable mobility in the Île-de-France region. However, the service faces structural imbalances: natural user flows (particularly suburb-to-center commuter trips) saturate some stations while emptying others. This phenomenon is exacerbated by equipment wear, vandalism, and complex logistical constraints (urban traffic and the capacity of the redistribution fleet).

### Problem Statement

How can bike availability at stations be optimized through a statistical analysis of usage data while accounting for maintenance constraints and actual transport capacities?

### Objectives

The main objective is to design an optimized regulation strategy based on two study periods (high and low usage). Our work aims to:

- **Anticipate needs:** Identify critical stations requiring bike replenishment or removal.
- **Optimize effective availability:** Incorporate the management of unavailable bikes and abandoned bikes to guarantee an operational service.
- **Integrate logistical constraints:** Align bike movements with the actual capacity of the fleet (**80 vehicles with capacities ranging from 6 to 15 bikes**).

### General Methodology

To address these challenges and cover the entire lifecycle of a Vélib’ bike, our team divided the analysis into three complementary pillars. To provide a logical progression—from field observations to hardware constraints—our study is structured as follows:

1. **The Diagnosis: Analysis of Network State and Direct Regulation**
   First, we assess the operational health of the network. By observing real-time changes in station occupancy, we evaluate the effectiveness of inter-station transfers. This step highlights the urgency of the situation by identifying stations in a state of "crisis" (completely empty or completely full).
2. **The Cause: Analysis of Demand and User Behavior**
   Once the "black spots" are identified, we examine user trajectories and reports to understand the origin of these geographic and temporal imbalances. This behavioral analysis explains why stations empty so rapidly by highlighting the weight of periphery-to-center commuting trips.
3. **The Limits: Analysis of Maintenance and Logistics**
   Finally, we confront this constant need for rebalancing with the service’s actual operational capacities. By examining workshop flows (re-injections and collections) and optimizing vehicle fleet utilization, we demonstrate why manual regulation reaches its physical limits in the face of fleet wear—making the adoption of new incentive-based self-regulation strategies indispensable.

This division of labor guarantees optimal synergy among analysts while preserving technical autonomy. For example, breakdowns detected by Manon allow Clarence to precisely quantify logistical requirements (e.g., the number of 15-bike trucks required).

This structure enables us to process our datasets independently while maintaining logical interfaces for a cross-cutting perspective. Consequently, our study covers the complete Vélib’ lifecycle: from initial usage and potential abandonment to station-level regulation, workshop maintenance, and re-injection into the network.

---

## Part 1 — The Diagnosis: Analysis of Network State and Direct Regulation

### Methodology (Part 1)

To analyze the state of the network and direct regulation, we observe the immediate impact of user dynamics on stations and evaluate the initial corrective measures put in place. This section dives into field reality to assess the true operational health of the Vélib’ Métropole network.

To conduct this evaluation, our methodological approach relied on several analytical axes:

- **Source selection and processing:** The analysis draws on two main data sources: the minute-by-minute occupancy history of the **1,443 stations**, and records of inter-station regulation movements. The study focuses specifically on **February and June 2023** to capture network evolution.
- **Rigorous data cleaning:** To guarantee absolute reliability in our analyses, control filters were deployed to detect and exclude any technical anomalies.
- **Metric validation:** We verified stock consistency by checking for the absence of negative values. We also verified the accuracy of totals linking electric and mechanical bikes, and validated regulation flows by excluding illogical transfers (such as moving a bike from a station to itself). This data integrity ensures that our results faithfully reflect the network’s structural tensions.
- **Creation of crisis indicators:** To quantify service unavailability, we modeled an indicator measuring "time spent in a critical state." A station is considered in crisis when it is either **completely empty** (`0` bikes available, blocking departures) or **completely saturated** (`0` free docks, preventing returns).
- **Operational evaluation:** Finally, the goal of this methodology is to assess, end-to-end, the actual effectiveness of field agents tasked with transferring bikes from full stations to empty ones.

A major technical challenge was identified when applying the **Kaplan–Meier** model: the presence of a data "gap" between **February and June 2023**. Without specific filtering, the survival analysis algorithm would interpret the interval between these two periods (approximately **2,000 hours**) as a single continuous lifecycle, radically biasing results by artificially overestimating stock longevity.

To neutralize this bias, we configured survival cycle calculations **independently for each study month**. This approach guarantees that every analyzed cycle starts and ends within a real observation period, faithfully reflecting daily depletion dynamics without contamination from temporal gaps in the dataset.

---

### Results and Analysis (Part 1)

*Presentation of results, critical analysis, and comparison with initial objectives*

To ensure the reliability of our analyses, a rigorous cleaning phase was applied to both data tables (Occupancy History and Regulation Movements). We implemented control filters to identify any technical anomalies, notably verifying stock consistency (absence of negative values), exactness of totals (sum of mechanical and electric bikes), and validity of regulation flows (excluding transfers from a station to itself). *(See source code for further details.)*

Following these tests, no significant outliers were detected in the February and June 2023 datasets. This data integrity allows us to affirm that the unavailability rates and "black spots" identified below faithfully reflect the structural tensions of the Vélib’ Métropole network.

#### Global Analysis

To evaluate the real health of the Vélib’ Métropole network, our first step was to analyze the minute-by-minute occupancy history of the **1,443 stations**. To quantify service unavailability for users, we created a key indicator: **time spent in a critical state**. A station is considered "in crisis" when it is either completely empty (`0` bikes available, preventing rentals) or completely saturated (`0` free docks, preventing returns).

*(See corresponding figure — combined histogram of "empty" and "full" unavailability distributions — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 5)*

The global analysis of unavailability time distribution reveals major strain on the network. The histogram combining "empty" and "full" states demonstrates that the crisis is far from anecdotal. Indeed, we observe that **5.3%** of stations across the network are completely empty more than **7.5%** of the time, leaving users without departure options. Conversely, saturation blocks arrivals: **0.1%** of stations are completely full more than **7.5%** of the time.

The chart clearly shows that a shortage of bikes is a much more frequent problem than a shortage of docks (percentage of empty stations > percentage of full stations).

However, this global strain is not uniformly distributed across the Île-de-France territory. Calculating extreme occupancy rates enabled us to isolate the network’s "black spots," which require priority intervention by regulation teams.

*(See corresponding figure — ranking of the most critical empty and full stations — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 6)*

Among the most critical stations, we notably find:

- **The "Deserts" (chronically empty stations):** For example, the **Damrémont–Caulaincourt** station spends **16.54%** of its time completely empty. It is closely followed by **Pavé des Gardes – Charles Vaillant** and **Gare du Nord – Saint-Vincent de Paul**.
- **The "Walls" (chronically full stations):** At the opposite extreme, users looking to park encounter stations such as **Chateau**, saturated **9.39%** of the time, or **Place Paul Eluard**.

However, an empty or full station only constitutes a true "crisis" if it faces high user demand. A high unavailability rate at an isolated station does not carry the same impact as saturation near a major Parisian train station during rush hour.

This is where network-state analysis must intersect with the study of actual demand flows. To confirm whether these geographic "black spots" truly correspond to zones of high user pressure—and thereby justify priority direct regulation (SMOVENGO)—it is essential to confront this diagnosis with travel dynamics. This is precisely the focus of the behavioral flow analysis detailed in Part 2.

#### Station Distribution

Here are two histograms we generated to illustrate the distribution of stations according to the time spent either in an empty state or in a full state:

*(See corresponding figures — separate histograms for station time spent empty and time spent full — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 7)*

At the global scale, the analysis of unavailability times shows that the worst stations in the network are completely empty up to **16.54%** of the time (equivalent to **4 hours** of total unavailability per day on average) and completely saturated up to **9.39%** of the time (**more than 2 hours** per day).

While these figures, smoothed over 24 hours, may appear moderate, they actually mask acute crises. For a mobility service, a daily unavailability of 4 hours represents a major operational failure—all the more so when these stockouts cluster during peak commuting hours. Bike shortages ("empty") clearly stand out as the predominant issue compared to saturation ("full").

#### February vs. June Comparison

While network-wide unavailability masks local crises, it also masks a strong temporal disparity. Because demand for the Vélib’ service is intrinsically linked to weather conditions (as well as work–holiday patterns), we compared a low-demand month (**February**) with a high-demand month (**June**).

*(See corresponding figure — February vs. June comparison of stations in crisis — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 9)*

Cross-analyzing February (low demand) and June (high demand) allows us to evaluate the network’s resilience. Contrary to the hypothesis of a summer explosion in shortages, the data reveal a chronic, structural strain.

The number of stations in crisis (empty more than **5%** of the time) remains alarming regardless of season, rising from **209 stations** in February to **221** in June. On the saturated side (inability to park), the figure remains fixed at **8** problematic stations. This inertia proves that regulation difficulties are not a seasonal shock, but a constant feature of the network: current rebalancing capacity struggles to keep afloat a hardcore group of more than **200 stations** that collapse daily.

#### Average Daily Profile

This finding of a structural crisis—driven by user habits rather than weather—is vividly illustrated by observing the daily "breathing" of a critical station. The study of the average daily profile of the **Damrémont – Caulaincourt** station serves as a textbook case.

*(See corresponding figure — average hourly occupancy profile of Damrémont–Caulaincourt in February vs. June — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 10)*

As shown in the comparison chart, the occupancy dynamic is almost identical in February and June. We observe a steep "trough" driven by commuting trips (home–work): the station begins draining drastically from **6:00 AM**, entering a "vegetative coma" (around **1 bike** on average, meaning it is very frequently empty) between **8:00 AM and 4:00 PM**. It only regains relative equilibrium starting at **6:00 PM**, during evening returns.

Above all, the volume scale reveals the extreme fragility of this station: even at its nighttime peak, the station barely exceeds an average of **5 available bikes**. With such a low starting stock, the slightest morning demand is enough to drain it completely. This daily freefall demonstrates that stockouts are not isolated accidents, but a predictable routine that current regulation fails to offset.

However, while this hourly mean gives a good sense of the overall trend, it carries a classic statistical risk: the **"trap of averages."** By definition, an average masks extremes. To establish that this shortage is truly a structural crisis—rather than an average pulled downward by a few isolated "bad days"—we must examine the dispersion of our data.

*(See corresponding figure — hourly median and interquartile range [IQR] occupancy profile of Damrémont–Caulaincourt — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 11)*

This second chart incorporates the **median** (more robust to extremes) and, critically, the **interquartile range (IQR)**—the shaded band covering **50%** of observed real days. This deeper view worsens our logistical diagnosis:

- **The daytime "coma" is an absolute certainty:** Between **8:00 AM and 4:00 PM**, the red dispersion band literally flattens and collapses onto zero. This mathematically proves that emptiness is not an isolated anomaly skewing our averages, but a daily inevitability.
- **Nighttime unpredictability complicates regulation:** Conversely, looking at the width of the band between **midnight and 6:00 AM**, while the median hovers around **3 bikes**, the spread is enormous: one night the station may hold **8 bikes**, and the very next night **none**.

In conclusion, this high variance makes anticipation by the truck fleet extremely difficult. It is impossible to optimize logistics routes for a station whose stock is as unpredictable at night as it is condemned to be empty during the day.

#### Real Impact of Direct Regulation

To confront our statistical diagnosis with operational reality, we identified the most critical days for this station in June (those requiring the most interventions from regulation trucks). The data pointed to two specific dates: **June 18** and **June 25, 2023**.

To ensure this hyper-solicitation was not an isolated fluke, we first checked the historical Parisian event calendar for those two dates. The check confirmed the absence of exceptional events (such as a transit strike, major demonstration, sports race, or local festival) in this geographic area on those dates. This cross-check is essential: it allows us to definitively rule out a one-off anomaly and validate that the stock collapse at this station stems from natural usage dynamics.

This temporal targeting therefore reveals crucial information: both dates are **Sundays**. This highlights the "leisure and weekend" profile of this area, where the crisis is triggered not by morning work commutes, but by massive episodic demand tied to outings and leisure rides.

*(See corresponding figure — stock evolution curve of Damrémont–Caulaincourt on Sunday, June 18, 2023 — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 12)*

As illustrated by the stock evolution curve of **Damrémont – Caulaincourt** on Sunday, June 18, the station collapses abruptly from early morning onward. Regulation logs indicate that SMOVENGO teams did intervene that day to try to save the station, performing a transfer operation of **13 bikes**.

However, visual inspection of the curve exposes a major responsiveness issue: **the timing of the intervention**. While the station remained in an operational "coma" (near zero bikes) throughout the entire day—hindering the mobility of many users—the vertical jump on the chart shows that the drop-off of the **13 bikes** only occurred at the very end of the day, around **midnight**. Dropping bikes in the middle of the night in a residential neighborhood does nothing to resolve the daytime crisis.

#### Calculation of Operational Survival Time

To measure the real effectiveness of the June 18 regulation operation (drop-off of **13 bikes**), we tracked this batch of bikes until depletion.

The data show that the restocking took place late, around **10:30 PM**. While mathematically this stock "survived" nearly **10 hours** at the station, this is an illusion caused by low nighttime activity. As soon as user demand woke up the next morning, the entire batch deposited by field agents was drained, plunging the station back to zero bikes by **8:30 AM**.

The action of regulation agents is indispensable, yet it is **asynchronous** relative to demand. Trucks struggle to intervene during the middle of the day (likely slowed down by Parisian traffic) and perform nighttime restockings that are wiped out within minutes of the next morning’s first rush hour. The network therefore requires complementary **user-driven self-regulation** solutions.

*(See corresponding figure — network-wide average stock survival time across critical stations — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 14–15)*

Following this case study on Damrémont – Caulaincourt, it was essential to verify whether this was an isolated anomaly or a systemic failure. To do so, we generalized our algorithm to calculate the **"mean survival time"** of a bike stock across all **1,443 stations** in the network (i.e., the average duration a station retains at least one bike before being completely drained again).

Generalizing this indicator across the entire network confirms the fragility of critical stations. For major hubs such as **Ménilmontant – Pelleport** or **Square des Saint-Simoniens**, the mean survival time of a bike stock is only **3.7 to 4.9 hours**.

The verdict is unequivocal: truck-based logistics—constrained by urban traffic and handling times (fleet and maintenance constraints examined in detail in Part 3)—cannot physically keep up with a pace where stock is completely depleted every **4 hours**. Direct regulation reaches its structural limits here: it can only observe stockouts without ever sustainably preventing them.

These figures prove that manual regulation can only serve as an emergency "IV drip." In high-tension areas, logistical truck supply is consumed within hours by demand. The issue is therefore not an absolute shortage of bikes, but a structurally imbalanced flow dynamic (user trips).

However, to go beyond the limitations of a "simple average," we applied a **Kaplan–Meier model**, a benchmark statistical method for survival-time analysis. This chart models the probability that a station retains at least one available bike as a function of elapsed time since its last logistical restocking.

*(See corresponding figure — Kaplan–Meier survival curve with confidence interval and "Number at risk" table for Damrémont–Caulaincourt — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 16)*

Analysis of the curve reveals a stark operational reality: the **median survival time is less than 1 hour 30 minutes**. This means that in **50%** of cases, the stock injected by trucks is completely "siphoned" in **less than 90 minutes**. The confidence interval (shaded band) confirms the high consistency of this phenomenon at Damrémont–Caulaincourt.

This model mathematically demonstrates the inefficiency of the traditional logistical "IV drip": even a heavy intervention guarantees only a **25%** residual survival probability after **4 hours** of service. These results validate the necessity of transitioning from centralized regulation to a user-driven self-regulation strategy capable of operating on much shorter cycles than truck rotations.

The risk table (**"Number at risk"**) beneath the chart corroborates this survival analysis with actual observed counts. Over the entire study period, the station was restocked **221 times** (hour 0). Yet after just **4 hours**, the bike stock had survived only **56 times**. This drastic drop in absolute counts proves that maintaining operational readiness at this station is not a theoretical projection, but a daily repeated reality—definitively validating the need for incentive-based self-regulation to support the truck fleet.

---

### Conclusion and Perspectives (Part 1)

In-depth analysis of the network reveals a crisis that is not seasonal, but structural. We demonstrated that the current truck-based regulation strategy, though indispensable, acts merely as an emergency "IV drip." With an average stock survival time of no more than **4 to 5 hours** at critical hubs, and logistical interventions often asynchronous with demand peaks (nighttime restocking for daytime crises), the system has reached its physical limits.

This analysis is reinforced by a dispersion study that eliminates the "trap of averages." At a benchmark station like Damrémont–Caulaincourt, observing the median and interquartile range shows that the daytime "coma" between **8:00 AM and 4:00 PM** is an absolute statistical certainty: the dispersion band collapses onto zero, proving that emptiness is not an isolated anomaly, but a daily inevitability.

Going further, the Kaplan–Meier model reveals a harsh operational reality: median stock survival is **under 1h30**, meaning that in **50%** of cases, truck-injected stock is fully drained in **under 90 minutes**. The risk table (*Number at risk*) seals this diagnosis: out of **221** studied restockings, only **56** stocks remained "alive" after **4 hours**, mathematically confirming the inadequacy of a model relying solely on heavy logistics.

To guarantee service sustainability, we recommend shifting from reactive regulation to **incentive-based self-regulation**. The objective is to leverage data to turn user flows into rebalancing levers:

- **Anticipate morning depletion:** Introduce **"Early Bird" bonuses** between **6:00 AM and 8:00 AM** for users returning bikes to "Desert" stations, delaying stockouts before trucks even arrive.
- **Target "Walls to Deserts" flows:** Use gamification to encourage rides linking chronically saturated stations (e.g., *Chateau*) to empty stations (e.g., *Damrémont–Caulaincourt*), turning a parking problem into a restocking solution.
- **Real-time responsiveness:** Deploy dynamic pricing that alerts users near a station approaching its critical operational survival threshold.

We illustrate these solutions with the following two visuals:

1. **Simulating the "Early Bird" bonus:** Taking the typical daily profile chart and adding a dashed curve showing the theoretical effect of users dropping off **5 bikes at 7:00 AM** thanks to a bonus.

*(See corresponding figure — Early Bird bonus simulation curve [+5 bikes at 7:00 AM, red dashed line] on Damrémont–Caulaincourt — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 18)*

This simulation chart vividly illustrates the leverage generated by an incentive-based self-regulation strategy. As seen on the actual curves (solid lines), Damrémont–Caulaincourt traditionally plunges into critical shortage by **8:00 AM**. The red dashed curve simulates the impact of a highly targeted preventive intervention: the arrival of just **5 bikes at 7:00 AM**, brought by users who adjusted their route to earn the "Early Bird" bonus.

The result of this simulation is unequivocal. This small morning injection is enough to create a "safety cushion" that absorbs the shock of commuter departures. Instead of collapsing to zero, the stock cushions the drop and stays at a viable operational level (around **6 available bikes** on average) throughout the entire **8:00 AM to 4:00 PM** critical window.

This modeling proves that in Vélib’ flow management, **timing outweighs volume**. An anticipatory micro-regulation of **5 bikes** by users at **7:00 AM** saves the station for the entire day—whereas a heavy truck intervention of **13 bikes** proved useless because it occurred too late at night. Tariff incentives thus allow a shift from reactive "cure" to highly effective "prevention."

2. **Map of "Regulation Bridges" (*Ponts de régulation*):** A map of Paris displaying blue points (full stations, user’s origin), the user’s destination, and red points (empty stations near the destination), with an arrow linking the blue and red points along with a gift/bonus icon signaling a discount or reward for returning the bike to that critical station instead of a "normal" (gray/white) station.

*(See corresponding figure — conceptual map of Parisian "Regulation Bridges" — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 19)*

The reward granted to users acting as "regulators" should adapt to their fare profile to maximize incentive effectiveness. For example, the mechanism could operate as follows:

- **For regular subscribers:** Implementation of a loyalty program. Users accumulate points for each "virtuous" trip (e.g., returning a bike to an empty station). Reaching a threshold (`X` points) earns a **free month of subscription**.
- **For occasional users:** The bonus takes the form of a time credit (e.g., `X` free minutes). If the current trip is already covered by the initial free period (trips under **30 minutes** for a mechanical bike or **45 minutes** for an electric bike), the user stores these bonus minutes in a virtual "wallet" for future billable rides.

Exact calibration of these parameters (number of points or minutes awarded) will of course require subsequent economic tuning. These two scenarios illustrate the overall mechanics, which can be adapted and integrated seamlessly into Vélib’ Métropole’s existing pricing tiers and subscriptions.

However, implementing such incentive mechanisms cannot be contemplated without a rigorous analysis of **abuse risks**. The primary danger lies in **system gaming**: users might be tempted to make artificial micro-trips solely to accumulate rewards, thereby accelerating mechanical wear on the fleet without serving genuine mobility demand.

Economically, the viability of this model rests on a strict **cost–benefit calculation**. The monetary equivalent of rewards granted must remain strictly lower than the operational cost of truck-based regulation, whose efficiency is currently hampered by urban traffic.

Finally, the algorithmic complexity of real-time dynamic pricing could blur offer transparency for subscribers, or create frustration if a bonus expires mid-trip. Implementing strict **safeguards**—such as validating a **minimum trip distance** or enforcing a **monthly bonus cap per user**—will therefore be a *sine qua non* condition for turning users into benevolent regulators rather than "bounty hunters."

Ultimately, this first technical study of station stocks highlights an inescapable conclusion: traditional logistics alone can no longer offset human-created imbalances. It is time to move from a static stock analysis to a dynamic flow analysis. To effectively target future incentives, we must understand the psychology and travel habits of our users. That is the exact purpose of the behavioral analysis detailed in Part 2 below.

---

## Part 2 — The Cause: Analysis of Demand and User Behavior

### Methodology (Part 2)

To analyze user demand and behavior, we sought to understand why certain stations structurally empty while others fill up. This part aims to explain the network imbalances observed in Part 1 not merely through station states, but through the travel flows passing through them.

Our methodological approach for this behavioral analysis rested on several analytical axes:

- **Source selection and processing:**
  The analysis relies primarily on user trip data capturing departure and arrival details (date, start station, end station, distance, duration, geographic coordinates). These data were supplemented by a dedicated database of **abandoned bikes** to incorporate off-station fleet availability losses.
- **Rigorous data cleaning:**
  Data preparation was conducted to guarantee analytical consistency. Dates were converted into usable formats, and quantitative variables (distance, duration, geographic coordinates) were harmonized. Several control filters were applied to discard unusable or anomalous observations: rides without valid dates, zero distances or durations, missing values on core variables, and rides outside the study period. This step ensures observed patterns reflect genuine service usage.
- **Usage rhythm analysis:**
  To characterize overall user behavior, we first examined the temporal distribution of trips at two levels:
  - an **hourly level**, identifying daily usage peaks;
  - a **weekly level**, observing variations across days of the week.
  In both cases, volumes were **normalized by the number of observed days** so that comparisons between February and June remain genuinely interpretable.
- **Creation of a station imbalance indicator:**
  To identify structurally strained stations, we built an **average daily net flow** indicator measuring, for each station, the difference between average daily arrivals and average daily departures. It distinguishes:
  - stations tending to empty (more departures than arrivals);
  - stations tending to fill (more arrivals than departures).
  This indicator provides a simple yet robust reading of network imbalances, highlighting structurally deficit and surplus stations.
- **Spatial flow analysis:**
  To complement this station-by-station view, we mapped the most frequent station-to-station trips, surfacing recurring **mobility corridors** that spatially organize network imbalances. In parallel, we produced a map of **abandoned bike reports** to localize zones where the fleet suffers temporary off-station availability losses.
- **Operational evaluation:**
  Finally, this methodology links station-level imbalances to recurring, predictable mobility behaviors—moving from a simple crisis diagnosis to a fine-grained understanding of its root causes (rush hours, commuting flows, recurring departure hubs, accumulation zones, and abandonment hotspots). In short, it provides an objective basis for preventive regulation better targeted in time and space.

---

### Results and Analysis (Part 2)

#### Hourly Usage Distribution

*(See corresponding figure — mean hourly trip volume in February vs. June — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 23)*

Analysis of the hourly trip distribution reveals a sharply structured daily usage pattern. Across both study periods, trip volume is very low overnight, then rises steeply from early morning. A first peak appears around **8:00–9:00 AM**, followed by a second, more pronounced peak in the late afternoon/early evening around **6:00–7:00 PM**.

This bimodal distribution reflects usage strongly anchored in daily commuting, particularly home–work and home–study travel. The morning peak likely corresponds to departures toward employment and activity centers, whereas the evening peak captures return trips supplemented by leisure or neighborhood errands.

Comparing February and June also highlights a broad upward shift in service utilization in June. Across nearly every hour of the day, average trip volume in June exceeds February. This difference confirms a substantial seasonal effect in Vélib’ usage, likely driven by more favorable weather, higher public-space activity, and more intensive adoption of cycling as a transport mode.

#### Weekly Usage Distribution

*(See corresponding figure — mean daily trip volume by day of the week in February vs. June — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 24)*

Weekly analysis confirms that Vélib’ usage is primarily structured by weekday schedules. Across both periods, average trip counts are higher on weekdays than on weekends. The busiest days fall primarily between **Tuesday and Friday**, while **Sunday** records the lowest activity level.

This pattern indicates that the service is predominantly used for regular, repetitive utility trips rather than purely recreational cycling. The weekend drop reinforces that demand is largely tied to commuter and everyday mobility.

As in the hourly analysis, June systematically exhibits higher ridership than February on every day of the week. This broad increase demonstrates that high-demand periods intensify network pressure not only at specific hours, but also across consecutive days.

#### Station-Level Net Daily Flows

To identify stations with structural imbalances, an **average daily net flow** indicator was computed for each station: the difference between observed arrivals and departures divided by the number of days in the period.

A **positive net flow** means a station receives more bikes than it sends out (it tends to fill up). Conversely, a **negative net flow** means a station records more departures than arrivals (it tends to empty).

##### Structurally Deficit Stations (Negative Net Flow)

*(See corresponding figure — top stations with most negative average daily net flows in February and June — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 25)*

Analysis of stations with the most negative net flows highlights several recurring stress points across the network, where daily departures consistently outpace arrivals and bikes drain over the course of the day.

In **February**, several stations already emerge as structurally deficit, notably **Enghien – Faubourg Poissonnière**, **Gare de Lyon – Roland Barthes**, **Lamarck – Saint-Ouen**, and **Navier – Épinettes**. These stations act as major departure points in daily commuting—corresponding to feeder zones, transit hubs, or residential areas where users pick up bikes to reach other districts.

In **June**, this phenomenon intensifies markedly. The same stations frequently retain a deficit profile, but with larger amplitudes. **Gare de Lyon – Roland Barthes**, in particular, displays a very large average daily deficit, signaling intense pressure on its ability to maintain sufficient bike availability. This seasonal aggravation shows that certain stations are not merely intermittently strained, but durably exposed to stockout risk.

These stations must therefore be treated as priority targets for bike replenishment. An effective regulation strategy should schedule anticipatory interventions at these critical points, particularly before or during peak demand periods.

##### Structurally Surplus Stations (Positive Net Flow)

*(See corresponding figure — top stations with most positive average daily net flows in February and June — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 27)*

Conversely, analyzing the most positive net flows identifies stations prone to accumulating bikes. Recording more arrivals than departures, these stations face saturation risk—insufficient free docks for bike returns.

In **February**, several stations already stand out with substantial net surpluses, including **Gambetta – Saint Fargeau**, **Belleville – Pyrénées**, **Pré Saint-Gervais – Lilas**, and **Gambetta – Père Lachaise**. These stations appear as favored destinations in observed daily trips.

In **June**, surpluses intensify further, reaching higher net flow levels than in February. Stations already in surplus during low season become true accumulation hubs where the system naturally concentrates bikes, impairing service fluidity unless corrective action is taken.

From a regulation standpoint, these stations constitute strategic **pickup points**: potential bike reservoirs that can be redistributed toward deficit stations. Identifying them is essential for organizing efficient rebalancing routes.

#### Spatial Mobility Corridors

*(See corresponding interactive map output `carte_compare.html` and map figure in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 28)*

To complement station-by-station metrics, we mapped the most frequent trips for February, June, and both periods combined. This visualization reveals the network’s main circulation axes and clarifies the spatial structure of observed mobility.

The most frequent trips are not randomly distributed; rather, they trace recurring **mobility corridors** between specific parts of the city. This spatial organization confirms that net flow imbalances are not random noise, but the outcome of relatively stable, repeated travel patterns.

In other words, some stations empty because they lie on recurring departure poles, while others fill because they sit at the terminus of heavily traveled routes. Cartographic analysis thus bridges local station imbalances with city-wide circulation patterns.

#### Spatial Distribution of Abandoned Bikes

*(See corresponding interactive map output `carte_abandon.html` and map figure in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 29–30)*

Spatial analysis of abandoned bike reports adds a crucial dimension to understanding network imbalances. Unlike regular trip flows, which reflect normal user circulation, abandoned bikes represent a **temporary loss of fleet availability** for the system.

The resulting map highlights several spatial concentration hotspots, indicating areas where out-of-station bikes occur more frequently. These events may stem from multiple factors: ending trips outside stations, misuse, mechanical breakdown, vandalism/damage, or inability to properly dock a bike.

Operationally, abandoned bikes impose a heavy constraint on regulation. Even though they remain part of the Vélib’ fleet, they cannot be used by riders until recovered, returned to a station, or transported to a workshop if damaged. Their presence reduces effective fleet availability while tying up human and logistical resources.

---

### Conclusion and Perspectives (Part 2)

*(Note: In the original French PDF, p. 31 repeats the three abandoned-bike summary paragraphs from p. 30 before presenting the forward-looking conclusions translated below.)*

Overall, the behavioral and spatial analysis links station imbalances directly to predictable commuting patterns, recurring mobility corridors, and concentrated off-station abandonment hotspots that drain effective fleet availability and consume logistical capacity.

These results point to several avenues for improving Vélib’ network regulation:

1. **Preventive structural targeting:** Implement preventive regulation anchored on stations identified as structurally deficit or structurally surplus.
2. **Temporal alignment:** Incorporate observed temporal dynamics by concentrating interventions ahead of rush-hour peaks.
3. **Integrated decision-support tooling:** Combine regulation logs, station occupancy histories, and abandoned bike reports into a unified decision-support system.

In the longer term, these analyses can feed into a **predictive framework** designed to anticipate future imbalances and optimize field deployment of regulation resources.

---

## Part 3 — The Limits: Analysis of Maintenance and Logistics

### Methodology (Part 3)

#### Description of Approach

The approach adopted in this section relies on a rigorous comparative and quantitative analysis of maintenance flows. The central goal was to transform raw movement records (bike drop-offs and pickups) into concrete logistical performance indicators. Our methodology was built on three pillars:

Prior to analysis, rigorous data cleaning ensured result integrity. This validation phase confirmed that all geographic coordinates (longitudes and latitudes) fell strictly within the study perimeter. An algorithmic consistency check also verified that total bike volume systematically equaled the sum of electric bikes (**VAE**) and mechanical bikes (**VM**), ruling out recording anomalies.

1. **Temporal sequencing:** Strict separation between **February** (winter baseline) and **June** (summer peak) to isolate seasonality and understand how ridership shifts the network from equilibrium to saturation.
2. **Flow normalization:** Converting monthly volumes into **daily averages**, enabling direct comparison between field demand and actual daily truck fleet capacity, and measuring the gap between maintenance demand and available logistical supply.
3. **Capacity segmentation:** Rather than relying solely on aggregate figures, stations were classified into movement-volume brackets (from `1–2` bikes up to `>15` bikes). This evaluates the fit between field reality and vehicle types (**6-bike** vs. **15-bike** trucks) according to local station pressure.

#### Tools and Technologies Used

All data processing and visualization were conducted in **R**, a benchmark environment for statistical analysis:

- **Tidyverse (`dplyr`, `tidyr`):** Data cleaning, daily average calculations, and station-level aggregation.
- **`ggplot2`:** Production of statistical visualizations (frequency histograms, grouped bar charts).
- **Descriptive & inferential statistics:** Growth ratios, central tendency measures, and hypothesis testing to validate the "Usage Shock" hypothesis.

#### Justification of Choices and Models

Benchmarking flows against the **687-bike threshold** (maximum fleet capacity in a single rotation) is the pivot of this analysis. It mathematically defines the transition from balanced logistics to strained operations requiring multi-rotation shifts.

Furthermore, the analysis prioritized the **sum of movements (Deposits + Pickups)** rather than net balance. This reflects operational reality: every handled bike—whether loaded or unloaded—consumes operator labor and truck capacity. Finally, segmenting by truck type (**6-bike vs. 15-bike**) translates statistical findings into actionable fleet-management recommendations.

---

### Results and Analysis (Part 3)

#### Truck Fleet Capacity Table

We inventoried the load capacities of the transport trucks to assess overall logistical capability. If Vélib’ Métropole mobilizes its entire fleet, the minimum transport capacity is **687 bikes per day** between stations and workshops.

*(See corresponding table — "Table camion" truck fleet inventory and capacity breakdown — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 34)*

#### Flow Comparison (February vs. June)

To refine the analysis, we compared the number of bikes deposited at stations and collected for maintenance across the two periods.

- **February:**
  *(See corresponding figure — daily deposits vs. pickups time series in February — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 34–35)*
  We observe an **inverse correlation** between deposits and pickups: deposit peaks often correspond to pickup troughs, suggesting an alternating management of logistical flows.

- **June:**
  *(See corresponding figure — daily deposits vs. pickups time series in June — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 35)*
  Unlike February, both flows (deposits and pickups) remain simultaneously elevated. Between **June 19 and June 30** in particular, fleet solicitation reaches maximum levels for both services. This intensification likely reflects seasonal ridership growth, requiring both more maintenance and more regulation movements.

#### Analysis of High-Collection Stations (February and June)

We generated monthly histograms isolating the **Top 10 stations** where Vélib’ Métropole teams remove the largest numbers of bikes for workshop maintenance.

- **February:**
  The Top 5 stations recording the most maintenance collections are:
  1. **Censier – Santeuil**
  2. **Gare de Lyon – Place Louis Armand**
  3. **Bourdonnais – Tour Eiffel**
  4. **Surcouf – Université**
  5. **Quai Panhard et Levassor**

  *(See corresponding figure — Top 10 collection stations histogram for February — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 36)*

  The heavy concentration of pickups in these areas stems from intensive commuter usage (home–work/university). Gare de Lyon and university districts (Censier, Surcouf) put heavy mechanical strain on bikes through repetitive daily rides. In winter, harsher weather (rain, cold) accelerates component wear, requiring more frequent workshop rotations to ensure fleet safety.

- **June:**
  For June, the Top 5 collection stations shift noticeably:
  1. **Richard Lenoir – Place de la Bastille**
  2. **Clef des Champs – Albert Dhalenne**
  3. **Pascal – Claude Bernard**
  4. **Anatole France – Jean Lolive**
  5. **Censier – Jardin des Plantes**

  *(See corresponding figure — Top 10 collection stations histogram for June — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 37)*

  As summer approaches, demand shifts toward leisure areas and soft-mobility axes. **Richard Lenoir – Bastille**, situated along a major festive transit corridor, experiences record usage pressure. Higher temperatures and more occasional users in June increase mechanical strain, with massive pickups reflecting preventive maintenance needs ahead of peak summer traffic.

#### Analysis of High Drop-Off / Re-Injection Stations (February and June)

This section examines the Top 10 stations where Vélib’ Métropole teams deposit the most bikes after workshop maintenance or repair.

- **February:**
  The Top 5 stations receiving the most repaired bikes are:
  1. **Place d’Italie – Vincent Auriol**
  2. **Porte de Saint-Ouen – Bessières**
  3. **Gare du Nord – Hôpital Lariboisière**
  4. **Place d’Italie – Sœur Rosalie**
  5. **Porte d’Ivry**

  *(See corresponding figure — Top 10 re-injection stations histogram for February — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 38)*

  Drop-offs concentrate heavily around Parisian "gates" (*portes*) and major transit hubs. In February, the strategy prioritizes returning bikes to peripheral or major interchange areas (Gare du Nord, Portes d’Ivry and Saint-Ouen). The strong presence of Place d’Italie (via two separate stations) signals an effort to replenish high-density interchange zones to meet morning commuter demand.

- **June:**
  For June, the Top 5 re-injection stations are:
  1. **Place d’Italie – Vincent Auriol**
  2. **Place d’Italie – Sœur Rosalie**
  3. **Porte de Saint-Ouen – Bessières**
  4. **Bobillot – Paulin Mery**
  5. **Clichy – Douai**

  *(See corresponding figure — Top 10 re-injection stations histogram for June — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 39)*

  In June, the focus on Place d’Italie intensifies, cementing its role as the southern Parisian redistribution hub. The emergence of **Bobillot** and **Clichy – Douai** reflects a logistical shift toward vibrant summer residential and commercial neighborhoods. Sustaining high drop-off volumes at Porte de Saint-Ouen shows continuous management of Paris–suburb flows for long interurban rides in fair weather.

#### Bike Typology Analysis (Electric vs. Mechanical)

*(See corresponding figure — maintenance flow breakdown by bike type, VAE vs. VM, in February and June — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 40)*

Across both February and June, a clear pattern emerges: **electrically assisted bikes (VAE)** account for the vast majority of maintenance flows. This dominance intensifies sharply in June, where VAE volume growth far surpasses February’s already elevated levels. Conversely, while some mechanical bike (**VM**) flows also rise, their growth remains negligible.

This predominance of VAEs in maintenance stems from three converging structural and operational factors:

1. **Usage intensity and physical stress:** The comfort of e-bikes encourages intensive use over longer distances. Higher bike weight and motor torque accelerate wear on mechanical components (tires, chains, brake pads).
2. **Technological complexity and sensitivity:** Additional electronic components (sensors, controllers, wiring) multiply inspection points. In winter (February), humidity and cold degrade electrical responsiveness and battery chemistry.
3. **Energy-driven logistics:** Unlike mechanical bikes, VAEs require constant rotations for recharging. A large share of interventions is not corrective (breakdowns) but preventive or logistical (battery swaps), mechanically placing VAEs on shorter rotation cycles.

#### "Daily Operational Load" Chart

Formula used:

$$\text{Daily Average} = \frac{\sum(\text{Total Bikes})}{\text{Days}}$$

*(See corresponding figure — Daily Operational Load comparing February and June against the 687-bike capacity threshold — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 41)*

- **February:**
  Activity averages **394 deposits** and **293 pickups** per day, totaling **687 bikes handled daily**. This global volume matches **exactly** the **687-bike threshold** corresponding to the maximum capacity of a single rotation of the entire truck fleet.
  Operations are in equilibrium: the fleet operates at full single-pass potential, with fluid management and low logistical stress.

- **June:**
  June sees sharp intensification, averaging **524 deposits** and **449 pickups** per day—a total of **973 bikes per day**. This substantially exceeds the **687-bike logistical threshold**, confirming that June requires far higher truck rotation frequency than winter.
  June represents a significant workload increase (**+39%** vs. February). Theoretical single-pass capacity is widely exceeded, forcing operations to either increase truck rotation frequency or optimize routing to absorb excess flow and avoid station congestion.

#### Statistical Significance Validation (Welch’s Student *t*-Test)

To confirm that the February–June gap is not random chance but a structural shift in workload, we ran a **Welch two-sample *t*-test**.

*(See corresponding figure/table — Welch’s t-test output comparing February and June daily volumes — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 42)*

The Welch *t*-test demonstrates, with strong statistical robustness, a profound operational shift between the two periods. The resulting ***p*-value** of **$1.55 \times 10^{-6}$** lies far below the standard 5% significance threshold, making the result highly significant: the probability that this surge occurred by random fluctuation is **less than one in a million**.

The test confirms the sharp rise in daily handled volume, from **683 bikes/day** in February (representative normal operations, with February 19 pickups intentionally excluded to remain consistent with the absence of station deposits that day) to **972 bikes/day** in June, when the system hits critical saturation.

Finally, the **95% confidence interval** reinforces this diagnosis: even under the most conservative bound, June’s daily load exceeds February’s by **more than 183 bikes per day**. This statistical proof establishes irrefutably the need to abandon a single-pass model in favor of permanent multi-rotation fleet operations.

#### Logistical Pressure (Volume Granularity)

Analyzing the granularity of daily station needs (how many bikes each station requires per day) optimizes utilization of our mixed truck fleet (**6-bike** and **15-bike** carriers).

Formula used:

$$\text{Daily Movement} = \frac{\text{Total Pickups} + \text{Total Deposits}}{\text{Number of Days}}$$

- **February:**
  *(See corresponding figure — February station distribution by daily movement bracket — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 43)*
  Activity is highly atomized: **96%** of stations (**1,325 out of 1,380**) require movements of only **1 to 2 bikes/day**. Only **7 stations** require volumes matching a heavy carrier (**7 to 15 bikes/day**).
  Winter operations are fine-grained ("lacework" logistics) with dispersed needs across the city. In this regime, the **22 six-bike trucks** are the most valuable assets: more agile, easier to park in dense streets, and sufficient for **99%** of needs. Deploying a 15-bike truck in February is often inefficient (running empty **80%** of the time).

- **June:**
  *(See corresponding figure — June station distribution by daily movement bracket — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 44)*
  Although the vast majority of stations remain in small volume brackets (`1–2` bikes), stations requiring heavy interventions double: **3 stations** exceed **15 bikes/day**, and stations needing **7 to 15 bikes/day** rise by **+57%**.
  June’s "Usage Shock" creates localized pressure points. While micro-collections remain the norm, the emergence of `>15` bike flows changes fleet strategy, calling for **fleet specialization**:
  1. **Sanctuarize 15-bike trucks** for the **14** heaviest stations (**11 + 3**) to perform high-volume rotations.
  2. **Deploy 6-bike trucks** to cover the remaining **1,344** stations, albeit under tighter time pressure (more stops per day).

#### The Logistical Blind Spot: The Vehicle Routing Problem (VRP)

The capacity threshold above (**687 bikes/day**) assumes idealized, frictionless rotations. Field reality imposes a major spatial constraint: the **Vehicle Routing Problem (VRP)**. Fleet performance is bounded by time lost driving across Paris between stations and maintenance workshops.

##### Sectorization and Distance Analysis

Using geographic coordinates, we assigned each station to its reference workshop (**Villeneuve-la-Garenne** or **Alfortville**) to measure actual travel distances.

*(See corresponding table/chart — workshop sectorization, movement volumes, and average distances for Villeneuve-la-Garenne and Alfortville — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 45)*

In June, the **Alfortville** workshop must absorb **over 17,000 movements**, with an average distance of **7 km per station**. This mileage represents substantial "deadhead distance": every trip back to the workshop is time the truck is not rebalancing the network. The workload surge from February to June (**+48%** for Alfortville) saturates road arteries even before saturating truck payload capacity.

##### The Verdict of the Time Factor (VRP & Capacity Modeling)

To achieve maximum realism, we converted distances traveled into operational time. Our logistical pressure analysis highlights a critical physical constraint: **99%** of needs match 6-bike trucks. Although the operator’s total fleet numbers around **80 vehicles**, only the **22 six-bike trucks** are truly suited to Paris street morphology and workshop micro-needs. These small carriers dictate the exhausting pace of rotations.

- **February:**
  *(See corresponding figure/table — February VRP time, distance, and fleet requirement modeling — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 45–46)*
- **June:**
  *(See corresponding figure/table — June VRP time, distance, and fleet requirement modeling — in [etude_de_cas_velib.pdf](etude_de_cas_velib.pdf), p. 46)*

The results are unequivocal:

- **Exceeding real capacity:** With only **22** six-bike trucks in inventory, the operator is structurally incapable of meeting June’s theoretical requirement (**30 trucks**) without imposing unsustainable rotation rates, forcing every vehicle into incessant back-and-forth trips.
- **Surging rotations:** Between February and June, total distance traveled climbs by **+20.4%**. This acceleration of workshop shuttles signals a network wearing down faster than the current fleet can maintain it.
- **Saturation of useful time:** Total time demand jumps **+32%** (rising from **4,721 hours** to **6,225 hours**). The system demands permanent mobilization with zero buffer for Parisian traffic disruptions.
- **The fleet paradox:** The gap between the **30 trucks** mathematically required and the **80 trucks** fielded reflects model inefficiency: congestion and small payload (**6 bikes**) force multiplying vehicles to compensate for time lost in "deadhead" shuttles.

**Strategic interpretation:** The current model is structurally inefficient. Relying on an undersized 6-bike fleet (**22 units**), too much operator energy is wasted on suburban workshop shuttle runs.

---

### Conclusion and Perspectives (Part 3)

In summary, this analysis reveals a system shifting from winter maintenance logistics to critical summer flow logistics. Although the fleet totals **80 vehicles**, it rests on a fragile balance: the bulk of the workload falls on **22 six-bike trucks**, the only units agile enough to navigate Paris’s dense street grid.

In June, VRP modeling exposes a structural breakdown: absorbing **972 bikes/day** requires roughly **7,590 monthly rotations** (estimated on a 6-bike capacity basis)—an explosion of station-to-suburb workshop shuttles. This far exceeds the specialized fleet’s capacity, forcing the operator either to deploy less agile 15-bike trucks or rely heavily on overtime. Survival of the model then hinges on strategic "Reservoir" stations (such as Place d’Italie), acting as lungs to inject capacity where trucks can no longer physically circulate.

This seasonal saturation is statistically airtight: Welch’s *t*-test (**$p = 1.55 \times 10^{-6}$**) establishes that June’s surge is a structural regime change, moving from **683 bikes/day** in February to **972 bikes/day** in June (**+42%**).

Beyond raw volumes, spatial modeling exposes the scale of temporal "asphyxiation": total operational time climbs to **6,225 hours** in June, of which **60%** (**3,794 hours**) is spent solely driving. This relentless shuttle cycle, dictated by small truck payloads, reduces logistics to unproductive transit runs.

#### Project Limitations

This study faces several data-driven limitations:

- **Lack of exact live routing times:** While we analyzed station volumes and geographic distances, the absence of real point-to-point travel times between collection points and workshops prevents calculating exact mileage efficiency.
- **Temporal granularity:** Relying on daily averages smooths out intra-day "stress peaks" (morning and evening rush hours) when station saturation can be total even if the daily average appears manageable.
- **Data quality:** The February recording anomaly required a statistical adjustment (moving to a **27-day** basis), highlighting analytical dependence on station sensor reliability.
- **Unobserved bike battery state:** The inability to observe e-bike battery charge levels at pickup is a major operational blind spot. Because a VAE may be immobilized by an empty battery rather than excess stock or mechanical failure, this hidden variable can distort maintenance and rotation demand estimates.

#### Improvement Pathways and Action Plan

Role separation offers the strongest structural answer to June’s saturation bottleneck and can be structured as a **two-axis Action Plan**:

- **Axis 1: Specialization of Heavy Logistics ("The Heavy Arm")**
  The priority is freeing the truck fleet from low-value tasks so it focuses on critical missions only professional logistics can execute—above all, technical maintenance and **VAE fleet management**. Given their weight and battery complexity, e-bikes require heavy handling that justifies dedicating **15-bike trucks** exclusively to them, especially during June’s peak.
  Simultaneously, specialized logistics should target the network’s "dormant capacity." Using abandoned-bike reports (identified in Part 2), optimized **nighttime pickup routes** can supply workshops without facing daytime traffic. This turns the fleet into a true asset-regeneration engine rather than a mere bike-shuttling service.

- **Axis 2: Delegation of Functional Mobility ("The Community Relay")**
  Complementing heavy logistics, simple rebalancing—moving healthy bikes between stations—is delegated to the user community. Riders become active regulators precisely when urban traffic pushes truck logistics past its breaking point.
  This lever relies on targeted **incentive pricing and gamification** (detailed in Part 1). Triggering trip bonuses whenever a station approaches stockout mobilizes an immediate on-site workforce unconstrained by truck parking limits—maintaining mechanical stock balance in real time even during peak congestion.

---

## Cross-Study Synthesis

Our three-dimensional approach dissected the full lifecycle of the Vélib’ Métropole network. Rather than standing as isolated observations, the findings of each pillar reinforced one another to produce a unified, realistic regulation strategy.

1. **The Diagnosis — The Illusion of the Logistical "IV Drip"**
   Part 1 assessed real-time network health and revealed a severe structural crisis in which critical stations drain in an average of **4 hours**. Because direct truck regulation acts as an asynchronous (and often daytime-ineffective) "IV drip," machinery alone cannot keep pace.
   - *Initial proposed solution:* Transition toward **Incentive-Based Self-Regulation**, using data to turn users into rebalancing actors via mechanisms like the **"Early Bird"** bonus and **"Regulation Bridges"** (rewarding returns to empty stations).

2. **The Cause — Users as Both Driver of Imbalance and Engine of the Solution**
   Part 2 explained who empties stations and how. Flows are not random: they follow highly predictable commuter dynamics (peaks at **8:00–9:00 AM** and **5:00–6:30 PM**) along recurring mobility corridors. Spatial mapping also revealed substantial availability losses from out-of-station abandoned bikes (**over 1,300 in just 2 months**), while net-flow analysis separated chronic end-of-day surplus stations from deficit stations.
   - *Solution refinement:* Rather than generic rewards, self-regulation must be **predictive and hyper-targeted**, focusing incentives along recurring corridors ahead of rush hours. Abandoned bikes can serve as a secondary pool via "opportunistic missions," though not a primary lever given uncertainty over their mechanical condition. Adding user feedback upon abandonment (flagging hardware malfunctions) would further improve maintenance tracking. Crucially, the system must minimize rider friction by suggesting only route-compatible adjustments—nudging individual behavior to yield collective network balance.

3. **The Limits — Fleet Saturation and the Weight of Electric Bikes**
   Part 3 demonstrated that the fleet—constrained to **22 six-bike trucks**—is structurally undersized. With a single-rotation ceiling of **687 bikes/day**, it is overwhelmed by June’s **973 daily movements**. VRP analysis shows single rotations are insufficient: absorbing this volume requires an average of **1.4 rotations per vehicle per day**. Even more critically, logistics are increasingly drained by **electric bikes (VAE)**, whose wear and charging needs force continuous workshop returns.
   - *Final strategic adjustment:* Physical constraints confirm that user self-regulation is not optional—it is an economic survival imperative. The final architecture **separates roles**: heavy logistics (trucks) are reallocated almost exclusively to preventive maintenance and VAE management, while "mechanical" stock rebalancing (moving healthy bikes from A to B) is largely delegated to users through **Regulation Bridges**.

---

## General Conclusion

Our study demonstrates that sustaining Vélib’ Métropole can no longer rely solely on brute logistical force. Confronted with powerful commuter flows and a truck fleet saturated by the technical demands of electric bikes, centralized regulation has reached its physical limits.

To guarantee optimal availability and improve rider experience, tomorrow’s regulation must be **decentralized**. By turning data (breakdown history, flow forecasts, real-time stock levels) into targeted action levers, Vélib’ Métropole can mobilize its millions of daily riders as micro-regulators.

This paradigm shift—from reactive regulation to predictive, incentive-based self-regulation—is the cornerstone for reconciling sustainable mobility, operational cost control, and long-term network resilience.

To translate these conclusions into a concrete operational plan for Vélib’ Métropole, we structure implementation around two pillars: **economic viability** and a **phased rollout**.

### 1. Economic Viability & ROI: Efficiency of the "User Bonus"

Shifting from purely reactive regulation to self-regulation obeys a straightforward economic equation: incentive costs must remain significantly lower than heavy logistical operating costs.

- **Cost of centralized regulation (Trucks):** Including wages, fuel, vehicle maintenance, and urban congestion impacts, moving one bike by truck is estimated at **€1.50 to €3.00 per unit**.
- **Cost of incentive-based self-regulation (Users):** A user bonus is estimated at **€0.50 to €1.00**, delivered as service credits rather than direct cash expenditure:
  - *Regular subscribers:* Loyalty points redeemable upon hitting a threshold for a **free month of subscription**, converting a logistical expense into a customer-retention lever.
  - *Occasional users:* Time credits (free minutes) stored in a virtual wallet for future trips.
- **Profitability:** By delegating local rebalancing to the user community, the operator achieves an estimated **60% to 70% direct cost saving per bike movement**, while simultaneously improving fleet availability.

### 2. Deployment Plan: A Structured Three-Phase Transition

The network’s complexity calls for phased implementation to fine-tune dynamic pricing algorithms and validate user behavior:

- **Phase 1 — Heavy Logistics Specialization (3 months):** Sanctuarize the **15-bike truck** fleet for critical professional missions: technical maintenance and **VAE** management. In parallel, redirect **6-bike trucks** toward recovering "dormant capacity" via data-guided collection of abandoned bikes.
- **Phase 2 — Beta Launch of "Regulation Bridges" (6 months):** Pilot incentive bonuses across **5 critical arrondissements** (including the **Damrémont–Caulaincourt** sector) to calibrate reward levels and enforce anti-gaming safeguards.
- **Phase 3 — Metropolis-Wide Rollout & Predictive Steering (12 months):** Deploy across the entire Greater Paris metropolis. The system transitions to dynamic predictive management capable of anticipating stockouts before they occur, mobilizing users to rebalance the network in real time even during peak congestion when traditional logistics are paralyzed.
