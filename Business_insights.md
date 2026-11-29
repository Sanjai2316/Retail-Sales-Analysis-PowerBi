# Retail Sales Analysis: Business Insights

**Tools:** Python (Pandas) in Google Colab for data preparation · Microsoft Power BI for the dashboard
**Source of this report:** the two-page Power BI dashboard (Sales Overview and Detailed Analysis). Every figure below is read from the dashboard or calculated from the dashboard's own values.

> **How to read this report**
> - Dashboard labels are rounded (for example ₹37K), so percentages and ratios calculated from them are **approximate** (marked with ≈).
> - **Observations** describe what the dashboard shows. **Recommendations** are suggestions, not proven outcomes.
> - The dashboard has no profit, cost, customer or stock data, so no conclusions are drawn about margins, causes or forecasts.

---

## 1. Executive Summary

The dashboard shows **₹85.01K total revenue** from about **1K orders** and **3,996 units sold**, with an **average order value of ₹85.01**, covering the years 2023, 2024 and 2025.

The most important findings:

- **Electronics is the revenue engine.** It earns about 43% of revenue (₹37K) while accounting for only about 25% of units sold.
- **Revenue is concentrated in a few products.** Bluetooth Speaker (₹15.8K) and USB-C Hub (₹12.1K) together bring in about 33% of total revenue.
- **The West region leads** (₹19.7K, ≈23%) and **South is lowest** (₹15.4K, ≈18%).
- **In-Store and Online are close** (₹44K vs ₹41K).
- **About half of revenue (51.36%) comes from orders with no discount.** Higher discount levels do not show a steady rise in revenue.
- **Annual revenue is flat** across 2023–2025 (₹28,496, ₹28,258, ₹28,258).

---

## 2. Key Business Insights

### 2.1 Category-wise revenue

| Category | Revenue | Approx. share of total |
|---|---|---|
| Electronics | ₹37K | ≈43% |
| Home & Kitchen | ₹18K | ≈21% |
| Sports | ₹17K | ≈20% |
| Stationery | ₹13K | ≈15% |

**Business significance:** Electronics earns slightly more than Home & Kitchen and Sports combined (₹37K vs ₹35K), so overall revenue depends heavily on this one category. Stationery contributes the least.

### 2.2 Category-wise quantity sold

| Category | Units sold | Approx. revenue per unit* |
|---|---|---|
| Home & Kitchen | 1,049 | ≈₹17 |
| Electronics | 1,012 | ≈₹37 |
| Stationery | 994 | ≈₹13 |
| Sports | 941 | ≈₹18 |

*Calculated as category revenue ÷ units, using rounded dashboard values.

**Business significance:** Units sold are fairly even across categories (941 to 1,049, a spread of about 11%), but revenue is not. The revenue gap is therefore driven mainly by **value per unit**, not by selling more items. Electronics earns roughly twice (or more) the revenue per unit of any other category.

### 2.3 Regional sales performance

| Region | Revenue | Approx. share |
|---|---|---|
| West | ₹19.7K | ≈23.2% |
| East | ₹17.0K | ≈20.0% |
| Central | ₹16.6K | ≈19.5% |
| North | ₹16.2K | ≈19.1% |
| South | ₹15.4K | ≈18.1% |

From the Regional Category Revenue chart (Detailed Analysis page):

- **West leads in Electronics by a clear margin** (₹9.1K vs ₹6.5K–₹7.3K in other regions) and is also highest in Sports (₹4.2K).
- **South is lowest in Electronics (₹6.5K) and Home & Kitchen (₹2.9K).**
- **Stationery is almost even across regions** (₹2.4K to ₹2.8K), so it does not explain regional differences.

**Business significance:** West earns about ₹4.3K (≈28%) more than South. Because Electronics is the largest category, much of the regional gap comes from Electronics sales.

### 2.4 Top and low-performing products

