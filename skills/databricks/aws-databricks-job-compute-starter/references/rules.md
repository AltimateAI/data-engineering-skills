# Rules

## Contents
1. Compute type: CT-1..3
2. CPU or GPU, ML runtime: GP-1..4, RT-1..3
3. Access mode: AM-1..6
4. Photon: PH-1..5
5. Worker instance family: NF-1..6, GR-1
6. Size: SZ-1..7
7. Driver: DR-1..4
8. Autoscaling, spot and hygiene: AS-1..3, SP-1..3, HY-1..4, ST-1
9. AWS instance catalog (families, generations, Photon support)

Apply the groups in this order. Rule IDs are for your reasoning only;
never show them.

Sources are noted per rule:
- **[BP]** Classic compute configuration best practices:
  https://docs.databricks.com/aws/en/compute/cluster-config-best-practices
- **[CFG]** Compute configuration reference:
  https://docs.databricks.com/aws/en/compute/configure
- **[STD]** Standard compute limitations:
  https://docs.databricks.com/aws/en/compute/standard-limitations
- **[DED]** Dedicated compute: https://docs.databricks.com/aws/en/compute/dedicated-overview
  and https://docs.databricks.com/aws/en/compute/dedicated-limitations
- **[PH]** Photon: https://docs.databricks.com/aws/en/compute/photon
- **[GPU]** GPU compute: https://docs.databricks.com/aws/en/compute/gpu
- **[ML]** Databricks Runtime ML: https://docs.databricks.com/aws/en/machine-learning/databricks-runtime-ml
- **[JOB]** Compute for jobs: https://docs.databricks.com/aws/en/jobs/compute
- **[SLS]** Serverless limitations: https://docs.databricks.com/aws/en/compute/serverless/limitations
- **[POOL]** Pool best practices: https://docs.databricks.com/aws/en/compute/pool-best-practices
- **[ALT]** Altimate starting heuristic. Not from Databricks docs; a
  reasonable first guess that the first run's metrics will correct.

---

## 1. Compute type (CT)

- **CT-1** Recommend a **classic job cluster** (`new_cluster` on the job).
  Don't recommend an all-purpose cluster for a production job: Databricks
  doesn't recommend that configuration. [JOB]
- **CT-2** **Don't bring up serverless.** The person asked for a cluster
  config, and Altimate Auto Tune tunes classic job clusters. Only if the
  person asks about serverless, say whether it would work: it won't if
  the job needs R or Scala notebooks, RDD APIs, JAR/Maven or
  cluster-scoped libraries, init scripts, custom Spark configs, compute
  policies or pools, Container Services, `df.checkpoint()` / `CACHE
  TABLE`, `ProcessingTime` / `Continuous` streaming triggers, DBFS mounts
  using instance profiles, classic GPUs, or runs over 7 days. [SLS][JOB]
- **CT-3** If a job has several tasks with similar needs, they can share
  one job cluster. A shared job cluster lives for one run only, and
  libraries can't be declared in its config: install them per task. [JOB]

## 2. CPU or GPU, ML runtime or not (GP, RT)

- **GP-1** **Deep learning training or fine-tuning → GPU.** For custom
  deep learning training or fine-tuning, Databricks recommends AI Runtime
  (serverless GPU) over Databricks Runtime ML, but mention it only if the
  person asks about serverless (CT-2). Recommend a GPU cluster as below. [ML]
- **GP-2** **Batch inference:** GPU only for deep learning models (large
  transformers, vision). Classic ML models (scikit-learn, XGBoost) score
  fine on CPU.
- **GP-3** GPU cluster settings [GPU]:
  - ML runtime on: the GPU ML version is picked from the worker type.
  - **Photon off.** Photon doesn't support GPU instance types.
  - Access mode Dedicated (AM-1).
  - **On-demand**, not spot. GPU spot instances are hard to keep.
  - Single node gives one GPU instance. Pick a multi-GPU instance type to
    get several GPUs on one machine.
