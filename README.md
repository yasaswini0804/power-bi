# AI-Assisted Retail and Sales Dashboard

## Overview

The **AI-Assisted Retail and Sales Dashboard** is a retail sales
analysis and business-intelligence project built in Microsoft Power BI.
The dashboard presents key sales metrics and interactive visualizations
to help users explore retail performance by month, product category, and
region.

> **Scope note:** This documentation is based on the dashboard
> screenshot provided. The screenshot shows Power BI visuals and
> filters, but does not establish which AI models or AI-powered
> features, if any, are implemented.

## Dashboard at a glance

The screenshot displays these KPI values:

  Metric             Displayed value
  ---------------- -----------------
  Total Orders                    20
  Total Profit                   52K
  Total Sales                   285K
  Total Quantity                  41

The values above are reproduced as displayed in the screenshot. Their
units, currency, calculation definitions, and filter context are not
visible.

## Dashboard visuals

-   **Monthly sales:** A line chart showing total sales by month.
-   **Sales by product category:** A horizontal bar chart showing the
    sum of sales amount by product category.
-   **Sales by region:** A doughnut chart showing the regional
    distribution of total sales.
-   **KPI cards:** Summary cards for orders, profit, sales, and
    quantity.

## Interactive filters shown

### Region

-   East
-   North
-   South
-   West

### Product category

-   Electronics
-   Fashion
-   Groceries
-   Home & Living
-   Home Appliances

The filters are intended to let users explore the dashboard for selected
regions and product categories.

## Technology

Visible from the screenshot: - Microsoft Power BI

Possible supporting technologies, to be confirmed from the project
files: - Power Query for data preparation - DAX for measures and
calculations - Excel or CSV as a data source

Do not list these supporting technologies as implemented until they have
been verified in the `.pbix` file.

## How to open

1.  Install or open Microsoft Power BI Desktop.
2.  Open the project's `.pbix` file.
3.  If Power BI prompts for a data source, reconnect it to the original
    dataset.
4.  Refresh the data, if appropriate.
5.  Use the Region and Product Category filters to explore the report.

The screenshot alone does not include the `.pbix` file or source
dataset, so those files must be supplied separately.

## Suggested repository structure

``` text
AI-Assisted-Retail-Sales-Dashboard/
├── README.md
├── Documentation/
│   └── Project_Documentation.md
├── Dashboard/
│   └── Retail_Sales_Dashboard.pbix
├── Dataset/
│   └── retail_sales_data.xlsx
└── Images/
    └── dashboard_screenshot.png
```

These are suggested filenames and folders, not files confirmed to exist.

## Limitations and items to verify

Before publishing or submitting the project, verify: - The source
dataset and its licence or permitted use. - The meaning, units, and
currency of each KPI. - The DAX definitions for orders, profit, sales,
and quantity. - The exact month field and date range used in the line
chart. - Whether the dashboard contains any actual AI or forecasting
functionality. - Whether the report has been tested with each slicer
selection.

## Project documentation

See
[`Documentation/Project_Documentation.md`](Documentation/Project_Documentation.md)
for the project description, objectives, dashboard components, workflow,
testing considerations, and future enhancements.
