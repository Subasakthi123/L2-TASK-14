# Customer Lifetime Value (CLV) Analysis

## Project Overview
This project estimates Customer Lifetime Value (CLV) using customer order data. It uses Excel and Python to analyze customer spending, purchase frequency, and estimated customer value.

## Objectives
- Calculate total spending for each customer.
- Identify the number of orders per customer.
- Calculate Average Order Value (AOV).
- Estimate Customer Lifetime Value.
- Provide marketing recommendations based on customer segments.

## Tools & Technologies
- Microsoft Excel
- Python
- Google Colab
- Pandas

## Dataset Description
The sample dataset contains 15 orders from 7 customers.

| Column | Description |
|---|---|
| Customer_ID | Unique customer identifier |
| Order_Date | Date of purchase |
| Order_Amount | Amount spent per order |

*Note: This is a sample dataset created for learning and analysis purposes.*

## CLV Calculation

**Formula:**

CLV = Average Order Value × Annual Purchase Frequency × Customer Lifespan

Assumptions:
- Observation period: 3 months.
- Annual purchase frequency: Number of orders × 4.
- Customer lifespan: 2 years (illustrative assumption).

These estimates represent projected revenue, not actual profit.

## Key Findings
- Total customers analyzed: 7
- Total orders: 15
- Total revenue: ₹43,300
- Highest estimated CLV: ₹1,20,000 (Customer C103)
- Lowest estimated CLV: ₹14,400 (Customer C104)
- Average estimated CLV: ₹49,200

## Marketing Recommendations
1. **High-value customers:** Offer loyalty rewards, VIP benefits, and referral programs.
2. **Medium-value customers:** Encourage repeat purchases through personalized offers.
3. **Low-value customers:** Provide affordable product bundles and targeted discounts.
4. **One-time buyers:** Send follow-up offers to encourage a second purchase.

## Project Files
- `Customer_Lifetime_Value.xlsx` – Excel calculations and customer summary.
- `Customer_Lifetime_Value_Analysis.ipynb` – Python analysis using Pandas.

## Conclusion
This project demonstrates how customer purchase data can be used to estimate Customer Lifetime Value and support data-driven marketing decisions.

## Future Improvements
- Use real customer transaction data.
- Include profit margins and customer retention rates.
- Build an interactive customer segmentation dashboard.
- Improve CLV estimates using historical customer behavior.

---
**Project Type:** Data Analytics  
**Created for:** Training Trains Data Analytics Internship
