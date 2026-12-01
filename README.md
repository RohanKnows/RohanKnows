## Rohan Chatrath

Data engineer from Mumbai. Mostly Spark, Databricks, Python and SQL, plus a fair bit of ML and LLM work lately. I like understanding how things work underneath, so some of these are rebuilds of tools I use every day.

### Systems

- **[lsmkv](https://github.com/RohanKnows/lsmkv)**: key-value store built on an LSM tree (the design behind RocksDB/Cassandra). Write-ahead log, SSTables, bloom filters, compaction and crash recovery. Tested against a plain dict with thousands of random operations and restarts.
- **[csvql](https://github.com/RohanKnows/csvql)**: SQL engine for CSV files. Parser, query planner (predicate pushdown, hash joins) and executor written from scratch. Results are checked against SQLite on 32 queries.
- **[jobq](https://github.com/RohanKnows/jobq)**: background job queue on SQLite, with leases, retries with backoff, a dead-letter queue, idempotency keys and an HTTP API.

### Data and ML

- **[nyc-taxi-lakehouse](https://github.com/RohanKnows/nyc-taxi-lakehouse)**: Spark + Delta Lake pipeline on NYC taxi data (~3M trips a month). Bad rows go to a quarantine table with the reason, and gold tables only update if quality checks pass.
- **[enterprise-rag-engine](https://github.com/RohanKnows/enterprise-rag-engine)**: Q&A over documents, with sources and refusals. Hybrid search did worse than plain semantic search on my test set, so I kept the simpler one.
- **[customer-churn-predictor](https://github.com/RohanKnows/customer-churn-predictor)**: churn model with cross-validated model selection, drift checks and MLflow.

### Small stuff

- **[google-monitor](https://github.com/RohanKnows/google-monitor)**: uptime checker in Node.

rohanchatrath1@gmail.com
