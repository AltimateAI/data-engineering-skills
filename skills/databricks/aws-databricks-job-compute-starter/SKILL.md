---
name: aws-databricks-job-compute-starter
description: Recommend a starter Databricks on AWS job cluster configuration (access mode, Databricks Runtime version, Photon, CPU vs GPU, driver and worker instance families and sizes, worker count, autoscaling, spot) for a notebook or job that does not have one yet. Scans the code (with permission) or asks a short set of questions, checks data volume, and applies a documented rule set. Use when someone asks what cluster, compute, node type, runtime or Photon setting to use for a new job or notebook, or says they don't know how to configure a job cluster.
---

# AWS Databricks job compute starter

Give a person who is about to create a Databricks job a sensible starting
cluster for it. The goal is a configuration that runs correctly on the
first try and is not wildly over-sized. It does not need to be optimal:
once the job runs, its metrics and Altimate Auto Tune adjust it.

Every recommendation must come from the rules in
[references/rules.md](references/rules.md). Each rule has an ID (for
example `AM-2`, `PH-1`). They are for your own reasoning only: never
show them, even when asked why.

## When to use this skill

**Use when:**
- Someone has a notebook, Python file or SQL file and needs a job cluster
  for it.
- Someone asks "what cluster should I use", "which runtime", "should I
  turn on Photon", "do I need a GPU", "r-series or m-series", "how many
  workers".

**Do not use for:**
- Tuning an existing job that already has run history. Look at its
  metrics instead, or use Altimate Auto Tune.
- SQL warehouse sizing.
- Lakeflow Declarative Pipelines (they have their own compute settings).

## Hard rules

1. **Read-only.** Never create, edit, start or delete a cluster or job.
   The output is a recommendation and a spec the person applies.
2. **Ask before reading code.** Reading the code is Step 1's question,
   not a default.
3. **Don't guess versions or instance types.** Only name instance types
   that appear in the workspace list or in the catalog at the end of
   `rules.md`. If you can list them in
   the workspace (Step 4), do. If you can't, say what you assumed and
   tell the person to confirm it.
4. **State assumptions.** Anything you didn't see in the code or hear
   from the person goes under "Before you run it" in the output.
5. **Talk like a colleague, not a procedure.** Never mention steps, rule
   IDs, reference files or this skill. Ask only what you need, as short
   numbered questions, without explaining why you ask. No preamble.

## Workflow

| Step | What | Detail |
|---|---|---|
| 1. Permission | Ask whether you may read the code | below |
| 2a. Scan (if yes) | Extract workload signals from the code | [references/code-signals.md](references/code-signals.md) |
| 2b. Ask (if no) | Ask the questionnaire instead | [references/questionnaire.md](references/questionnaire.md) |
| 3. Data volume | Measure or ask how much data one run processes | below |
| 4. Workspace facts | Cloud, latest LTS runtime, available node types | below |
| 5. Apply rules | Walk the decision order, one rule group at a time | [references/rules.md](references/rules.md) |
| 6. Output | Recommendation, reasons, spec, assumptions | [references/output-template.md](references/output-template.md) |

### Reference files: read only when needed

| File | Read it when |
|---|---|
| [code-signals.md](references/code-signals.md) | The person said yes to the scan (Step 2a) |
| [questionnaire.md](references/questionnaire.md) | The person said no to the scan, or the scan left gaps (Step 2b) |
| [rules.md](references/rules.md) | Always, at Step 5. Use its contents list to jump to a rule group |
| [output-template.md](references/output-template.md) | Always, at Step 6 |

### Step 1 — ask permission to read the code

Send only this question, word for word, as your whole first reply.
Don't mention steps or the skill, and don't ask anything else yet (cloud,
policy, SLA come later):

> May I read your notebook? It gives a better recommendation.
> - **Yes:** share the path (e.g. `/Workspace/Users/you/my_notebook`) or paste the code.
> - **No:** I'll ask a few quick questions instead.

- **Yes** → Step 2a.
- **No** → Step 2b.
- **Yes but the file can't be read** (wrong path, no access, tool
  failure) → say exactly which path you tried and what happened, then
  ask for the right path or pasted code. Never analyze a different
  file with a similar name.

If the notebook calls other notebooks (`%run`, `dbutils.notebook.run`)
or imports workspace modules, ask whether to read those too. They often
contain the heavy logic.

### Step 2a — scan the code

Go through [references/code-signals.md](references/code-signals.md) and
record every signal you find, with the line or cell it came from. Also
list:
- tables and paths read
- tables and paths written
- libraries installed or imported

Then ask only the questionnaire items the code couldn't answer. SLA,
how often the job runs, and tolerance for interruptions are never
visible in code, so always ask about those.

### Step 2b — ask the questionnaire

