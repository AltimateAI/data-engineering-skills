# Output template

The person sees only the result. Use exactly these four sections, in
this order, with these headings. Keep the whole reply under ~40 lines
plus the JSON.

Never show: step numbers, rule IDs, file names, the skill's name, or how
you worked something out ("I scanned…", "per the rules…"). Reasons are
plain words, at most about eight per row. The table **always has three
columns, Setting | Value | Why**; never drop the Why column.

## Template

```markdown
**Workload:** <one line: language, what it does, GB per run and where that number came from, SLA, retries>

### Recommended cluster
| Setting | Value | Why |
|---|---|---|
| Runtime | 18 LTS | Latest long-term support |
| Access mode | Standard | No features that need Dedicated |
| Photon | On | Joins and MERGE speed up |
| Workers | `r6id.4xlarge`, autoscale 4 → 8 | Memory for joins, disk for spill |
| Driver | `r6id.4xlarge` | Same as workers |
| Spot | Spot workers, on-demand fallback | Retries are OK |

Give one recommendation only. No "cheaper option", Graviton or fleet
alternatives, and no serverless, unless the person asks. Auto Tune
handles right-sizing after the first runs.

### Cluster spec
<new_cluster JSON>

### Before you run it
- <only things the person must do or confirm: assumptions, fixes needed in the code, conflicts. Don't show memory or headroom math. Max 5 bullets. Omit the section if empty.>

This is a starting point. After a few runs, turn on Altimate Auto Tune for this job with your SLA and it will keep the cluster right-sized.
```

Add a row only when it applies: **GPU** (instance and GPU type), **Policy**
("limited by policy: <what changed>"), **Split into tasks** (when two
parts need different clusters). If two requirements conflict, say what
conflicts and what you chose in "Before you run it".

## Cluster spec details

Jobs API `new_cluster`. Fill `spark_version` and `node_type_id` from the
workspace lists. If you couldn't list them, keep a placeholder in angle
brackets.

```json
{
  "new_cluster": {
    "spark_version": "18.x-scala2.13",
    "node_type_id": "r6id.4xlarge",
    "driver_node_type_id": "r6id.4xlarge",
    "autoscale": { "min_workers": 4, "max_workers": 8 },
    "data_security_mode": "USER_ISOLATION",
    "runtime_engine": "PHOTON",
    "aws_attributes": {
      "availability": "SPOT_WITH_FALLBACK",
      "first_on_demand": 1,
      "zone_id": "auto"
    },
    "custom_tags": { "team": "<team>", "cost_center": "<cost center>" }
  }
}
```

- `data_security_mode`: `USER_ISOLATION` = Standard, `SINGLE_USER` =
  Dedicated. For Dedicated also set `single_user_name` to the job's
  run-as user or service principal.
- `runtime_engine`: `PHOTON` or `STANDARD`.
- Single node: drop `autoscale`, set `"num_workers": 0`, and add
  `"spark_conf": {"spark.databricks.cluster.profile": "singleNode",
  "spark.master": "local[*]"}` and
  `"custom_tags": {"ResourceClass": "SingleNode"}`.
- GPU: `spark_version` is the `-gpu-ml-` key, `runtime_engine` is
  `STANDARD`, `availability` is `ON_DEMAND`.
- On-demand workers: `"availability": "ON_DEMAND"`.
- Policy: add `"policy_id"`.
- Streaming: `"num_workers": N` instead of `autoscale`.
- No other `spark_conf` entries.

If the person uses Databricks Asset Bundles, give the same settings
under `resources.jobs.<job>.job_clusters[].new_cluster` in YAML instead.

## If the person asks "why?"

Answer in 2–3 plain sentences, tied to what they told you or what the
code does, ending with why the configuration fits. No rule IDs, no rule
names, no step numbers. Example:

> You said it runs daily on about 350 GB with two large joins. Joins need
> memory and spill space, so `r6id` workers with Photon are the fit, and
> 4 → 8 workers keeps the run well inside your 3-hour window.