| Rank | Product | Revenue |
|---|---|---|
| 1 | Bluetooth Speaker | ₹15.8K |
| 2 | USB-C Hub | ₹12.1K |
| 3 | Wireless Mouse | ₹8.6K |
| 4 | Yoga Mat | ₹8.2K |
| 5 | Storage Basket | ₹7.3K |
| 6 | Water Bottle | ₹7.2K |
| 7 | Desk Organizer | ₹5.8K |
| 8 | Resistance Bands | ₹5.6K |
| 9 | Notebook Set | ₹4.1K |
| 10 | Ceramic Mug | ₹3.7K |
| 11 | Running Socks | ₹3.6K |
| 12 | Gel Pen Pack | ₹2.9K |

- The **top 2 products ≈ 33%** of total revenue, and the **top 4 ≈ 53%**.
- The **bottom 4 products ≈ 17%** of total revenue.
- Bluetooth Speaker earns about 5× the revenue of Gel Pen Pack.
- The top three products add up to about ₹36.5K, close to the Electronics category total of ₹37K. This suggests most Electronics revenue comes from these three products. (The category of USB-C Hub is not directly shown in the dashboard, so this cannot be fully confirmed.)
- Two of the four lowest products, Notebook Set and Gel Pen Pack, are Stationery items (shown in the transaction table), which is consistent with Stationery being the lowest-earning category.

### 2.5 Sales channel performance

| Channel | Revenue | Approx. share |
|---|---|---|
| In-Store | ₹44K | ≈52% |
| Online | ₹41K | ≈48% |

**Business significance:** The channels are close. In-Store is ahead by about ₹3K (≈7%), but the dashboard does not show whether this gap is meaningful or what drives it. Neither channel can be treated as secondary.

### 2.6 Discount-related sales

| Discount level | Share of revenue |
|---|---|
| 0% (no discount) | 51.36% |
| 5% | 16.87% |
| 10% | 14.60% |
| 15% | 17.17% |

- Orders with **no discount produce just over half of revenue** (about ₹44K). All discounted orders together produce about 48.6%.
- Among discounted orders, revenue does **not rise steadily with the discount**. The 10% level is lowest and the 15% level is only slightly above 5%.

**What cannot be confirmed:** The dashboard does not show the number of orders at each discount level, profit margin, or what sales would have been without discounts. So it cannot show whether discounts increased sales or reduced profit.

### 2.7 Monthly trends and seasonality

The Monthly Revenue Trend chart plots one line per year (2023, 2024, 2025). Monthly revenue mostly ranges between about ₹1.2K and ₹3.9K. Points that can be read clearly:

- **Highest point:** March 2025 (≈₹3.9K). **Lowest point:** September 2025 (≈₹1.2K).
- March also looks strong in 2024 (≈₹3.2K). April 2023 (≈₹3.4K) and October 2024 (≈₹3.4K) are other peaks.
- January appears low in 2024 and 2025 (labels near ₹1.5K–₹1.6K).

**Business significance:** Peaks and dips fall in **different months in different years**, so a consistent seasonal pattern **cannot be confirmed** from this chart. Many data labels overlap, so some month-by-year values cannot be read exactly from the PDF.

### 2.8 Year-over-year revenue

| Year | Revenue |
|---|---|
| 2023 | ₹28,496 |
| 2024 | ₹28,258 |
| 2025 | ₹28,258 |

- From the chart values, revenue fell by about **0.8%** from 2023 to 2024 and was **unchanged** from 2024 to 2025.
- **Business significance:** Revenue has been essentially flat for three years, so no growth trend is visible.
- **Important:** The "YoY-Growth" KPI card shows **49.79**. This does not match the yearly values above and **cannot be confirmed from the dashboard**. It should be checked before being used or quoted. The chart's vertical axis also starts at 28,300, which makes small differences look larger than they are.

---

## 3. Business Recommendations

These are suggestions based on the observations above. Each should be tested before being treated as a proven action.

