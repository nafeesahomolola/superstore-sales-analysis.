# superstore-sales-analysis.
# Superstore Sales Analysis (Excel Dashboard)

## Business Question
Where does the store make money, and where does it lose it?

## Data
Superstore orders dataset (Kaggle): 10,194 orders over the period of 3years (2023-2026), covering sales, profit, discounts, products, customers, regions

## Tools
Excel: Power Query, PivotTables, Pivot Charts, Slicers, Calculated fields

## Data Cleaning
- Checked for blanks
- Confirmed the data types in each column
- Added helper columns: Year, Month, Ship Days, Profit Margin, Discount Band
- Calculated Margin as Profits/Sales. 

## Dashboard
![Dashboard](superstore_sales_analysis/dashboard.png)
Total Sales: $2.3M | Total Profit: $292K | Margin: 12.6%

## Key Insights
1. Furniture sells a lot but barely earns profit.  Its margin is 2.6%, against about 17% for Office Supplies and Technology. Tables, Bookcases, Supplies lose money
2. Heavy discounts cause the losses. Margin falls from 30% (no discount) to 12% (20% discount) and turns negative from above 20%
3. Sales are growing and seasonal over time
4. Loss-making states are discount problems. In Texas, Ohio, Illinois and Pennsylvania, orders are discounted over 20% (about 58% off on average)
5. The top customer loses money. About 94% of his purchases were discounted above 20%. Our most profitable customers buy mostly at full price

## Recommendation
- Cap discounts at 20%, and lower for Tables, Supplies and Storage

