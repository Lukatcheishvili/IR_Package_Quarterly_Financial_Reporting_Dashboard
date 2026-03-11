#  IR Package — Quarterly Financial Reporting Dashboard

> An investor relations Power BI dashboard built to deliver quarterly financial performance reporting for JSC Bank of Georgia — covering financial highlights, income statement, balance sheet, key ratios, and segment-level breakdowns in a single interactive report.

---

##  Background

This dashboard was developed during my tenure at **JSC Bank of Georgia** as a tool to streamline the quarterly investor relations (IR) reporting process. Rather than static slides or spreadsheets, this Power BI report gives IR teams and analysts a dynamic, filterable view of the bank's financial performance — built to match the rigor and presentation quality expected in institutional investor communications.

---

##  File

| File | Description |
|------|-------------|
| `IR_Package_Quarterly_Presentation_-_For_Power_BI.pbix` | Main Power BI report file |

---

##  Report Pages

| Page | Description |
|------|-------------|
| **Cover Page** | Branded entry slide with quarter/period context |
| **Financial Highlights** | KPI cards for key metrics; filterable by segment and quarter |
| **Income Statement** | Interactive P&L with Q-o-Q and Y-o-Y change analysis, line charts, and pie chart breakdown |
| **Balance Sheet** | Asset/liability breakdown with trend lines and period-over-period comparison tables |
| **Ratios** | Key performance and financial ratios tracked over time |
| **Additional Data** | Supplementary data tables for deeper analysis |

---

##  Features

- **Dynamic slicers** — filter by quarter, business segment, and reporting line across all pages
- **Q-o-Q & Y-o-Y tables** — pivot tables showing period-over-period changes in both amount and percentage
- **Trend charts** — line and combo charts for tracking performance across quarters
- **Dual-currency support** — figures displayed in GEL (Georgian Lari) and FC (Foreign Currency) where applicable
- **Custom visuals** — includes custom pie chart and tooltip visuals for enhanced interactivity
- **Clear/reset buttons** — action buttons to reset slicer selections on each page
- **DAX-powered data model** — Balance Sheet and Income Statement measures built with SWITCH logic for clean, maintainable DAX

---

##  Tech Stack

- **Power BI Desktop** (.pbix)
- **DAX** — for calculated measures and KPIs
- **Custom Visuals** — `pieChartNew`, `testTooltip`
- **Data Model** — structured around `Balance_Sheet` and `Income_Statement` fact tables with supporting dimension tables

---

##  Getting Started

1. Clone or download this repository
2. Open `IR_Package_Quarterly_Presentation_-_For_Power_BI.pbix` in **Power BI Desktop**
3. Connect to your data source (replace the existing data model with your own financial data)
4. Refresh the data model
5. Use the slicers on each page to explore quarterly performance

> **Note:** The `.pbix` file contains the report layout and data model structure. Sensitive financial data has been removed. You will need to connect your own data source.

---

##  Data Model Notes

The report is built around two primary fact tables:

- `Balance_Sheet` — hierarchical balance sheet line items with GEL and FC columns
- `Income_Statement` — P&L line items with quarterly grain

Key DAX pattern used throughout:

```dax
EVALUATE
SWITCH(
    'Balance_Sheet'[Balance_Sheet],
    "Net loans, finance lease and factoring receivables, GEL", ...
    "Client deposits and notes, LC", ...
)
```

Slicers control segment-level and reporting-line-level filtering globally across pages via cross-filtering relationships.

---

##  Use Cases

- Quarterly investor relations reporting
- Board-level financial presentations
- Internal management reporting
- Template base for other banks or financial institutions

---

##  Contributing

This is a portfolio project. Feel free to fork and adapt it for your own institution's IR reporting needs. Pull requests with layout improvements or DAX optimizations are welcome.

---

##  License

MIT License — free to use and adapt with attribution.

---

*Built with Power BI | JSC Bank of Georgia | Investor Relations*
