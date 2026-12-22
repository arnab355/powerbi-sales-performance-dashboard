# Sales Performance Dashboard (Power BI)

An interactive Power BI sales performance report built on `sales-data.xlsx`, designed to track revenue, order volume, customer reach, and target attainment with dynamic date filtering.

## Dashboard Preview

![Sales Performance Dashboard](assets/dashboard-overview.png)

## Key Features & KPIs
- **KPI Cards:** `Total Sales`, `Average Sales`, `Total Order Count`, `Unique Customers`, and `Target Achievement %` (stored in a dedicated `Analysis` measures table).
- **Conditional Formatting:** `Target Status` dynamically flags performance (`Target Achieved` vs. `Below Target`) based on target achievement rules.
- **Interactive Filtering:** `Order Date` slicer configured for range filtering (`Between`) to inspect shorter and longer periods.
- **Data Refresh Validation:** Appended 5 additional sales records to `sales-data.xlsx` and verified recalculation across all visuals after refresh.

## Additional Views

| Conditional Formatting | Date Range Testing |
| --- | --- |
| ![Target Status Formatting](assets/target-status.png) | ![Order Date Slicer](assets/date-slicer-between.png) |

## Files in This Repository
- `module-11-sales-analysis.pbix` — Power BI report, data model, and DAX measures.
- `data/sales-data.xlsx` — Source sales dataset.