- **GP-4** GPU instance starting points on AWS [GPU][ALT]. Supported
  families are P5, P4, G6e, G6, G5, G4dn, and P3 (P3 is being deprecated;
  don't recommend it).
  | Workload | Start with |
  |---|---|
  | Inference or small models, lowest cost | `g4dn.xlarge` (T4) or `g6.xlarge` (L4) |
  | Fine-tuning models up to ~1B parameters | `g5.2xlarge` or `g5.4xlarge` (A10G, 24 GB) |
  | Models ~1–13B, or needs 48 GB per GPU | `g6e.xlarge`–`g6e.12xlarge` (L40S, 48 GB) or `g5.12xlarge` (4× A10G) |
  | Larger models, multi-GPU training | `p4d.24xlarge` (8× A100 40 GB) or `p5.48xlarge` (8× H100) |

  `g4dn`, `g5`, `p4d` and `p5.48xlarge` aren't Photon-capable; that's fine,
  GPU clusters run with Photon off anyway (GP-3).
- **RT-1** **Runtime: the latest LTS** Databricks Runtime. Databricks
  recommends LTS for jobs: longer support and fewer surprise behavior
  changes. [BP][CFG] As of December 2026 that is **18 LTS** (Spark 4.1);
  the newest non-LTS is 19. Use the version list from the workspace
  (SKILL.md Step 4) rather than these numbers when you can. If the person
  prefers the newest non-LTS, that's fine for a new job, but they'll need
  to upgrade it sooner.
- **RT-2** **ML runtime only for GPU, distributed ML training or
  AutoML.** [BP] Single-machine scikit-learn / XGBoost / LightGBM on the
  standard runtime with `%pip install` is fine. The ML runtime bundles many
  libraries that can conflict with your own. [BP] Choosing the ML runtime
  forces Dedicated access mode. [ML]
- **RT-3** GPU → the GPU ML runtime of the version picked in RT-1. [GPU]

## 3. Access mode (AM)

- **AM-1** **Dedicated** if the job needs any of these. They don't work on
  Standard. [STD][DED][BP]
  - Databricks Runtime ML (RT-2) or GPU (GP-1)
  - R
  - RDD APIs; or `sc` / `spark.sparkContext` / `sqlContext` in **Scala**
  - spark-submit tasks (or switch to a JAR task)
  - Hive UDFs (or migrate them to Unity Catalog UDFs)
  - on DBR 19 and above: restricted Spark confs on the cluster or job,
    such as `spark.jars`, `spark.jars.packages`, `spark.driver.extraJavaOptions`,
    `spark.executor.extraClassPath`, `spark.pyspark.python`
  - instance profiles for Kafka or Kinesis (or switch to service credentials)
  - Avro as a streaming source or sink
  - privileged machine access
- **AM-2** **Otherwise Standard.** Databricks recommends Standard unless
  the workload depends on something it doesn't support. [STD][CFG]
- **AM-3** **Unity Catalog Python UDFs need Standard.** They aren't
  supported on Dedicated compute. [DED] If the job also needs something
  from AM-1, that's a conflict: split the work into two tasks with
  different clusters, or rewrite one side. Say so in the output.
- **AM-4** Standard has version floors [STD]. The latest LTS clears all of
  them; they only matter if the team pins an older runtime:
  - Python scalar and pandas UDFs: 13.3 LTS
  - Scala UDFs, `applyInPandas` / `mapInPandas`, UDAFs, UDTFs, pandas on
    Spark: 14.3 LTS
  - Python `sc` / `spark.sparkContext`: 14.0
  - Scala Dataset ops (`map`, `flatMap`, `filter`, …): 15.4 LTS
  - Spark ML (`pyspark.ml`): 17.0
- **AM-5** A Dedicated job cluster must be assigned to one user or one
  group. Assign it to the job's run-as identity, or to the owning team's
  group (dedicated-to-group is Public Preview). Non-admins can assign only
  to themselves or a group. [DED]
- **AM-6** Dedicated on a runtime below 15.4 LTS can't read tables with
  row filters or column masks, or dynamic views. With the ML runtime this
  needs 15.4 LTS ML or above, and serverless must be enabled in the
  workspace. [DED][ML]

## 4. Photon (PH)

- **PH-1** **Photon on** for SQL and DataFrame work with joins,
  aggregations, large scans, or Delta writes (`MERGE`, `UPDATE`, `DELETE`,
  `INSERT`, CTAS). Predictive I/O and dynamic file pruning in `MERGE` /
  `UPDATE` / `DELETE` require Photon. [PH][BP]
- **PH-2** **Photon probably not worth it** for small, simple ETL with no
  wide joins or aggregations, especially when queries finish in under two
  seconds. Photon instances bill DBUs at a higher rate. [BP][PH]
- **PH-3** **Photon off** when most of the run time is in code Photon
  doesn't accelerate: Python / pandas / Scala UDFs, RDD APIs, Dataset APIs,
  or plain Python and pandas on the driver. Those parts fall back to
  regular Spark, so you pay the Photon rate without the speedup. If UDFs
  touch only a small part of the data, PH-1 still wins. [PH]
- **PH-4** **Photon off** with GPU (not supported) and for ML training:
  XGBoost, PyTorch and TensorFlow don't get faster with Photon. [GPU][ML]
- **PH-5** Photon accelerates stateless streaming only, not stateful
  streaming. [PH]

## 5. Worker instance family (NF, GR)

Family details, generations and Photon support: see the AWS instance
catalog at the end.

- **NF-1** **Joins, aggregations, window functions, large shuffles →
  memory-optimized** (`r6i`; `r6id` with local NVMe for shuffle spill).
  If spill or out-of-memory errors show up, add memory per instance. [BP][ALT]
- **NF-2** **Simple narrow ETL** (read, filter, transform, write) →
  **general purpose** (`m6i` / `m6id`). Lower-memory instances save money
  here. [BP]
- **NF-3** **CPU-bound work with modest memory** (Python UDFs over every
  row, heavy JSON / regex parsing) → **compute-optimized** (`c6i` /
  `c6id`). `applyInPandas` / grouped pandas UDFs over large groups need
  memory, so use NF-1 for those. [ALT]
- **NF-4** **The same data read repeatedly** (iterative ML training,
  `.cache()`, loops over the same table) → instances with **local disk**
  (the `d` variants such as `r6id`/`m6id`, or storage-optimized `i4i` /
  `i3`), so the disk cache can work. [BP]
- **NF-5** Use current generations: 6th gen (`m6i`, `r6i`) is the safe
  default; 7th gen (`m7i`, `r7i`, AMD `m7a`/`r7a`) and 8th gen where the
  workspace lists them are fine. Avoid 4th/5th gen (`m4`, `r4`, `c4`,
  `m5`, `r5`, `c5`) and `i2`, `d3`, `p3` for new jobs. Don't mix instance
  families between workers unless there's a reason.
- **NF-6** **Photon needs a Photon-capable instance.** No compute-optimized
  `c`-family instance (`c5`–`c8g`, `c-fleet`) is Photon-capable on
  Databricks, nor are 5th-gen-and-older non-disk `m`/`r` types, `z1d`,
  `g4dn`, `g5`. So: if PH-1 says Photon on, pick `m` or `r` (6th gen+)
  even for CPU-bound work; NF-3 (`c`-family) only applies when Photon is
  off. Confirm with `photon_worker_capable` in `list-node-types`. [CFG]
- **GR-1** **Graviton** (`m7g`, `r7g`, `c7g`, and the `gd` local-disk
  versions) usually gives better price-performance. Mention the Graviton
  equivalent only if the person asks about Graviton or lower cost. Not for [CFG]:
  - GPU workloads
  - Databricks Container Services
  - Python UDFs on runtimes below 15.2 (the latest LTS is fine)
  - ML runtime below 15.4 LTS ML

  Databricks doesn't support mixing Graviton and non-Graviton instances in
  one cluster, so the driver must be Graviton too.

  Graviton generations: `m6g`/`r6g` (Graviton2), `m7g`/`r7g`/`c7g`
  (Graviton3, default pick), `m8g`/`r8g`/`c8g` (Graviton4, if listed).
  Graviton nodes use the `aarch64` runtime key (for example
  `18.x-aarch64-scala2.13`); Databricks picks it from the node type.

## 6. Size (SZ)

Size from **GB processed per run** (SKILL.md Step 3, on-disk size).

- **SZ-1** Starting tiers [ALT]:
  | GB per run | Layout | Worker size (vCPU) | Workers (autoscale min → max) |
  |---|---|---|---|
  | under 10 GB | single node | driver only, `xlarge`–`2xlarge` (4–8) | 0 |
  | 10–100 GB | multi-node | `2xlarge` (8) | 2 → 4 |
  | 100 GB–1 TB | multi-node | `4xlarge` (16) | 4 → 8 |
  | 1–5 TB | multi-node | `4xlarge`–`8xlarge` (16–32) | 8 → 16 |
  | over 5 TB | multi-node | `8xlarge` (32) | 16 → 32, and flag for review |

  For over 5 TB, say that this is a big job and the first run should be
  watched, or sized from a similar existing job.
- **SZ-2** **Complex ETL (big joins, several wide shuffles): fewer,
  larger workers.** Double the instance size and halve the tier's worker
  counts, so total cores and RAM stay the same. Example: the 100 GB–1 TB
  tier's `4xlarge`, 4 → 8 becomes `8xlarge`, 2 → 4. Fewer machines means
  less shuffle traffic over the network. [BP]
- **SZ-3** **Simple narrow ETL:** one tier smaller is usually enough. [BP]
- **SZ-4** **Single node** when the run is under 10 GB, **or** the main
  work is single-machine code (pandas, scikit-learn, plain XGBoost /
  LightGBM, deep learning on one GPU). Extra workers would sit idle. Size
  the one machine by memory: pandas usually needs several times the
  on-disk data size in RAM, so pick memory-optimized and leave headroom.
  A single node cluster can't be changed to multi-node later, and GPU
  scheduling isn't enabled on single node compute. [BP][CFG][ALT]
- **SZ-5** **Distributed ML / DL** (Spark ML, `xgboost.spark`,
  `TorchDistributor`): multi-node, starting with 2 workers. More workers
  can help, but too many add shuffle overhead. [BP]
- **SZ-6** **JDBC reads:** parallelism is capped by `numPartitions` and by
  what the source database can handle. Give the cluster at least as many
  total worker cores as `numPartitions`, and don't add workers beyond
  that. [ALT]
- **SZ-7** **Headroom check.** Run it after SZ-1..6 and DR-1..3. Don't
  show the numbers in the output. [ALT]
  - **In-memory size ≈ 3 × on-disk size** (Delta/Parquet compression).
    Use the person's figure if they know the in-memory size.
  - **Single node / pandas:** machine RAM ≥ 3 × the in-memory size of the
    data loaded into pandas (pandas copies data while it works). If no
    single instance fits, say the job should move to Spark or a
    distributed library instead of picking a huge machine.
  - **Driver:** anything brought to the driver (`.toPandas()`,
    `.collect()`, broadcast tables) should use ≤ ⅓ of driver RAM. If not,
    go up a driver size (DR-2) until it does.
  - **Cluster:** at the autoscale **minimum**, total worker RAM ≥ ½ the
    in-memory size of the largest join or aggregation input (the
    biggest single table going in, not the sum of all inputs), with
    local-disk (`d`) instances for the rest to spill to. Spark processes
    data in pieces and spills, so it doesn't need the whole input in RAM.
    If the check fails, move up one tier. Never go past the top tier
    (`8xlarge`, 16 → 32): over 5 TB, keep that size, rely on local disk
    for spill, and flag the job for review.
  - **Tier edge:** if the GB per run is within 20% of the next tier's
    lower bound (for example 85 GB), use the next tier's instance size or
    its autoscale max.
  - Run these checks for your own sizing only. Don't show the math in
    the report.

## 7. Driver (DR)

- **DR-1** By default the driver is the same instance type as the workers.
- **DR-2** **One size larger and memory-optimized** (and big enough to
  pass SZ-7's driver check) if the code is
  driver-heavy: `.collect()` / `.toPandas()` on large results, broadcasts
  of large tables, pandas on big data, or many tasks sharing the cluster.
  [ALT]
- **DR-3** On a single node cluster the driver is the whole machine; size
  it with SZ-4.
- **DR-4** On AWS the driver always runs on-demand (`first_on_demand: 1`).
  Never put the driver on a spot pool. [CFG][POOL]

## 8. Autoscaling, spot and hygiene (AS, SP, HY, ST)

- **AS-1** Use autoscaling with the SZ-1 min/max for batch jobs, so long
  stages can add workers and quiet ones release them. If the volume and
  SLA are steady, a fixed size at the upper value is also fine. [BP]
- **AS-2** Never set `spark.dynamicAllocation.*` alongside Databricks
  autoscaling. [CFG]
- **AS-3** Streaming on a classic job cluster: fixed size. Autoscaling
  scale-down is limited for Structured Streaming. [CFG]
- **SP-1** **Spot workers with on-demand fallback**
  (`availability: SPOT_WITH_FALLBACK`, `first_on_demand: 1`) when a
  retried run is acceptable. **On-demand** when the SLA is tight or reruns
  are costly, and always for GPU. [BP][GPU]
- **SP-3** **Fleet instance types** (`rd-fleet.*`, `md-fleet.*`, and
  Graviton `rgd-fleet` / `mgd-fleet`) let AWS pick from several instance
  types of the same shape, so spot capacity is easier to get. Mention one
  only if the person says spot capacity is short or asks about fleets. Only the local-disk fleets
  (`rd`, `md`, `rgd`, `mgd`) are Photon-capable; `r-fleet`, `m-fleet` and
  `c-fleet` are not (NF-6). [CFG][ALT]
- **SP-2** Pools are optional: they shorten start-up time. If used, keep
  min idle at 0, and use a spot pool for workers only. [POOL][BP]
- **HY-1** No init scripts. Install libraries with `%pip install` in the
  notebook, a job environment spec, or compute policy libraries. [BP]
- **HY-2** Don't hard-code Spark configs such as `spark.executor.memory`,
  `spark.sql.shuffle.partitions` or `spark.dynamicAllocation.*`. They
  override Databricks' own tuning. [BP]
- **HY-3** No DBFS mounts or local paths for data: use Unity Catalog
  volumes. [BP]
- **HY-4** Add `custom_tags` such as team and cost center, so cost can be
  traced back to the owning team.
- **ST-1** Streaming that only needs to catch up on new data per run:
  suggest `trigger(availableNow=True)` on a scheduled job instead of an
  always-on stream. [SLS]

---

## AWS instance catalog [CFG][ALT]

Checked against a live AWS workspace's `list-node-types` (December 2026).
Always confirm against the person's own workspace.

| Category | Memory per vCPU | Families (newest last) | Photon-capable | Use for |
|---|---|---|---|---|
| General purpose | 4 GB | `m6i`, `m6id`, `m7i`, `m7a`, `m8i`; Graviton `m6g`, `m7g`, `m8g` (+`d`/`gd` local disk); `md-fleet` | yes (6th gen+, and `m5d`) | NF-2 narrow ETL |
| Memory-optimized | 8 GB | `r6i`, `r6id`, `r7i`, `r7a`, `r8i`; Graviton `r6g`, `r7g`, `r8g` (+`d`/`gd`); `rd-fleet` | yes (6th gen+, and `r5d`) | NF-1 joins, aggregations, pandas |
| Memory-heavy | 16 GB | `x2gd` (Graviton, local disk) | yes | driver or single node needing a lot of RAM |
| Compute-optimized | 2 GB | `c6i`, `c6id`, `c7i`, `c7a`; Graviton `c7g`, `c8g`; `c-fleet` | **no** | NF-3, only with Photon off |
| Storage-optimized | 8 GB + large NVMe | `i4i`, `i3en`, `i7i`; Graviton `i4g`, `i8g` | yes | NF-4 repeated reads, heavy spill |
| Network-optimized | as base family | `m6in`, `r6in`, `c6in` (`n` = higher network bandwidth) | m/r yes | rarely needed for a starter config |
| GPU | — | `g4dn` (T4), `g5` (A10G), `g6` (L4), `g6e` (L40S), `p4d`/`p4de` (A100), `p5` (H100) | g6/g6e yes, others no (irrelevant: GP-3) | GP-1..4 |
| Avoid for new jobs | — | `m4`, `r4`, `c4`, `m5`, `r5`, `c5`, `i2`, `d3`, `z1d`, `p3` | mostly no | NF-5 |

Name suffixes: `d` = local NVMe disk, `g` = Graviton, `a` = AMD, `i` = Intel,
`n` = more network bandwidth. Size names: `xlarge` = 4 vCPU, `2xlarge` = 8,
`4xlarge` = 16, `8xlarge` = 32, `12xlarge` = 48 (memory scales with the
per-vCPU figure above, for example `r6id.4xlarge` = 16 vCPU, 128 GB).