Use [references/questionnaire.md](references/questionnaire.md). Ask it in
one message, accept "don't know" for any item, and treat "don't know" as
the conservative default listed next to that question.

### Step 3 — data volume per run

What matters is how much data **one run** reads and shuffles, not the
total size of the table.

1. If you can run SQL and the person agreed to the scan, run
   `DESCRIBE DETAIL <catalog.schema.table>` for each input table and read
   `sizeInBytes` and `numFiles`. This is metadata only and costs almost
   nothing. Don't run `SELECT COUNT(*)` or anything else that scans data.
2. Work out what fraction of each table one run reads: the whole table,
   a date partition, an incremental slice. Get that from filters in the
   code, or ask.
3. Add it up as **GB processed per run**. Note which table is the
   largest. If two large tables are joined, note that too.
4. If you can't measure anything, use the person's estimate. If there's
   no estimate either, assume the **10–100 GB** tier and say so.

Compressed Delta/Parquet size on disk is usually several times smaller
than in memory. The sizing tiers in `rules.md` already account for
that, so use the on-disk number.

### Step 4 — workspace facts

- **Which connection to use.** Use the Databricks connection the
  environment provides (for example the Altimate workspace's Databricks
  integration tools) for everything: reading notebooks, `DESCRIBE
  DETAIL`, clusters, runtimes, node types, policies. Use the Databricks
  CLI, SDK or a local profile **only if the person asks you to**. If the
  integration has no tool for runtimes or node types, use what it does
  show (for example existing clusters' versions and node types), and say
  so under "Before you run it". Don't fall back to the CLI on your own.
- **Cloud: AWS only.** Don't ask about the cloud if the connected
  workspace URL or node types already show it. This skill covers Databricks on AWS
  (`*.cloud.databricks.com`). If the workspace URL is
  `*.azuredatabricks.net` or `*.gcp.databricks.com`, say the skill only
  covers AWS for now and stop; don't translate the rules yourself.
- **Runtime versions.** Through the connection above, call
  `GET /api/2.1/clusters/spark-versions` (or a tool that wraps it). Pick the newest
  **LTS** key, and its `-ml` / `-gpu-ml` variant if rule `RT-2`/`RT-3`
  applies. If you can't list them, write "latest LTS" in the spec and
  add it to Assumptions.
- **Node types.** Through the connection above, call
  `GET /api/2.1/clusters/list-node-types` (or a tool that wraps it). It
  returns every instance type this workspace offers, with `num_cores`,
  `memory_mb`, `photon_worker_capable`, local disks and `is_deprecated`.
  Skip deprecated types, and check that the instance types you plan to recommend exist in this
  workspace's region. Swap to the nearest available size in the same
  family if not. Each entry also gives `num_cores`, `memory_mb`, local
  disks and `photon_worker_capable`; if Photon is on, every instance you
  recommend must have `photon_worker_capable: true` (NF-6). The family
  catalog is at the end of `rules.md`.

  If you can't call `list-node-types`, check availability in this order
  and say which one you used under "Before you run it":
  1. Node types already used by clusters or jobs in this workspace (list
     clusters / jobs). These are proven to exist in its region.
  2. The catalog in `rules.md` (Databricks' full AWS list, all regions):
     recommend from it, and ask the person to confirm the type is
     offered in their region.
- **Compute policies.** Asked with Q3 of the questionnaire. A compute
  policy is an admin-defined template that fixes or limits cluster
  settings (allowed node types, max workers, runtime, spot, tags). If
  the person names one, read its definition (through the connection) when you can, and make every setting
  fit inside it: swap to the nearest allowed node type, cap workers at
  the allowed max, set the fixed values. Add `"policy_id"` to the spec,
  and add a "Policy limited this" note for each value you changed from
  the rules' answer. If you can't read the policy, ask what it limits.

### Step 5 — apply the rules

Walk [references/rules.md](references/rules.md) **in its decision order**.
Later choices depend on earlier ones: for example GPU forces Dedicated
access mode and Photon off.

1. Compute type (classic job cluster)
2. CPU or GPU, and ML runtime or standard runtime
3. Access mode
4. Runtime version
5. Photon
6. Instance family for workers
7. Size: worker instance size, worker count, single node or multi-node
8. Driver
9. Autoscaling, spot and other settings

When two rules point different ways, the one that keeps the job
**running correctly** wins over the one that saves money. Note the
conflict in the output.

### Step 6 — output

Use [references/output-template.md](references/output-template.md).
Use its four sections exactly, and nothing else: workload line,
recommended cluster, cluster spec, before you run it.

## Limits of this skill

- The sizing tiers are a starting point, not a measurement. The first
  real run is the measurement.
- The rules follow Databricks docs as of December 2026. If a doc'd
  limitation has changed (for example a feature arriving on Standard
  access mode), the newer doc wins.
