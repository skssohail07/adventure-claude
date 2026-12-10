# adventure-claude

A Power BI project (PBIP, TMDL + PBIR format) for learning data modeling.

## Layout

- `adventure-claude.pbip`: project entry point (open this in Power BI Desktop)
- `adventure-claude.SemanticModel/definition/`: TMDL model
  - `model.tmdl`, `database.tmdl`, `relationships.tmdl`
  - `tables/*.tmdl`: one file per table
- `adventure-claude.Report/definition/`: PBIR report (pages, visuals)

## Source

- Local SQL Server (`localhost`), database `AdventureWorksDW2022`.
- The views in the `rpt` schema are: Sales, Product, Customer, Date, Territory, Promotion, ResellerSales,
  Reseller, Employee, SalesQuota, SalesReason, SalesReasonBridge and Inventory.
- The raw `dbo` tables are FactFinance, DimAccount, DimOrganization, DimDepartmentGroup and DimScenario.
- All 18 tables are imported (Import mode).

## Already done manually in Power BI Desktop (do not recreate or restructure)

- The star-schema model is built and verified. It has 24 relationships, all dimension (1) to fact (*),
  single direction, on integer keys.
- Order date is the active date relationship. Ship/Due date relationships exist as inactive ones
  (they may be deleted later).
- The Sales Reason Bridge is the only many-to-many exception.
- The current table names are the imported ones: internetsales, resellerSales, salesQuota, inventory,
  customer, date, product, territory, promotion, reseller, employee, salesReason, salesReasonBridge,
  FactFinance, DimAccount, DimOrganization, DimDepartmentGroup, DimScenario.

## Model design (do not change)

- There are 5 fact tables: Internet Sales, Reseller Sales, Sales Quota, Inventory and Finance.
- The shared dimensions are Date, Product, Territory, Promotion and Employee.
- Customer is used by Internet Sales only. Reseller is used by Reseller Sales only.
- There are no dimension-to-dimension and no fact-to-fact relationships.

## To do (in order)

1. Date table marking and sort-by columns
2. Turn off Auto date/time
3. Hide key columns
4. Rename tables to friendly names
5. Clean the raw finance tables
6. DAX measures in a `_Measures` table
7. Report pages
8. Final validation

## Rules

- Show a plan and wait for approval before large edits.
- Do not change the data model (relationships, tables, keys) until the user has approved the change.
- Never edit `.pbix` files.
- Keep TMDL valid: tab indentation, unique `lineageTag`s, and update every reference when renaming
  (relationships, `model.tmdl` `ref table` / `PBI_QueryOrder`, `sortByColumn`, DAX, report visuals).
- Make one Git commit per step, with a clear message.
- Do not touch files outside this folder.
- Power BI Desktop must be closed (or the project reopened) for TMDL edits on disk to take effect.
