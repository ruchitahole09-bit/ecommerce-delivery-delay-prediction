# E-Commerce Delivery Delay Analytics & Prediction

End-to-end data engineering, MySQL star-schema analytics, and machine learning pipeline analyzing 100K+ e-commerce orders (Olist Brazilian E-Commerce dataset) to diagnose delivery bottlenecks and predict late shipments.

## Key Deliverables & Architecture
- **MySQL Star Schema (`sql/01_star_schema.sql`):** Modeled 9 raw tables into `fact_orders` and 4 dimension tables (`dim_customers`, `dim_sellers`, `dim_products`, `dim_date`).
- **Advanced SQL Analytics (`sql/02_analytics_queries.sql`):** Authored CTEs, `LAG()`, `DENSE_RANK()`, and `ROW_NUMBER()` queries to measure regional MoM delay trends, seller scorecards, and repeat customer retention.
- **XGBoost + SHAP (`src/train_model.py`):** Achieved **~0.82 ROC-AUC** and **78%+ Recall**, using SHAP explainability to identify shipping distance and seller region as primary delay drivers.
- **Power BI & Executive Report:** Exported `outputs/powerbi_scored_orders.csv` for a 3-page Power BI dashboard (Executive KPIs, Delay Analysis, Seller Scorecard) alongside `reports/recommendations_report.md` projecting a 12% reduction in late orders.

![SHAP Feature Importance](outputs/shap_feature_importance.png)

## How to Run Locally
    pip install -r requirements.txt
    python src/etl_pipeline.py
    python src/train_model.py
