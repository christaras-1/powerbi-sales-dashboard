# Supermarket Sales Dashboard (Power BI)

An interactive Power BI dashboard built on a dummy supermarket sales dataset (5,053 transactions, 2024, 3 branches, 6 product lines). The aim is to show what Power BI does that a spreadsheet can't: linked visuals, shared filters, a slide-out filter panel, and visuals that change what they show on demand.

> The data is dummy data and the project is a demo, not a real analysis.
> Source: [Supermarket Sales](https://www.kaggle.com/datasets/hanif13/supermarket-sales/data), used here as dummy data for demonstration.
> 
## Overview

KPI cards and the main charts. A metric switcher at the top changes the monthly trend and the product line chart between Total Sales, Total Quantity and Transactions.

![Overview](screenshots/overview.png)

## Breakdown

A decomposition tree to explore sales by branch, product line, customer type and payment method, a month-on-month % change heatmap by product line, and a treemap showing each product line's share of sales.

![Breakdown](screenshots/breakdown.png)

## Trends

Rating vs sales by product line (bubble size shows quantity), monthly quantity, and monthly sales for each product line in one small-multiples visual for spotting seasonality.

![Trends](screenshots/trends.png)

## Power BI features used

- **Slide-out filter panel** built with bookmarks and buttons, so the filters stay out of the way until needed
- **Synced slicers** across all three pages, with a Reset filters button
- **Metric switcher** using a field parameter
- **DAX measures** for sales, month-on-month change and share of total
- **Conditional formatting** on the matrix (red to green heatmap)
- **Decomposition tree** and **small multiples**
- **Custom dark theme** (JSON), with consistent card styling
- **Page navigation** buttons

## How to open

1. Download [Supermarket Sales Dashboard.pbix](https://github.com/christaras-1/powerbi-sales-dashboard/raw/refs/heads/main/Supermarket%20Sales%20Dashboard.pbix). It needs **Power BI Desktop** (free, Windows).
2. Open the file. The data loads from the CSV in this repository, so **Refresh** works without any setup. If Power BI asks how to connect, choose **Anonymous**.

## Theme

The custom theme is in `themes/`. To use it in your own report: **View → Themes → Browse for themes**.

## Data

`data/Supermarket Sales.csv`: dummy transaction data covering date, branch, product line, customer type, payment method, quantity, unit price and rating.
