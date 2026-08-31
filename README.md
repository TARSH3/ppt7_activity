# PPT7 Activity — QuickCart Delivery Analytics

**Course:** Visualization of Data, Understanding and Interpretation (UE24CS342AA9)
**Dataset:** Synthetic QuickCart delivery records (1,200 orders, seeded for reproducibility)

## Overview
Applying histograms, density plots, bandwidth selection, and proportion charts to answer real operations questions for a delivery startup.

## Tasks Completed
| Task | Description |
|---|---|
| Task 1 | Histogram at 3 bin widths (4, 20, 50) — identified bimodal distribution (express vs. standard delivery) |
| Q1 Answer | Explained two-peak structure and its business meaning |
| Task 2 | KDE density plot at 3 bandwidths (0.2, 1.0, 2.5) — identified optimal bw to reveal two peaks |
| Q2 Answer | Explained risk of oversmoothing hiding bimodal insight |
| Task 3 | Proportion charts (pie, stacked bar, side-by-side bar) for delivery status by region |
| Q3 Answer | Identified South as worst-performing region; explained why side-by-side bar is best |
| Wrap-up | Business recommendation combining histogram + KDE + regional proportion findings |

## Key Insight
Delivery times are **bimodal** (express ~5h, standard ~18h). The **South region** has a systematic ~8h additional delay requiring immediate staffing attention.

## Files
- `ppt7-activity.ipynb` — Completed activity notebook
- `ppt7-demo.ipynb` — Lecture demo notebook
- `melb_data.csv` — Dataset (used by demo; synthetic data generated inline for activity)
