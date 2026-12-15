# 4G/5G Feature Trial Impact Analyzer — Version 1.4

A static browser-based demonstration app for comparing network-level and cell-level 4G/5G feature-trial KPIs.

## What's included
- Trial setup and configurable acceptance-screening criteria.
- Manual KPI entry and Excel import/export using the supplied template.
- Telecom KPI library with editable KPI metadata.
- Network-level comparison and cell-level unweighted mean analysis.
- Cell-level success distribution and KPI-wise cell ranking.
- **14-day daily KPI trend chart:** 7 pre-trial days and 7 post-trial days, with a feature-activation boundary. Select DL User Throughput, RRC Setup Success Rate or Call Drop Rate.
- Management report export, print / save as PDF, and AI prompt generation for manual use in an approved AI assistant.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in a modern browser.
3. Select **Load sample trial + 14-day trends**.
4. Open **03 · Analysis** to view KPI comparisons and the daily trend chart.

## Important data note
The built-in 14-day daily trend values are synthetic demonstration data. They are separate from the KPI observations used for the acceptance-screening calculation and must not be treated as operator measurements or engineering evidence. Replace them with validated daily data before using this visualization for a real trial. Cell-level means are unweighted descriptive averages, not traffic-weighted network KPIs. The rule-based acceptance result is a configurable screening aid, not a universal 3GPP/operator standard or proof of causality/statistical significance.

## Dependencies
Chart.js and SheetJS are loaded from public CDNs, so internet access is required for charts and Excel features. The core static page can be opened locally without a backend. No data is uploaded to a server by this app.

## GitHub Pages
Publish the contents of this folder to the root of a public repository and enable GitHub Pages from the `main` branch (root folder). Ensure `index.html` is in the repository root.


### V1.4.1 chart colour refinement
The 14-day trend chart now uses distinct colours: blue for Days 1–7 (pre-trial) and orange for Days 8–14 (post-trial), including matching point markers. The feature activation boundary remains between Day 7 and Day 8.
