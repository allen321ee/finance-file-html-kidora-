# Fee Management Dashboard

A static, self-contained HTML dashboard for tracking school fee collection — built for **Kidora Learn ERP** in a blueprint/technical-drawing visual style. No backend, no build step — open the file in a browser and it works.

![Status](https://img.shields.io/badge/status-static%20prototype-blue) ![HTML](https://img.shields.io/badge/HTML-single--file-orange)

## Preview

> Add a screenshot here once you have one:
> `![Dashboard preview](./preview.png)`

## Features

- **KPI cards** — Fee Assigned, Total Fees Collected, Due Fee (Not Yet Paid), Overdue Amount, Collection Rate, Students Pending
- **Collection Funnel** — Enrolled → Fee Assigned → Invoiced → Partially Paid → Fully Settled
- **Collection Trend chart** — cumulative collected vs. outstanding balance, with a **month selector (Jan–Dec)** that redraws the chart dynamically
- **Payment Status Split** — donut breakdown of Paid / Partially Paid / Overdue / Not Assigned
- **This Year vs Last Year** comparison bars
- **5-Year Collection Rate** trend line
- **Payment Mode Breakdown** — UPI, Cash, Bank Transfer, Card, Cheque, with share %, amount collected, and student count per mode
- **Class-wise Fee Collection** — assigned vs. collected, Nursery through Class 12, with a class filter
- **Recent Transactions** table with status badges and a **View All Students** action
- Filters row: Academic Year, Branch, Class, Payment Status, Period
- **Download Fee Report** dropdown (Collection / Outstanding / Class-wise / Payment Mode / Defaulters reports — UI only, not wired to real exports)

## Tech Stack

- Plain **HTML + CSS + vanilla JavaScript** — no frameworks, no build tools
- Inline SVG for all charts (funnel, line trend, donuts, bar charts) — no charting library dependency
- Google Fonts: [Archivo](https://fonts.google.com/specimen/Archivo) & [Archivo Expanded](https://fonts.google.com/specimen/Archivo+Expanded)

## Getting Started

No installation needed.

```bash
git clone <your-repo-url>
cd <your-repo>
open fee_dashboard_standalone.html   # macOS
# or just double-click the file / drag it into a browser tab
```

Optionally serve it locally if you prefer:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/fee_dashboard_standalone.html
```

## File Structure

```
.
├── fee_dashboard_standalone.html   # the dashboard (single file — HTML, CSS, JS all inline)
└── README.md
```

## Customizing the Data

All figures are currently **placeholder/sample data** hardcoded in the HTML. To wire in real numbers:

- **KPI cards** — edit the `.kpi` blocks inside `<div class="kpis">`
- **Collection Trend chart** — edit the `cumulativeCollected` and `outstandingBalance` arrays near the bottom `<script>` block (12 values each, one per month)
- **Payment Status Split / Payment Mode Breakdown** — edit the `stroke-dasharray` / `stroke-dashoffset` values on the donut `<circle>` elements, and the matching table/legend rows
- **Class-wise Fee Collection** — edit the `.bar-group` blocks inside `.bar-chart`
- **Recent Transactions** — edit the `<table>` rows at the bottom of the page

For a production version, you'd likely replace the hardcoded arrays/rows with data fetched from your ERP's API and re-render the SVGs accordingly.

## Roadmap / Ideas

- [ ] Wire "Download Fee Report" to actual CSV/PDF export
- [ ] Wire "View All Students" to a students list/table view
- [ ] Connect filters (Academic Year, Branch, Class, Payment Status) to live data
- [ ] Replace inline SVG charts with a charting library if interactivity (tooltips, zoom) is needed
- [ ] Add responsive/mobile layout

## License

Add a license of your choice (e.g. MIT) if this is going into a public repo.
