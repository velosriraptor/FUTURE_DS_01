# Business Sales Performance Analytics

**Future Interns | Data Science & Analytics (DS) | Task 1**

## Objective
Analyze sales data to find revenue trends, top products, high-value categories and regional performance, and recommend where the business should focus.

## Dataset and tools
- [Superstore Sales Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final) (2014 to 2017)
- Python, pandas, Matplotlib, Jupyter Notebook, Power BI
- Cleaning: removed duplicate rows and converted order dates to date format

## Dashboard
![Superstore Sales Performance Dashboard](dashboard.png)

Open `sales_dashboard.pbix` in Power BI Desktop to use the interactive version.

## Key metrics
| Metric | Value |
|---|---|
| Total sales | $2,297,201 |
| Total profit | $286,397 |
| Profit margin | 12.5% |
| Orders | 5,009 |
| Average order value | $458.61 |

## Key insights
1. **Growth:** Sales rose 51% from 2014 to 2017. Margin slipped from 13.4% in 2016 to 12.7% in 2017.
2. **Products:** The Canon imageCLASS 2200 Copier leads with $61.6K sales and $25.2K profit. Three of the top 10 products by sales lose money.
3. **Categories:** Technology (17.4% margin) and Office Supplies (17.0%) perform well. Furniture earns only 2.5%.
4. **Loss-makers:** Tables (-$17.7K), Bookcases (-$3.5K) and Supplies (-$1.2K).
5. **Regions:** West is strongest (14.9% margin). Central is weakest (7.9%) and has the highest average discount (24.0%).
6. **Discounts:** Every discount level of 30% or more loses money. Together these sales total about $363K and lose about $135K.

## Recommendations
1. **Cap discounts at 20%**, with approval required for exceptions.
2. **Review discounting in the Central region**, where the average is 24% against 11% in the West.
3. **Fix pricing for Binders, Machines and Tables**, which have the highest average discounts (26% to 37%).
4. **Grow high-margin lines:** Copiers, Paper and Accessories.
5. **Investigate Supplies separately.** It loses money despite a low average discount (7.7%).

## Limitations
The link between discounts and losses is an association in historical data. Lower discounts may also reduce sales volume, so test the cap before applying it everywhere.
