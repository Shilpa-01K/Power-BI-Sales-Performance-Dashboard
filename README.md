# Sales Performance Dashboard — Power BI

An interactive sales analytics report built with **Power BI Desktop**. The project demonstrates data preparation, dimensional modeling, DAX calculations, report interactivity, and basic performance analysis.

## Project overview

The dashboard provides a high-level view of sales performance and lets users explore results by date, product category, region, and product. It includes a main overview page and a region-specific drill-through page.

## Tools and technologies

* **Power BI Desktop** — report development and data modeling
* **Power Query** — data cleaning and transformation
* **DAX** — measures and calculated columns
* **Excel** — source dataset

## Data model

The model follows a star-schema structure with one central fact table and four dimension tables:

* `FactSales` — sales transactions
* `DimCustomer` — customer attributes
* `DimProduct` — product attributes
* `DimRegion` — region attributes
* `DimDate` — date, month, and year attributes

The model contains 120 sales records and uses one-to-many relationships from the dimension tables to `FactSales`, with single-direction filtering.

## Dashboard features

* KPI cards for Total Sales, Total Profit, Total Customers, and Profit Margin
* Sales by Category and Sales by Region visuals
* Monthly Sales Trend
* Sales by Product and Profit by Category visuals
* Year, Month, Region, and Category slicers
* Visual interactions between slicers and charts
* Category-to-product drill-down and drill-up
* Region Details drill-through page
* Custom report-page tooltip
* Bookmarks for Electronics and Furniture views
* Buttons for bookmark actions and page navigation
* Conditional formatting for product sales levels
* Performance Analyzer review of visual execution times

## DAX calculations

The project includes measures such as:

```dax
Total Sales = SUM(FactSales\[SalesAmount])

Total Profit = SUM(FactSales\[Profit])

Average Sales = AVERAGE(FactSales\[SalesAmount])

Total Customers = DISTINCTCOUNT(FactSales\[CustomerID])

Profit Margin % = DIVIDE(\[Total Profit], \[Total Sales], 0)

YTD Sales = TOTALYTD(\[Total Sales], DimDate\[Date])

MTD Sales = TOTALMTD(\[Total Sales], DimDate\[Date])

Previous Year Sales =
CALCULATE(
    \[Total Sales],
    SAMEPERIODLASTYEAR(DimDate\[Date])
)

YoY Growth % =
DIVIDE(
    \[Total Sales] - \[Previous Year Sales],
    \[Previous Year Sales],
    0
)

Previous Month Sales =
CALCULATE(
    \[Total Sales],
    PREVIOUSMONTH(DimDate\[Date])
)

MoM Growth % =
DIVIDE(
    \[Total Sales] - \[Previous Month Sales],
    \[Previous Month Sales],
    0
)
```

Additional calculations include category-specific sales, sales above a threshold, and calculated sales classifications.

## Power Query work

The project exercises Power Query transformations including:

* Removing duplicates and blank rows
* Replacing values
* Splitting and renaming columns
* Checking and changing data types
* Checking for null values
* Trimming and standardizing text
* Filtering rows
* Adding a custom column
* Practicing Merge Queries and Append Queries

The final model retains the separate fact and dimension tables rather than duplicating dimension attributes inside the fact table.

## Repository structure

```text
Power-BI-Sales-Performance-Dashboard/
├── README.md
├── Sales\_Performance\_Dashboard.pbix
├── Dataset/
│   └── PracticeData.xlsx
├── Screenshots/
│   ├── Dashboard\_Overview.png
│   ├── Region\_Details.png
│   └── Performance\_Analyzer.png
└── Documentation/
```

> Use the actual Excel filename in the `Dataset` folder if it differs from `PracticeData.xlsx`.

## Dashboard screenshots

### Main dashboard

!\[Dashboard overview](Screenshots/Dashboard\_Overview.png)

### Region details

!\[Region details](Screenshots/Region\_Details.png)

### Performance Analyzer

!\[Performance Analyzer](Screenshots/Performance\_Analyzer.png)

## How to open the project

1. Download or clone this repository.
2. Open `Sales\_Performance\_Dashboard.pbix` in Power BI Desktop.
3. If Power BI asks for the source workbook, point it to the Excel file in the `Dataset` folder and apply the source-path update.
4. Refresh the data if required.

## Notes

* This is a portfolio practice project built using a sample sales dataset.
* The Power BI report file (`.pbix`) is included so the report can be inspected in Power BI Desktop. GitHub displays the screenshots; it does not render the interactive PBIX report in the repository page.
* Previous-year comparisons may show blank or zero when the source dataset does not contain prior-year transactions.

 ## Dashboard Screenshots

### Sales Performance Dashboard
![Dashboard Overview](Screenshots/Dashboard_Overview.png)

### Region Details
![Region Details](Screenshots/Region-Details.png)

### Performance Analyzer
![Performance Analyzer](Screenshots/Performance_Analyzer.png)

