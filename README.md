# Rahul Lakhera

**Data engineering and analytics engineering** · Newark, NJ · [LinkedIn](https://www.linkedin.com/in/rahul-lakhera/)

Nearly five years of healthcare and pharmaceutical analytics experience across Axtria and Infosys.

M.S. Data Science candidate at NJIT (**3.81/4.00 GPA**, expected May 2027), **AWS Certified Cloud Practitioner**.

## Selected professional engineering achievements

- **30–40 ETL jobs → 1 manual trigger.** Documented dependencies and built a Matillion master orchestration job spanning five warehouse layers. Added conditional SQL quality gates; the team could resume processing from a failed component after remediation.

- **25 minutes → under 2 minutes.** Reworked a slow Redshift job using direct table relationships and fewer redundant joins, reducing runtime by over 92% while preserving required outputs.

- **Reliable business delivery.** Worked with gigabytes of vendor CSV data in S3 and Redshift, full and incremental loads, SCD Type 1/2, key reconciliation and week-over-week checks. Progressed through three promotions to lead a team of 6–8 and bridge operations and development during a platform migration.

- **Healthcare search and prediction.** Built Elasticsearch indexes and tuned provider-search relevance at Infosys; feature engineering and scikit-learn modeling improved member attrition prediction accuracy by an estimated 15–20%.

The repositories below contain academic projects and independent portfolio extensions using synthetic or public datasets. Professional accomplishments summarize my own work; employer code and data are excluded.

## [HealthFlow](https://github.com/rlakhera01-gif/healthflow-aws) · AWS data engineering

I built a pipeline that takes five synthetic healthcare datasets from S3 through Glue, Athena and SageMaker to QuickSight. The final dashboard matched **10,201 scored inpatient encounters** with zero dropped rows.

The local example shows how to keep a join from inflating medication counts and how to catch a missing patient when the same ID appears in an older batch.

[Run the offline example](https://github.com/rlakhera01-gif/healthflow-aws#run-the-local-example) · [Read the SQL](https://github.com/rlakhera01-gif/healthflow-aws/blob/main/sql/13_create_readmission_features.sql) · [Trace a failed batch](https://github.com/rlakhera01-gif/healthflow-aws/blob/main/docs/operations.md)

## [SmartHomeHub](https://github.com/rlakhera01-gif/smarthomehub-app) · Python and SQLite

I built the web application for a team database project with 14 tables and seven reports.

If a user tries to delete a customer's last hub, the app rolls back the transaction and preserves the connected devices. The integration tests exercise that failure through the same HTTP handler the interface uses.

[Walk through the app](https://github.com/rlakhera01-gif/smarthomehub-app#a-two-minute-walkthrough) · [Review the application code](https://github.com/rlakhera01-gif/smarthomehub-app/blob/main/webapp.py) · [Inspect the tests](https://github.com/rlakhera01-gif/smarthomehub-app/blob/main/verify.py)

## [Hotel booking cancellations](https://github.com/rlakhera01-gif/hotel-cancellations-tableau) · Tableau, SQL and Dash

I built the Tableau dashboard, refined the team's Dash views and deployed the interactive app.

Of 119,390 bookings, **37.0%** were canceled. For City Hotel group bookings made at least 91 days ahead, the rate was **78.3%**. Select that heatmap cell and the Groups bar to explore the difference.

[Open the live dashboard](https://hotel-booking-cancellations-rahul.onrender.com/) · [Check the SQL](https://github.com/rlakhera01-gif/hotel-cancellations-tableau/blob/main/analysis.sql) · [Review the shared Dash code](https://github.com/rlakhera01-gif/hotel-booking-cancellations-dash)

## Selected modeling results

| Project | What the comparison showed |
|---|---|
| [Monthly sales forecasting](https://github.com/rlakhera01-gif/Superstore-Sales-Forecasting) | Prophet had the lowest error across four forecasts for the same ten months, with **15.34% MAPE**. |
| [Telecom churn](https://github.com/rlakhera01-gif/Telco-Customer-Churn) | A lower cutoff raised recall from **57.2% to 75.9%** and added 226 customers to the outreach list. |
| [MovieLens recommendations](https://github.com/rlakhera01-gif/Movie-Recommendation-System-SVD-vs-Neural-Collaborative-Filtering-NCF-) | Matrix factorization beat the neural model on both rating error and top-ten hit rate across the test split. |
| [Thyroid recurrence classification](https://github.com/rlakhera01-gif/Classification-of-Thyroid-Cancer-Recurrence-Least-Squares-vs-Linear-SVM-) | In nested cross-validation, a linear SVM averaged **0.945 balanced accuracy** against 0.925 for least squares. |
