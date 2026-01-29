# Customer Retention and Engagement Analysis

A Python-based analysis using synthetic customer data to examine factors associated with user retention and churn.

## Context
In subscription-based services, retaining existing customers is often more cost-effective than acquiring new ones. Understanding the behavioral triggers that lead to "churn" (customers leaving the service) is essential for improving product-led growth and refining customer success strategies.

## Project Objective
To analyze the relationship between user engagement, subscription tiers, and support interactions to identify key predictors of customer churn and provide actionable retention strategies.

## Data
This project uses a synthetic dataset (150 users) designed to reflect realistic SaaS (Software as a Service) user behavior and friction points.  
The dataset includes:
- Usage Sessions: Number of times a user engaged with the platform.
- Support Contact: Indicator of whether the user reached out to the support team.
- Subscription Type: Basic vs. Premium tiers.
- Churn Status: Derived from engagement thresholds and support interaction outcomes.

Synthetic data was used to model specific behavioral patterns, such as the correlation between low usage and high churn, while maintaining complete data privacy.

## Methodology
- Generated a 150-user population using NumPy and random distributions to ensure realistic variance.
- Applied conditional logic to simulate churn based on "at-risk" profiles (e.g., low usage on basic plans).
- Compared retention rates across subscription tiers and support history.
- Identified clear associations between usage frequency and retention outcomes.

## Key Findings
- Users with **Premium** subscriptions showed slightly higher retention rates than Basic users, suggesting higher perceived value or commitment.
- Retained users demonstrated significantly higher engagement (usage sessions). Lower engagement was strongly associated with reduced retention.
- Customers who contacted support were significantly **more likely to churn**. This suggests that support interactions may currently signal unresolved dissatisfaction rather than successful resolution.
- Lower usage sessions (specifically below 5 sessions) appear to be a primary early warning signal for imminent churn.

## Recommendations
- Review customer support interactions to assess whether issues are being resolved effectively or if the friction leading to the contact is inherently unfixable.
- Introduce automated "nudge" campaigns or proactive onboarding for users on Basic subscriptions who show low engagement in their early stages.
- Use early engagement metrics to identify users at risk of churn and trigger targeted outreach before disengagement occurs.

## Tools Used
- Python (pandas, numpy)
- Jupyter Notebook

## Next Steps
- Use early engagement metrics to identify users at risk of churn and trigger targeted outreach.
- Review customer support interactions to assess whether issues raised are being resolved effectively.
- Consider proactive support or onboarding interventions for low-engagement Basic users to improve retention outcomes.

---
**Summary:**  
This project demonstrates how engagement and support interaction data can be used to identify early indicators of customer churn. By highlighting the relationship between usage frequency, subscription type, and retention outcomes, the analysis provides practical insight into where proactive customer success interventions could improve programme retention.