| # | Based on this observation | Suggested action |
|---|---|---|
| 1 | Bluetooth Speaker and USB-C Hub bring in ≈33% of revenue. | Make sure these two products are always in stock and well displayed, and track them closely. Consider promoting related Electronics (such as Wireless Mouse, the third-highest product) alongside them. |
| 2 | Stationery earns the least (₹13K), and Gel Pen Pack (₹2.9K) and Notebook Set (₹4.1K) are among the lowest products. | Test bundling these low-value items with higher-value purchases, or review their pricing and shelf space, instead of relying on them for growth. |
| 3 | South is the lowest region (₹15.4K) and is lowest in Electronics (₹6.5K) and Home & Kitchen (₹2.9K). | Look into why South trails in these two categories, for example product availability or local promotions, using West's Electronics performance (₹9.1K) as a comparison point. |
| 4 | Revenue at 5%, 10% and 15% discounts is similar and does not rise steadily, and 51% of revenue comes with no discount. | Run a controlled test of different discount levels, and add order counts and profit margin to the dashboard so discounts can be judged properly. |
| 5 | In-Store (₹44K) and Online (₹41K) are close. | Keep investing in both channels instead of shifting effort to one. Compare category performance by channel in a future version. |
| 6 | Yearly revenue is flat (≈₹28.3K each year) and monthly peaks fall in different months each year. | Plan stock and campaigns using each year's monthly data rather than a fixed seasonal assumption. Investigate the low point in September 2025 and the strong March in 2024 and 2025. |
| 7 | The YoY-Growth card (49.79) conflicts with the yearly revenue values. | Review and correct the growth measure so the dashboard reports growth that matches the data. |

---

## 4. Key Findings

1. **Electronics generates about 43% of revenue (₹37K)** while contributing only about 25% of the 3,996 units sold, so revenue depends on value per unit more than volume.
2. **Two products bring in about a third of revenue.** Bluetooth Speaker (₹15.8K) and USB-C Hub (₹12.1K) together account for about ₹27.9K of ₹85.01K.
3. **West is the strongest region (₹19.7K, ≈23%) and South the weakest (₹15.4K, ≈18%).** West's Electronics revenue (₹9.1K) is the largest single regional-category value on the dashboard.
4. **Annual revenue is flat:** ₹28,496 in 2023, ₹28,258 in 2024 and ₹28,258 in 2025, about a 0.8% fall followed by no change.
5. **51.36% of revenue comes from orders with no discount,** and revenue at 5%, 10% and 15% discounts (16.87%, 14.6%, 17.17%) does not rise steadily as the discount increases.

---

## 5. Notes and Limitations

- All values come from the dashboard PDF. Percentages and ratios calculated from rounded labels are approximate.
- "Total Orders" is displayed as **1K** and "Total Quantity" as **4K** on the KPI cards. The exact quantity (3,996) is confirmed by the transaction table total and the category chart. The exact order count cannot be confirmed from the dashboard.
- The **YoY-Growth (49.79)** card cannot be reconciled with the yearly revenue values (see section 2.8).
- Some monthly data labels overlap, so not every month-by-year value can be read exactly.
- The dashboard contains no profit, cost, customer or inventory data, so the findings describe **sales patterns only**. No causes, forecasts or statistical significance are claimed.
- The "Sum of DiscountPct" total (5,115) in the transaction table is a sum of percentages and is not a meaningful business measure on its own.

---

## Project Summary

| Item | Detail |
|---|---|
| Project | Retail Sales Analysis |
| Data preparation | Python (Pandas), Google Colab |
| Dashboard | Microsoft Power BI (2 pages: Sales Overview, Detailed Analysis) |
| Key metrics | Total Revenue, Total Orders, Total Quantity, Average Order Value, YoY Growth |
| Analysis areas | Category, region, product, channel, discount, monthly trend, year-over-year |
