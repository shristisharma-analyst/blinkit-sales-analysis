# Blinkit Sales Analysis Dashboard

> Guided project from my data analytics coaching course.

## Problem
Understand how Blinkit's grocery sales vary across item types, outlet types, outlet locations and outlet size, so that the business can see where sales are strongest.

## Tools Used
- Power BI (data cleaning, DAX measures, interactive dashboard)

## Dataset
- 8,523 items, 12 columns
- Columns: Item Fat Content, Item Identifier, Item Type, Outlet Establishment Year, Outlet Identifier, Outlet Location Type, Outlet Size, Outlet Type, Item Visibility, Item Weight, Sales, Rating
- Data cleaning: fat content labels were inconsistent (LF, low fat, reg), so they were standardised into Low Fat and Regular

## Dashboard
![Blinkit Dashboard](BlinkIT%20Image.png)

Filters: Outlet Location Type, Outlet Size, Item Type

## Key Metrics
| Metric | Value |
|---|---|
| Total Sales | $1.20M |
| Average Sales per Item | $141 |
| Number of Items | 8,523 |
| Average Rating | 3.9 |

## Key Insights
- Fruits and Vegetables (about $178K) and Snack Foods (about $175K) are the top two item types by sales.
- Low Fat items bring in more sales than Regular items (about $776K vs $425K).
- Tier 3 locations have the highest sales (about $472K), ahead of Tier 2 (about $393K) and Tier 1 (about $336K).
- Supermarket Type1 outlets contribute the most sales (about $788K), far ahead of Grocery Stores and the other supermarket types.
- Outlets established in 2018 show a clear sales peak (about $205K).

## What I Learned
- Cleaning inconsistent category values in Power BI
- Creating DAX measures (Total Sales, Average Sales, Average Rating)
- Building an interactive dashboard with slicers, KPI cards and multiple chart types

## Files
- `BlinkIT Grocery Data.xlsx`: dataset
- `BlinkIT Image.png`: dashboard screenshot
