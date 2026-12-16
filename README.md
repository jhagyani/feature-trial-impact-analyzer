# 4G/5G Feature Trial Impact Analyzer

A browser-based telecom analytics application for evaluating 4G/5G feature trials using network-level and cell-level KPI observations. It helps RAN engineers compare pre-trial and post-trial performance, investigate KPI trade-offs, assess configured guardrails and prepare an executive trial summary.

**Live application:** https://jhagyani.github.io/feature-trial-impact-analyzer/

## Key capabilities

- **Trial setup:** Define trial details, observation periods, improvement thresholds and configurable acceptance-screening criteria.
- **Flexible KPI input:** Add observations manually or import them from Excel.
- **Network-level analysis:** Compare directly entered or imported network KPI Pre/Post values.
- **Cell-level analysis:** Assess individual cell KPI performance, calculate descriptive unweighted cell means, review improvement distributions and rank cells within each KPI.
- **Excel validation and export:** Validate required fields, KPI directions, numeric values, duplicate observations and daily-series completeness before importing. Export the current workspace to Excel.
- **Daily Network KPI trends:** Display a separate 14-day trend chart for every imported Network KPI. Days 1–7 are Pre-trial; Days 8–14 are Post-trial. Each chart shows the feature-activation boundary and the KPI's unit.
- **Guardrail investigation:** Identify adverse KPI movements against configured tolerances and prioritise engineering review.
- **Executive Summary and reports:** Review network-level outcomes, engineering risks and daily KPI trends; print or export an executive report.
- **AI-assisted interpretation:** Generate a structured prompt containing trial context and KPI results for use with ChatGPT or another approved AI assistant.

## Excel workbook format

The application can generate an Excel template from KPI Data → Download Excel template. The workbook contains:

### KPI_Data
Pre-trial and post-trial KPI observations for Network and Cell levels. Cell-level records require a Cell ID; Network-level records must have a blank Cell ID.

### Daily_Network_KPI
Actual daily measurements for Network-level KPIs. Enter exactly 14 rows for every Network KPI you want to chart, using Day_Number 1–14. KPI name, category, unit and direction must match the corresponding Network KPI record in KPI_Data.

### Instructions
Workbook guidance and field definitions.

**Important:** Only upload real, validated measurements when analysing an actual trial. Do not publish confidential operator, customer, site or employer data in this public repository. Use a blank template or anonymised demonstration data for public examples.

## Run locally

1. Download or clone this repository.
2. Open index.html in a modern web browser.
3. Use Trial Setup to enter the trial details and acceptance-screening criteria.
4. Open KPI Data and either add observations manually or download the Excel template, populate it and import it.
5. For daily charts, enter 14 actual daily values for each Network KPI in Daily_Network_KPI.
6. Open Analysis to review KPI comparisons, cell-level results and all imported daily trend charts.
7. Open Executive Summary to review the management and engineering views and export the report.

## Technology stack

- HTML5
- CSS3
- Vanilla JavaScript
- Chart.js for charts (https://www.chartjs.org/)
- SheetJS for Excel import/export (https://sheetjs.com/)
- Browser local storage for the local workspace

## Data handling and limitations

- This is a static, browser-based application; it does not require a backend server.
- The workspace is saved in the browser's local storage on the device where it is used. It is not automatically synchronised across browsers or devices. Export important workspaces to Excel as a backup.
- The application does not send KPI records to a server. Excel processing and analysis run in the browser.
- Chart.js and SheetJS are loaded from public CDNs. An internet connection is required to load these libraries and use chart and Excel functionality.
- Cell-level means are unweighted arithmetic averages of the entered cells. They are descriptive and are not traffic-weighted network KPIs.
- Network-level KPI results are separate network aggregate observations entered or imported by the user.
- Acceptance criteria are configurable screening rules, not universal 3GPP or operator standards.
- Pre/Post comparisons alone do not prove causality or statistical significance. Validate counter definitions, traffic mix, busy-hour comparability, data completeness, sample coverage and configuration changes before drawing engineering conclusions.
- **AI integration status:** The current version generates a structured prompt for use with an external AI assistant. It does not directly call an AI API or autonomously generate verified root causes.

## GitHub Pages deployment

The live site is published from the root of the main branch using GitHub Pages. The main application entry point is index.html.

## Project links

- **Live application:** https://jhagyani.github.io/feature-trial-impact-analyzer/
- **Source repository:** https://github.com/jhagyani/feature-trial-impact-analyzer
