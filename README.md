# Vélib’ Métropole — Urban Mobility, Logistics & Incentive Design

Statistical case study of station imbalances across the Paris **Vélib’ Métropole** bike-sharing network (BSc Statistics, Université Bretagne Sud — Grade for Statistical Case Studies UE: **17.06/20**).

**Team:** Manon Roux--De Oliveira, Clarence Bosser, Gaétan Lagathu.

### Documentation & Reports

- **[Executive Summary (English)](SUMMARY_EN.md)** — Publication-grade 2–3 page synthesis of methodology, key metrics, incentive design, and roadmap.
- **[Full Report Translation (English)](REPORT_EN.md)** — Complete, faithful English translation of all 53 pages.
- **[Original Report (French PDF, 53 pages with figures)](etude_de_cas_velib.pdf)** — Original French case study including all charts, Kaplan–Meier plots, and maps.

---

## Problem Statement

Urban bike-sharing networks suffer from structural spatial and temporal imbalances: commuter flows repeatedly saturate central stations while emptying peripheral ones, compounded by broken bikes, vandalism, and limited redistribution fleet capacity (80 vehicles carrying 6 to 15 bikes each).

**Question:** How can statistical analysis of station-level usage, demand flows, and maintenance constraints inform a more resilient station regulation strategy?

---

## Study Structure

The study covers the full operational lifecycle of a bike across **1,443 stations** (minute-by-minute occupancy and regulation logs across **February and June 2023**):

1. **Data Ingestion & Cleaning** (`Notre_code/code_velib.Rmd`)
   - Unified import and cleaning pipeline across user rides, station occupancy, inter-station regulation, workshop transfers, abandoned bikes, and fleet tables.
2. **Network State & Direct Regulation** (`Notre_code/code_velib_partie_2.Rmd`)
   - Data validation & anomaly filtering (negative stock checks, e-bike/mechanical totals, illogical self-transfers).
   - Crisis indicators measuring time spent completely empty (0 bikes) or saturated (0 free docks).
   - **Kaplan–Meier survival analysis** of station depletion/saturation cycles, computed per month to prevent bias from the inter-month observation gap.
3. **User Demand, Maintenance & Fleet Capacity** (`Notre_code/code_velib_partie_3.Rmd` & report)
   - Analysis of commuting trajectories, user-reported issues, workshop repair/re-injection flows, and truck transport capacity, showing the physical limits of purely manual rebalancing.
4. **Incentive-Based Self-Regulation Proposal** (Report synthesis)
   - Proposed a **user reward mechanism** encouraging voluntary redistribution (taking or returning bikes at critical stations), paired with an explicit discussion of **reward-exploitation risks** and safeguards.

---

## Contents

- [`SUMMARY_EN.md`](SUMMARY_EN.md) — Executive scientific summary (English).
- [`REPORT_EN.md`](REPORT_EN.md) — Complete translation of the 53-page report (English).
- [`etude_de_cas_velib.pdf`](etude_de_cas_velib.pdf) — Original 53-page report (French, with all figures and maps).
- [`Notre_code/`](Notre_code/) — R Markdown analysis scripts (`tidyverse`, `readxl`, `lubridate`, `janitor`, `ggplot2`).

> **Note on data:** Raw hackathon datasets are not included in this repository; script paths must be pointed to a local copy of the Vélib’ hackathon Excel archives to re-run the R Markdown files.
