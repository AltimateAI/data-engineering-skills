# Code signals

What to look for when reading the notebook, and which rule each signal
feeds. Record every hit with the cell or line it came from. A pattern
inside a comment or a dead branch doesn't count; mention it as "seen
but not used".

## Language and runtime

| Signal | Patterns | Feeds |
|---|---|---|
| R | `%r` cells, `library(`, `SparkR`, `sparklyr`, `.R` file | AM-1 (Dedicated) |
| Scala | `%scala` cells, `.scala` file | AM-4 note |
| Spark-submit task | task type is spark-submit | AM-1 (Dedicated) |
| Pure SQL | only `%sql` / `spark.sql(...)` | PH-1 |

## APIs that limit access mode

| Signal | Patterns | Feeds |
|---|---|---|
| RDD API | `.rdd`, `sc.parallelize`, `sc.textFile`, `mapPartitions` on an RDD, `reduceByKey`, `RDD[` | AM-1 (Dedicated), PH-3 |
| Scala `SparkContext` | `sc.` / `spark.sparkContext` / `sqlContext` in Scala cells | AM-1 (Dedicated) |
| Python `SparkContext` | `sc.` / `spark.sparkContext` in Python | OK on Standard 14.0+ (AM-4) |
| Hive UDF | `CREATE TEMPORARY FUNCTION ... AS 'com.'`, `USING JAR` | AM-1, or migrate to UC UDF |
| Restricted Spark confs | `spark.jars`, `spark.jars.packages`, `spark.driver.extraJavaOptions`, `spark.executor.extraClassPath`, `spark.pyspark.python` set on the cluster or job | AM-1 (Dedicated on DBR 19+), HY-2 |
| Instance profile for streaming | Kafka/Kinesis auth via instance profile, `awsAccessKey`/`awsSecretKey` options | AM-1, or switch to service credentials |
| DBFS mounts / FUSE | `dbutils.fs.mount`, `/dbfs/mnt/`, `/dbfs/` local-style paths | HY-3 (move to UC volumes) |
| Avro streaming source/sink | `readStream.format("avro")`, `writeStream.format("avro")` | AM-1 |

## UDFs

| Signal | Patterns | Feeds |
|---|---|---|
| Python UDF | `@udf`, `udf(`, `spark.udf.register(` | PH-3, NF-3, GR-1 |
| Pandas UDF | `@pandas_udf`, `applyInPandas`, `mapInPandas`, `pyspark.pandas` | PH-3, NF-3 |
| Scala UDF / UDAF | `udf(` in Scala, `extends Aggregator`, `UserDefinedAggregateFunction` | PH-3 |
| Unity Catalog Python UDF | `CREATE FUNCTION ... LANGUAGE PYTHON`, calls to a `catalog.schema.fn(...)` defined that way | AM-3 (Standard, not Dedicated) |

How much the UDFs matter depends on how much of the data passes through
them. A UDF on a 1,000-row lookup is noise; a UDF over every row of the
main table means Photon helps far less.

## ML and GPU

| Signal | Patterns | Feeds |
|---|---|---|
| Deep learning | `import torch`, `tensorflow`, `keras`, `transformers`, `.cuda()`, `.to("cuda")`, `accelerate`, `deepspeed`, `peft` | GP-1, RT-3 |
| Distributed DL | `TorchDistributor`, `HorovodRunner`, `spark-tensorflow-distributor`, `ray` | GP-1, SZ-5 |
| Distributed classic ML | `pyspark.ml`, `xgboost.spark`, `SparkXGB*`, `hyperopt` with `SparkTrials`, `databricks.automl` | RT-2, SZ-5 |
| Single-machine ML | `sklearn`, `xgboost` / `lightgbm` / `catboost` on pandas, `statsmodels`, `prophet` | RT-2, SZ-4 (single node) |
| Batch inference | `mlflow.pyfunc.spark_udf`, `model.predict` inside a UDF | PH-3, NF-3; GPU only if the model needs it (GP-2) |
| MLflow only | `mlflow.log_*` with no training | Doesn't need ML runtime by itself |

## Shape of the Spark work

| Signal | Patterns | Feeds |
|---|---|---|
| Wide joins | `.join(` between two large inputs, `JOIN` in SQL | NF-1, SZ-2 |
| Heavy aggregation | `groupBy`, `GROUP BY`, `distinct`, `dropDuplicates`, `Window`, `OVER (` | NF-1 |
| Upserts / Delta DML | `MERGE INTO`, `.merge(`, `UPDATE`, `DELETE` | PH-1 |
| Narrow ETL only | read → filter / select / withColumn → write, no joins or aggregations | NF-2, PH-2 |
| Caching / repeated reads | `.cache()`, `.persist()`, the same table read in a loop | NF-4 (local disk) |
| Driver-heavy | `.collect()`, `.toPandas()`, `display()` of big frames, plain `pandas` / `polars` on large data, loops over `collect()` results | DR-2 |
| Broadcast | `broadcast(`, `/*+ BROADCAST` | DR-2 if the broadcast side is large |
| JDBC | `format("jdbc")`, `spark.read.jdbc` | SZ-6 |
| Streaming | `readStream`, `writeStream`, `foreachBatch`, `trigger(` | ST-1 |
| Threads in `foreachBatch` | `ThreadPoolExecutor` inside a `foreachBatch` function | Flag: not supported on either access mode |
| Looping notebook calls | `dbutils.notebook.run` in a loop, `%run` chains | Read those notebooks too |

## Inputs and outputs

Collect these for Step 3 (data volume):

- **Reads:** `spark.table("...")`, `spark.read.table(...)`,
  `FROM catalog.schema.table`, `spark.read.format(...).load(path)`,
  `cloudFiles` / Auto Loader paths, JDBC sources.
- **Writes:** `saveAsTable`, `INSERT INTO`, `MERGE INTO`,
  `.write...save(path)`, `writeStream.toTable`.
- **Filters that reduce the read:** date or partition predicates,
  incremental watermarks, `LIMIT` used for testing (flag it).

## Libraries

Note `%pip install`, `requirements.txt`, environment specs, and imports
of anything not in the standard runtime. Libraries already bundled in
Databricks Runtime ML (torch, tensorflow, xgboost, transformers and so
on) are a reason for the ML runtime only together with RT-2/RT-3.
