# Boxify_Customer_Churn_Analysis_Using_PowerBI

**Customer Retention | Churn Analysis | Business Intelligence**

## 1. Business Context

Boxify is an online subscription-box service that delivers lifestyle products to customers. The business has observed an increase in customers cancelling their subscriptions before completing six months.

Customer churn affects recurring revenue and limits long-term customer value. The objective of this project is to understand customer cancellation patterns, identify high-risk segments, and recommend data-driven retention strategies.

## 2. Project Overview

This project analyzes customer subscription data to understand the factors and patterns associated with churn.

The analysis focuses on subscription plans, customer demographics, geographic locations, engagement scores, and customer lifetime spending. The findings are used to identify vulnerable customer segments and develop practical retention recommendations.

**Dataset at a glance:**
- 40,000 customers
- 11 locations
- 3 subscription types
- Analysis period: January 2023 – December 2025
- Synthetic dataset

## 3. Business Objectives & Key Questions

The primary objective is to recommend strategies that could help reduce customer churn by **5–10% over the next six months**.

The analysis addresses the following business questions:

1. What is the overall customer churn rate?
2. Which subscription plans have the highest churn?
3. Which customer age groups and locations show higher churn?
4. How does customer engagement relate to cancellation rates?
5. How does average lifetime spending differ between active and churned customers?
6. Which customer segments should be prioritized for retention campaigns?
7. What short-term and long-term actions can improve customer retention?

## 4. Dataset Overview

The dataset contains customer-level subscription information, including customer demographics, subscription dates, spending, engagement, and payment preferences.

| Column | Description |
|---|---|
| CustomerID | Unique customer identifier |
| JoinDate | Subscription start date |
| CancelDate | Cancellation date; blank for active customers |
| Age | Age of the customer |
| Gender | Male / Female / Other |
| Location | Customer's city or region |
| SubscriptionType | Monthly / Quarterly / Annual |
| TotalSpent | Total amount spent by the customer |
| BoxesReceived | Number of boxes delivered |
| EngagementScore | Customer activity score (0–100) |
| PaymentMode | Card / UPI / PayPal / Other |

**Note:** The project uses a synthetic dataset for analytical and learning purposes. The findings should not be interpreted as actual business performance.

## 5. Key Performance Indicators (KPIs)

The analysis focuses on the following metrics:

- **Total Customers:** 40,000
- **Churned Customers:** 12,987
- **Active Customers:** 27,013
- **Overall Churn Rate:** 32.47%
- **Average Subscription Lifetime:** 13 months
- **Average Lifetime Spending:** Compared between active and churned customers
- **Engagement Score:** Used to evaluate customer activity and churn patterns

## 6. Analysis & Key Findings

### A. Overall Churn Performance

- The overall churn rate is **32.47%**.
- 12,987 customers have churned, while 27,013 remain active.
- The analysis highlights the importance of improving early customer engagement and subscription continuity.

### B. Subscription Plan Analysis

- Monthly subscribers account for **72.7% of all churned customers** (9,446 customers).
- Quarterly subscribers account for 22.1% (2,870 customers).
- Annual subscribers account for 5.2% (675 customers).
- The monthly subscription segment has a reported churn rate of **40.75%** in the detailed segment analysis.

### C. Customer Engagement Analysis

A strong inverse relationship is observed between engagement scores and churn rates.

| Engagement Score | Churn Rate |
|---|---:|
| 0–20 | 83.99% |
| 21–40 | 61.98% |
| 41–60 | 36.35% |
| 61–80 | 21.20% |
| 81–100 | 11.52% |

- Customers with engagement scores between 0–20 show the highest churn rate at 83.99%.
- Customers scoring 81–100 have the lowest churn rate at 11.52%.
- The difference between these groups is 72.47 percentage points.

### D. Customer Lifetime Spending

- Active customers have average lifetime spending of **₹24,463.59**.
- Churned customers have average lifetime spending of **₹5,887.98**.
- Active customers spend approximately **4.15 times more** over their recorded lifetime.

This highlights the potential long-term value of improving customer retention.

### E. Geographic Analysis

- The "Others" location category has the highest reported geographic churn rate at **34.89%**.
- Jaipur, Lucknow, Pune, and Bengaluru are also identified as locations requiring attention.
- More detailed geographic information could help identify localized service or delivery issues.

### F. Age-Based Analysis

Age-based churn is included in the presentation as a segmentation dimension. However, the source presentation contains conflicting age-group findings. The highest-risk age group should be validated against the underlying dataset before using it for a business recommendation.

## 7. Business Recommendations & Action Plan

Based on the observed churn patterns, the following actions are proposed.

### Quick Wins (2–8 Weeks)

1. **Low-Engagement Reactivation:** Send personalized messages, product recommendations, and feedback requests to customers with low engagement scores.
2. **Monthly Subscriber Retention:** Introduce timely renewal reminders and test incentives for upgrading to quarterly or annual plans.
3. **Regional Feedback Collection:** Investigate customer feedback from high-churn locations, particularly the "Others" category and Jaipur.
4. **Improve Onboarding:** Introduce welcome messages, subscription guides, and first-box feedback collection for new subscribers.
5. **Personalized Recommendations:** Use customer preferences to improve product relevance and encourage continued engagement.

### Long-Term Strategies

1. Introduce a customer loyalty and rewards program.
2. Improve the monthly subscription experience.
3. Develop a structured customer engagement and retention program.
4. Investigate regional service and delivery concerns.
5. Regularly monitor churn, retention, engagement, and customer lifetime value.
6. Evaluate retention campaigns through measurable outcomes and campaign costs.

## 8. Project Limitations

- The dataset is synthetic and may not represent actual customer behavior.
- The analysis identifies associations and patterns; it does not establish causation.
- The project uses historical segment-level analysis and does not demonstrate a validated machine-learning churn prediction model.
- The "Others" location category lacks detailed geographic information.
- Some age-group and location figures in the source presentation require validation against the underlying dataset.
- Retention recommendations are proposed actions; their actual impact has not been measured.

## 9. Conclusion

The analysis indicates that customer engagement and subscription type are important dimensions for understanding churn in the Boxify dataset.

Customers with very low engagement scores show substantially higher cancellation rates, while active customers demonstrate much higher recorded lifetime spending. Monthly subscribers also represent the largest share of churned customers.

The proposed retention roadmap focuses on early engagement, monthly subscription improvements, personalized communication, and customer loyalty. These initiatives provide a structured starting point for improving customer retention and long-term customer value.

---

**Project Focus:** Customer Churn Analysis | Customer Segmentation | Retention Strategy | Business Insights

**Dataset:** Synthetic | 40,000 Customers | 2023–2025

**Tools:** Power BI | DAX *(include only if these were the tools used in the project)*
