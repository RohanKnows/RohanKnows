# Hi, I'm Rohan 👋

**Data engineer building data platforms and ML systems that run in production.** Senior Consultant, Data Engineering at Capgemini (Insights & Data), based in Mumbai.

- I lead two data teams (9 engineers) running **PySpark on Databricks at 500M+ events a day**, and cut the platform's compute cost by **28%**.
- I took a recommendation model to production at **sub-50 ms P99 latency**, with a feature store and MLflow drift monitoring.
- I built an **Azure RAG service** that raised throughput by **45%**.
- Earlier, I built risk models on **100K+ US health-insurance claims**.

Currently preparing for **CFA Level 1**, because I want to bring data and ML engineering to finance.

---

### Featured projects

| Project | What it shows | Result |
|---|---|---|
| [**nyc-taxi-lakehouse**](https://github.com/RohanKnows/nyc-taxi-lakehouse) | PySpark + Delta Lake medallion pipeline on ~3M NYC taxi trips a month: schema contracts, quarantine table, data-quality gate, MERGE upserts | 2.96M trips → 2.87M valid, 3.25% quarantined with reasons, identical on re-run ([run report](https://github.com/RohanKnows/nyc-taxi-lakehouse/blob/main/reports/run_report.md)) |
| [**enterprise-rag-engine**](https://github.com/RohanKnows/enterprise-rag-engine) | Policy Q&A with cited answers and abstention. Dense vs BM25 vs hybrid retrieval compared on a labelled question set | Right section in top 3 for 48/48 questions (Hit@3 1.00, MRR 0.91) |
| [**customer-churn-predictor**](https://github.com/RohanKnows/customer-churn-predictor) | End-to-end ML on 7,043 telecom customers: leak-free pipeline, CV model selection, drift monitoring (PSI), MLflow | ROC-AUC 0.845 on held-out data. Contacting the riskiest 20% reaches 50% of churners |

Every project has tests, CI and a README that explains the design choices and their limits.

### Tools I use

**Data engineering:** PySpark · Databricks · Delta Lake · Airflow · Snowflake · SQL
**ML & GenAI:** scikit-learn · MLflow · feature stores · sentence-transformers · LangChain · RAG
**Cloud & delivery:** Azure · Docker · GitHub Actions · Git
**Analytics:** Power BI · Python (pandas, NumPy)

### Certifications

Databricks Certified Data Engineer · Microsoft Power BI Data Analyst (PL-300) · Certified Scrum Product Owner (CSPO)

### Get in touch

📫 rohanchatrath1@gmail.com
