# adventure-claude

A Power BI project for learning data modeling. It builds a star schema and a sales dashboard on top of
Microsoft's **AdventureWorksDW2022** sample database.

The project is saved in the **Power BI Project (PBIP)** format, so it is plain text and works with Git:

- the semantic model is stored as **TMDL** files
- the report is stored as **PBIR** JSON files

## Prerequisites

- **Power BI Desktop**, a recent version that can open PBIP projects with TMDL and PBIR.
- **SQL Server** with the [AdventureWorksDW2022](https://learn.microsoft.com/sql/samples/adventureworks-install-configure)
  database restored on `localhost`.
- **Reporting views in the `rpt` schema:** Sales, Product, Customer, Date, Territory, Promotion, ResellerSales,
  Reseller, Employee, SalesQuota, SalesReason, SalesReasonBridge and Inventory.
  These views are **not** included in this repository. You must create them in the database yourself.

The finance tables (FactFinance, DimAccount, DimOrganization, DimDepartmentGroup, DimScenario) are read from
the `dbo` schema as they are.

## Getting started

1. Clone the repository.
2. Open `adventure-claude.pbip` in Power BI Desktop.
3. If Desktop asks for credentials, use Windows authentication for `localhost`.
4. Click **Refresh** to load the data.

> If you edit the TMDL or PBIR files outside Desktop, close Desktop first **without saving** and reopen
> the project afterwards. Desktop does not reload files that change on disk, and saving would overwrite them.

## Repository structure

```
adventure-claude.pbip                  Project entry point (open this)
adventure-claude.SemanticModel/
  definition/
    model.tmdl                         Model settings and table list
    relationships.tmdl                 All relationships
    tables/*.tmdl                      One file per table (columns, partitions, measures)
adventure-claude.Report/
  definition/pages/salesDashboard/     The "Sales Dashboard" page and its visuals
  StaticResources/RegisteredResources/ Custom theme (AdventureDark.json) and KPI icons
CLAUDE.md                              Working notes and rules for AI-assisted changes
THIRD_PARTY_NOTICES.md                 Licenses for third-party assets
```

## Data model

The model is a star schema with **5 fact tables** and the dimensions around them.

| Fact table | Dimensions |
|---|---|
| `internetsales` (Internet Sales) | date, product, territory, promotion, customer |
| `resellerSales` (Reseller Sales) | date, product, territory, promotion, employee, reseller |
| `salesQuota` (Sales Quota) | date, employee |
| `inventory` (Inventory) | date, product |
| `FactFinance` (Finance) | date, DimAccount, DimOrganization, DimDepartmentGroup, DimScenario |

Design rules:

- **Relationship direction:** every relationship runs from a dimension (one side) to a fact (many side),
  in a single direction, on integer keys.
- **Shared dimensions:** Date, Product, Territory, Promotion and Employee are shared across facts.
  Customer is used only by Internet Sales, and Reseller only by Reseller Sales.
- **No cross-links:** there are no dimension-to-dimension and no fact-to-fact relationships.
- **Order date only:** Order date is the only date relationship. The inactive Ship/Due date relationships were
  removed.
- **No bidirectional filters:** `salesReasonBridge` links `salesReason` to `internetsales`, which is the one
  many-to-many case, and it stays single direction. Sales reason measures use `CROSSFILTER(..., Both)` inside
  the measure instead of a bidirectional relationship.
- **Date table:** `date` is marked as the date table. Month and DayOfWeek sort by their number columns.

## Measures

All measures live in the `_Measures` table, grouped in display folders:

| Folder | Measures |
|---|---|
| Internet Sales | Internet Sales Amount, Internet Total Cost, Internet Margin, Internet Margin %, Internet Order Quantity, Internet Orders, Internet Customers, Avg Order Value, Products Sold, Internet Sales PY, Internet Sales YoY %, Sales YoY Arrow, Sales YoY Color |
| Reseller Sales | Reseller Sales Amount, Reseller Total Cost, Reseller Margin, Reseller Margin %, Reseller Order Quantity, Reseller Orders |
| Total Sales | Total Sales Amount, Total Margin, Total Margin % |
| Time Intelligence | Total Sales PY, Total Sales YoY %, Total Sales YTD |
| Sales Quota | Sales Quota, Quota Variance, Quota Attainment % |
| Inventory | Units In, Units Out, Units Balance, Inventory Value |
| Finance | Finance Amount, Finance Actual, Finance Budget, Budget Variance, Budget Variance % |
| Sales Reason | Sales Amount by Reason, Orders by Reason |

Notes:

- **Inventory balances:** Units Balance and Inventory Value are semi-additive. They return the value on the last
  date in the period that has data (`LASTNONBLANK`).
- **Sales quota:** quotas are set per quarter, so the quota measures are meant for quarter or year level.
- **Finance:** amounts mix revenue and expense accounts. Slice the finance measures by account rather than
  adding them up across all accounts.

## Report: Sales Dashboard

The report has one page, **Sales Dashboard** (1280 × 720), with a custom dark theme. Its figures are for Internet Sales.

| Area | Contents |
|---|---|
| Left panel | Slicers: Country, Product, Subcategory, Month, Quarter |
| KPI row | Sales YoY %, Total Sales, Total Customers, Products Sold, Total Orders, Profit, Sales PY |
| Row 2 | Total Orders by Product (top 4), by Category, by Subcategory (top 3) |
| Row 3 | Total Orders and Sales PY by Month, Total Sales by Quarter, Total Sales by Category |
| Row 4 | Total Sales by Country (Azure Maps), Total Sales and Total Orders by Month |

All slicers and visuals cross-filter each other. Colors come from the theme file (`AdventureDark.json`)
instead of being set on each visual.

## Status

Done:

- Star schema with relationships, date table settings, and `_Measures` with 39 measures
- Sales Dashboard page with theme, KPI cards with icons, and charts

Still to do:

- [ ] Turn off Auto date/time
- [ ] Hide key columns
- [ ] Rename tables to friendly names (for example `internetsales` → Internet Sales)
- [ ] Clean the raw finance tables
- [ ] Final validation

## Working on this project

- **One commit per step,** with a clear message.
- **Never commit `.pbix` files.** This repository tracks only the PBIP text format.
- **Keep TMDL valid:** when renaming a table or column, update every reference to it, including relationships,
  `model.tmdl`, DAX and report visuals.

## Credits

- Data: [AdventureWorks sample databases](https://github.com/microsoft/sql-server-samples) by Microsoft.
- KPI icons: [Tabler Icons](https://github.com/tabler/tabler-icons) (MIT). See `THIRD_PARTY_NOTICES.md`.
