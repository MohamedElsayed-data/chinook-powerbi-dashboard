# Chinook Music Store - Power BI Dashboard

An interactive three-page Power BI report built on the public Chinook sample database, a digital music store. It answers two questions a store manager would actually ask: what sells, and where the customers are.

![Sales Overview](sales-overview.PNG)

## What is in it

**Sales Overview** - five KPI cards (Sales, Invoices, Units Sold, Customers, Sales per Invoice), a monthly sales trend, annual sales from 2021 to 2025, and sales by genre. Filtered by Year and Genre.

**Customers & Markets** - its own KPI cards (Sales, Active Countries, Sales per Customer, Customers, Invoices per Customer), top customers by sales, customers by country, and sales by country. Filtered by Year and Country.

**Customer Details** - a hidden drill-through page. Right-click any customer on Customers & Markets and it opens that customer's invoice list with their totals.

![Customer Details](Customer-Details.PNG)

![Customers and Markets](customers-markets.PNG)
## What the numbers say

1. **Rock carries the store.** $826.65, which is 35% of all sales. Rock, Latin and Metal together are 63%.
2. **Sales are concentrated by country.** USA $523 (22%), Canada $304, France $195. The top five countries are 59% of sales.
3. **Revenue is flat.** $449, $481, $470, $478 and $451 across the five years. There is no growth trend to report, only a level line with monthly peaks.
4. **There is no big-spender segment.** The top customer is $49.62, and 58 of the 59 customers have identical invoice and unit counts. Customer value barely varies, which is why a "top customers" comparison says less than it looks like it does.
5. **Transactions are small.** $5.65 per invoice and $39.47 per customer over 412 invoices.

## Data and the choices behind it

- **Source:** the Chinook sample database, a public dataset, loaded from an Excel workbook. The invoice dates in that workbook run from 2021 to 2025.
- **Nulls are kept, not filled.** Company, Composer, contact fields and ReportsTo are empty for many rows because the value does not exist - an individual customer has no company. Filling them would invent data. None of these columns is used in a visual, and the report does not pretend otherwise.
- **A separate date table** drives every time visual, related many-to-one to the invoice date, so year and month filtering works the same way on every page.

## How to open it

Download `Chinook_Analysis.pbix` and open it in Power BI Desktop. The data is embedded in the file, so it opens without the source workbook.

## Tools

Power BI Desktop, Power Query, DAX measures, and a data model with a dedicated date dimension.
