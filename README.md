# Amazon India Sales Dashboard

**Student:** Rajshree Patel | **Tool used:** Microsoft Excel

## 1. Project overview

The objective of this project is to develop a simple and interactive management dashboard for Amazon India. It helps management monitor sales, profit, product performance, order status, payment methods, fulfilment and geographic performance. The dashboard is designed to make business information easy to understand and support better decision-making, particularly for non-technical managers.

## 2. Dataset

The dataset contains 10,000 records and 13 columns, covering the period from 1 January 2024 to 30 August 2026.

The project addresses four key objectives:

1. Overall Sales & Profit Performance
2. Category & Product Performance
3. Order Status & Revenue Loss
4. Payment, Fulfillment & Geographic Performance

## 3. Data preparation

- **Missing values:** Checked all 13 data columns. No missing values were found.
- **Duplicates:** Checked Order IDs. No duplicate Order IDs were found.
- **Data types:** The `Order_Date` column was stored as text in the raw dataset and converted into proper Excel date values in the cleaned dataset.
- **Created fields:** No additional calculated column was added to the cleaned dataset. Monthly sales and profit summaries were prepared in the calculations sheet.
- **Cancelled and returned orders:** Total Sales and Total Profit calculations include all order statuses, including Cancelled and Returned. Return and cancellation rates were calculated separately.

## 4. KPI definitions

The following Excel formulas were used in the calculations sheet:

- **Total Sales** = `=SUM(AmazonClean[Total_Sales_INR])`
- **Total Profit** = `=SUM(AmazonClean[Profit_INR])`
- **Total Orders** = `=COUNTA(AmazonClean[Order_ID])`
- **Total Units Sold** = `=SUM(AmazonClean[Quantity])`
- **Average Order Value (AOV)** = `=B6/B8`
- **Profit Margin (%)** = `=B7/B6`
- **Return Rate (%)** = `=COUNTIF(AmazonClean[Order_Status],"Returned")/COUNTIF(AmazonClean[Order_Status],"Delivered")`
- **Cancellation Rate (%)** = `=COUNTIF(AmazonClean[Order_Status],"Cancelled")/COUNTA(AmazonClean[Order_ID])`

## 5. Dashboard preview

![Dashboard](screenshots/dashboard.png)


## 6. Key findings

1. **Overall Sales & Profit Performance:** From January 2024 to August 2026, the business generated total sales of ₹15.58 crore and total profit of ₹3.32 crore across 10,000 orders. The overall profit margin was 21.29%, and the average order value was ₹15,579. Sales and profit generally moved in the same direction. However, an increase in total profit did not always result in an improvement in profit margin.

2. **Annual and Monthly Performance:** 2025 recorded the highest full-year sales of ₹5.74 crore and profit of ₹1.22 crore. However, profit margin declined slightly from 21.28% in 2024 to 21.25% in 2025. In 2026 (January–August), profit margin improved to 21.36%. Monthly sales and profit fluctuated throughout the analysed period, with no clear recurring seasonal pattern. Since 2026 covers only eight months, its total sales and profit should not be directly compared with the full-year figures of 2024 and 2025.

3. **Category & Product Performance:** Electronics & Mobiles generated the highest category sales of ₹12.36 crore and profit of ₹2.63 crore, contributing approximately 79.3% of total sales. Pantry & Groceries recorded the lowest category sales but the highest category profit margin at 21.59%. Laptop Backpack ranked first among the top 10 products, generating ₹2.65 crore in sales.

4. **Order Status & Revenue Loss:** 81.47% of orders were delivered, while 8.68% were shipped, 5.00% were cancelled and 4.85% were returned. The overall return rate was 5.95%, calculated against delivered orders, while the cancellation rate was 5.00% of total orders. Electronics & Mobiles had the highest category return rate at 5.39%, while Apparel & Fashion had the highest cancellation rate at 5.74%.

5. **Payment, Fulfillment & Geographic Performance:** UPI generated the highest payment-method sales of ₹7.85 crore and profit of ₹1.67 crore, contributing approximately 50.4% of overall sales. However, Amazon Pay Later recorded the highest payment-method profit margin at 21.96%. Amazon (FBA) generated the highest fulfilment sales of ₹10.75 crore and profit of ₹2.29 crore, contributing approximately 69.0% of overall sales. Seller Flex recorded the highest fulfilment profit margin at 21.84%. Maharashtra recorded the highest state-wise sales at ₹2.96 crore and the highest order count, while Karnataka recorded the highest state-wise profit margin at 21.60%.

## 7. Recommendations

1. **Monitor Profitability Alongside Sales:** Track profit margin along with total sales and profit to understand whether business growth is also improving profitability. Review product-level and operational costs to identify opportunities for better margins.

2. **Investigate Returns and Cancellations:** Examine the reasons behind the higher return rate in Electronics & Mobiles and the higher cancellation rate in Apparel & Fashion. Product feedback, customer expectations and fulfilment issues should be reviewed to identify possible improvements.

3. **Evaluate Category, Payment and Fulfillment Performance:** Monitor the high contribution of Electronics & Mobiles, UPI and Amazon (FBA). Also review higher-margin areas such as Pantry & Groceries, Amazon Pay Later and Seller Flex to identify opportunities for balanced and sustainable growth.

## 8. How to use the dashboard

The dashboard includes interactive slicers and a date timeline:

- **Category:** Filters dashboard data by product category.
- **Ship_State:** Filters data by shipping state.
- **Order_Status:** Filters orders by their status.
- **Order_Date Timeline:** Allows users to select a date range and analyse performance over a specific period.

These filters help users explore different aspects of sales, profit and operational performance.

## 9. Limitations

The analysis is limited to the fields available in the provided dataset. It does not include customer-level information, reasons for returns or cancellations, delivery duration, detailed product costs, inventory data or marketing expenses. Therefore, customer behaviour, exact reasons for order losses, delivery efficiency, inventory performance and marketing ROI cannot be evaluated.

Additionally, Total Sales and Total Profit calculations include all order statuses, including cancelled and returned orders. These totals should be interpreted with this calculation approach in mind.
