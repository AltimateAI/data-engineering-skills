# Questionnaire

Use when the person won't share the code, or to fill gaps the code scan
couldn't answer. Send everything in **one** message. Skip anything the
code already answered. Each question below lists the default used for
"don't know" (for you, not the person).

Send the questions as short numbered lines only, no explanation of why
you ask, no defaults shown. End with: "Don't know" is fine for any.

## Always ask (not visible in code)

1. **How often does the job run, and how long can one run take?** For
   example "daily, must finish within 2 hours". *Default: daily, no strict
   SLA.*
2. **If a run gets interrupted and retried, is that OK?** This decides
   whether cheaper spot instances are acceptable. *Default: yes, with
   on-demand fallback.*
3. **Does your team have to use a specific compute policy?** *Default:
   no policy.*

## Ask when the code wasn't read

4. *(No question.)* The skill covers Databricks on AWS only. If the
   workspace turns out not to be AWS, say so and stop.
5. **Which language?** Python, SQL, Scala or R. *Default: Python.*
6. **What does the job mainly do?** Pick the closest:
   - a. Transform data: read tables, clean, join, aggregate, write tables
   - b. Train a classic ML model (scikit-learn, XGBoost, LightGBM and so on)
   - c. Train or fine-tune a deep learning model (PyTorch, TensorFlow,
     Hugging Face)
   - d. Score data with an existing model (batch inference)
   - e. Streaming: read continuously from Kafka, Kinesis, Auto Loader
     and so on
   - f. Something else, briefly

   *Default: a.*
7. **Which tables does it read, and roughly how much data per run?** For
   example "orders (whole table) and customers, about 200 GB". If you only
   know the table names, list them and I'll check their size. *Default:
   10–100 GB.*
8. **Does it read the whole table each run, or just new data / one
   partition?** *Default: whole table.*
9. **Does it join two large tables, or do heavy `groupBy`, window
   functions or `distinct`?** *Default: yes, some joins and aggregations.*
10. **Does it use UDFs?** Python `@udf` / pandas UDFs / Scala UDFs / Hive
    UDFs / Unity Catalog functions written in Python. *Default: no.*
11. **Does it use any of these: RDDs (`.rdd`, `sc.parallelize`), R, JAR
    or Maven libraries set on the cluster, `dbutils.fs.mount`?** *Default:
    no.*
12. **Does it pull a lot of data back to the driver?** For example
    `.toPandas()` or `.collect()` on big results, or plain pandas on large
    files. *Default: no.*
13. **For ML (6b–6d): does the training run on one machine (scikit-learn,
    plain XGBoost on pandas) or distributed (Spark ML, `xgboost.spark`,
    `TorchDistributor`)? For deep learning, roughly how big is the model?**
    *Default: one machine; model under 1B parameters.*

## After the answers

Repeat back a one-line summary of the workload before recommending,
for example: "Daily Python ETL, ~150 GB per run, two large joins, one
Python UDF over the main table, 2-hour SLA, spot OK." Correcting this
line is cheaper for the person than correcting the recommendation.
