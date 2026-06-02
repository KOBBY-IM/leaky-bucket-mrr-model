# 🪣 Leaky Bucket Revenue Retention Model

> A monthly MRR waterfall that shows exactly where recurring revenue is won and lost — and scores how badly the bucket leaks.

## Overview

![MRR Waterfall Chart](assets/waterfall-chart-preview.png)

Most revenue models show a single top-line number drifting up or down. This model breaks **every month** into five distinct movements and visualises them as a floating waterfall, so you can see at a glance whether growth is coming from new logos or whether expansion is quietly being eaten by churn.

The headline metric is the **Leak Score** — the share of starting MRR lost to churn and contraction each month.

## The Five MRR Movements

| Movement | Definition |
|---|---|
| **Starting MRR** | Total MRR at the start of the month |
| **+ New** | Revenue from brand-new customers signing up |
| **+ Expansion** | Additional revenue from existing customers upgrading |
| **− Churned** | Revenue lost from full cancellations |
| **− Contraction** | Revenue lost from downgrades |
| **= Ending MRR** | Starting + New + Expansion − Churned − Contraction |

**Net New MRR** = New + Expansion − Churned − Contraction  
**Leak Score %** = (Churned + Contraction) ÷ Starting MRR × 100

## Leak Score Benchmarks (B2B SaaS, 2024–2025)

| Score | Status | Meaning |
|---|---|---|
| **< 10%** | 🟢 Healthy | Best-in-class monthly gross leak |
| **10–20%** | 🟡 Warning | Monitor closely — review retention strategy |
| **> 20%** | 🔴 Critical | Urgent action needed |

> These thresholds match the conditional formatting in the workbook. Industry benchmarks vary — best-in-class B2B SaaS typically targets below 5% monthly gross churn.

## Workbook Structure

| Sheet | Purpose |
|---|---|
| 📋 **Instructions** | Concept, usage guide, colour key, and metric definitions |
| 📥 **Raw Data** | Source CSV import (transaction-level) |
| 🐍 **Python Transform** | Full pandas transformation code (classify_movement, groupby aggregation, churn re-keyed to end_date) alongside Excel SUMPRODUCT equivalents — with a validation table confirming both approaches produce identical outputs across all 4 metrics. The dual approach is deliberate: it demonstrates fluency in both tools and judgment about when to use each. |
| ✏️ **MRR Inputs** | Yellow input cells — the single source of truth all sheets read from |
| 📊 **Waterfall Chart** | Chart reference data + the monthly MRR waterfall |
| 📈 **Exec Dashboard** | One-page executive summary with KPIs and the waterfall |
| 🔧 **Scenarios** | Best / base / worst-case projections |
| 🔍 **Churn Analysis** | Deep-dive into cancellations and downgrades: churn by reason code (6 codes across 600 events), refund impact, feedback theme breakdown (too expensive / missing features / switched to competitor), 5 churn risk signals including the upgrade-then-churn paradox, 6 strategic insights written as prioritised business recommendations, monthly churn trend, ROI calculator, and a priority action matrix with estimated MRR impact per initiative. |

## How to Use

1. Open **✏️ MRR Inputs** — 2024 data is pre-loaded from the source CSVs.
2. Edit the **yellow input cells** to enter your own monthly figures.
3. All formulas, charts, and the dashboard update automatically.
4. Read the story off **📊 Waterfall Chart** (detail) or **📈 Exec Dashboard** (summary).
5. Use **🔧 Scenarios** to model growth/retention sensitivities.

## Reading the Waterfall

Each month's bar is a floating stack:

- **Grey base** = Starting MRR (what you already had)
- **Green / teal** = New + Expansion stacked on top (inflows)
- **Red / amber cap** = Churned + Contraction sitting just under the gross peak (the leaks)
- **Line** = Leak Score % on the secondary axis (0–12%)

The wider the red/amber cap, the worse the leak that month.

## Colour & Cell Conventions

| Style | Meaning |
|---|---|
| 🟡 Yellow cells | Input cells — enter your data here |
| ⬜ White cells | Formula cells — do not edit |
| Blue text | Hardcoded input values |
| Black text | Formula-calculated values |
| Green text | Values linked from other sheets |

## Data Source

Built on RavenStack's 2024 monthly MRR movement data, imported from CSV into **📥 Raw Data** and aggregated through the **🐍 Python Transform** layer.

## Tech

- Microsoft Excel (`.xlsx`) — formulas, native charts, dashboard
- Source data ingested via CSV

---

*The bucket only stays full if you plug the leaks faster than you pour.*