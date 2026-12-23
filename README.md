# Bank Customer Churn Analysis | Power BI

**Business question:** Which customer segments have a high exit rate and a sufficiently large customer base to warrant retention investigation?

This independent portfolio project demonstrates interactive customer analysis, business-focused reporting and KPI validation. The report compares patterns across age, geography, product holdings, activity status, account balance and credit score. It is an exploratory analysis, not a validated prediction of customer churn or evidence that a particular intervention reduced it.

[View portfolio](https://khurraminsights.github.io/Portfolio-/) · [GitHub projects](https://github.com/khurraminsights)

## Report and tools

- [Download the Power BI Desktop report (.pbix)](./Customers-Churned-Data.pbix)
- Tools: Power BI Desktop, DAX measures, slicers, segmented visualizations and business analytics.

![Dashboard preview](https://github.com/user-attachments/assets/d4d6f6be-f074-4496-88c5-52059cf50525)

*Saved report preview. Validate the selected filters, cohort and metric definitions before interpreting any displayed percentages.*

## Analytical approach

1. Inspect the available customer fields and confirm the reporting grain, exit-status definition and time scope.
2. Use interactive filters to explore customer and financial characteristics, comparing total customers and exits across segments.
3. Evaluate both exit count and within-segment rate. Large segments can account for many exits even if their rate is relatively low.
4. Prioritize hypotheses that have both a meaningful rate and sufficient sample size, rather than treating descriptive differences as causes.

### KPI definitions and quality check

| Metric | Definition | Decision use |
| --- | --- | --- |
| Eligible customers | All eligible customers in the selected segment, regardless of exit status | Denominator and sample size |
| Exited customers | Eligible customers in that segment recorded as exited | Number of exits |
| Within-segment churn rate | Segment exits ÷ segment eligible customers | Compare relative risk across segments |
| Share of exits | Segment exits ÷ all exits across the selected comparison groups | Understand exit composition |

The saved country and product doughnut visuals use **No. of Customers** as their value field; the overall gauge and age, credit-score and balance charts separately reference **Churn Rate**. A churned-only slicer on a customer-count visual can therefore show the share of exits by group, not that group's churn rate. Those metrics must not be treated as interchangeable.

For illustration only: 40 exits among 200 customers is a 20% churn rate; 30 exits among 60 is a 50% rate. The first segment has more exits, but the second has the higher rate. These are illustrative values, not findings from this dataset.

## Reproduce the segment comparison

- Open the saved report in Power BI Desktop before refreshing; refresh may require the original local data connection.
- Confirm the customer ID, row grain, eligible status labels, and the product field definition. In particular, determine whether the product field is a **count of products held** or an actual product category.
- Clear the Churn-Status filter to establish the base population. On a separate review page, add the segment, customer count, exited customer count and churn rate. If the source repeats customers, resolve the grain and use an appropriate nonblank distinct customer count rather than blindly counting rows.
- For the denominator, retain relevant geography, period and segment filters while removing the exit-status selection only. For the numerator, apply the verified exit-status condition.
- Cross-check at least one segment against its underlying eligible count and exit count before reporting percentages; handle missing values and zero denominators explicitly. Export aggregate comparisons only.

The original source table is not included as a separate file in this repository. The exact saved DAX definitions and underlying customer counts have not been independently reconciled, so this README does not assert numerical segment rates, identify specific products as causes, or claim a measured business impact.

## Business use

Once the segment comparison is validated, retention teams could investigate groups with higher rates and material exit counts, assess customer feedback, and design controlled tests of targeted retention initiatives. The dashboard supports the analytical questions and review process; it does not establish root causes or the effect of a proposed strategy.

**Khurram Naveed** · [LinkedIn](https://www.linkedin.com/in/khurram-naveed-0083851aa/) · [Portfolio](https://khurraminsights.github.io/Portfolio-/)
