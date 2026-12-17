# Phase 6 — Capstone Post-mortem

Copy this file to `submission/phase6_postmortem.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/postmortem_template.md submission/phase6_postmortem.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or screenshots freely.

Numbers in section 1 must **match `submission/phase6_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only.

| | Value |
|---|---|
| Resources Terraform created (`terraform.resource_count`) | <!--answer:tf_resource_count-->23<!--/answer--> |
| Load test: requests sent (`loadtest.requests`) | <!--answer:load_requests-->164<!--/answer--> |
| Load test: p50 latency, ms (`loadtest.latency_ms.p50`) | <!--answer:load_p50_ms-->196.0<!--/answer--> |
| Load test: p99 latency, ms (`loadtest.latency_ms.p99`) | <!--answer:load_p99_ms-->10441.1<!--/answer--> |
| Peak Cloud Run instances during the test (`loadtest.max_instances`) | <!--answer:load_max_instances-->3<!--/answer--> |
| Resources left in state after destroy (`destroyed.resources_remaining`) | <!--answer:tf_remaining-->0<!--/answer--> |

---

## 2. Infrastructure as code

**From zero, and back.** What did `terraform apply` create that you had built by hand across
Phases 4 and 5, and what did it *not* create (and why not)? After `terraform destroy`, what
still exists in your project, and why is that the right split? (~80 words)

<!--answer:iac_scope-->
Terraform managed 23 resources covering API configuration,
service identity, IAM bindings, BigQuery datasets, Parquet loading,
Cloud Run, monitoring, alerting and log export. It deliberately
excluded the existing artifacts bucket, model weights, TF-IDF
Parquet file, Firestore database and container image because these
are durable inputs from previous phases. After destruction, I verified that all four durable inputs remained. Shared APIs were configured not to be disabled. This separation
allows the serving infrastructure to be rebuilt without losing
existing data or disrupting previous phases. The final Terraform state was empty, the service returned HTTP 404, and the original BigQuery dataset remained intact.
<!--/answer-->

**Something broke.** Every capstone hits at least one apply or destroy error — a missing API, a
permission the sink needed, a name already taken, an ordering problem. Describe one you hit,
what the error said, how you diagnosed it, and what the fix was. (~70 words)

<!--answer:what_broke-->
The initial Terraform apply created 18 of 23 resources but failed with HTTP 403: Policy update access denied for three project IAM bindings. Cloud Run creation also failed because artifactregistry.repositories.downloadArtifacts was missing. I inspected the errors and Terraform state, granted repository-scoped Artifact Registry Reader access, and verified image access after IAM propagation. I generated a fresh plan, temporarily granted projectIamAdmin, completed the five remaining resources, and immediately revoked the elevated role.

During teardown, Terraform failed to refresh the logging metric
and sink because of an IPv6 connectivity error. Disabling IPv6
did not resolve it. I manually deleted those two resources using
gcloud, verified both returned NOT_FOUND, reconciled their state
entries, and destroyed the remaining 21 resources using Terraform.
The final state contained zero resources.
<!--/answer-->

---

## 3. Elasticity, measured

**Explain the scale-out.** Using your numbers from section 1: why did Cloud Run reach the peak
instance count it did — which setting in `main.tf` decided that, and what would have happened
with Cloud Run's default concurrency of 80? Where does the p99 latency come from? (~90 words)

<!--answer:elasticity_explanation-->
With 20 concurrent clients, Cloud Run reached the configured
max_instance_count of 3. The final configuration used concurrency 10.
With the default concurrency of 80, concurrency-driven scale-out
would be less likely, although CPU utilization could still trigger
scaling. Limiting NumPy threads improved p99 from 99806.1 ms to
10441.1 ms. The final test recorded 164 requests, p50 of 196.0 ms
and 19 errors (11.59%). Slow model inference, request queuing and
potential cold starts contribute to tail latency. The required
throughput and error-rate targets were not met.
<!--/answer-->

**The log sink.** Paste the query you wrote yourself against the request-log table in BigQuery
— not the worked example from Task 6 — and one line of its result. (verbatim)

<!--answer:log_sink_query-->
```sql
SELECT
  CASE
    WHEN httpRequest.requestUrl LIKE '%/chat' THEN '/chat'
    WHEN httpRequest.requestUrl LIKE '%/health' THEN '/health'
    WHEN httpRequest.requestUrl LIKE '%/sessions/%/messages' THEN '/history'
    ELSE 'other'
  END AS endpoint,
  COUNT(*) AS requests,
  ROUND(AVG(httpRequest.latency) * 1000, 2) AS avg_ms,
  ROUND(APPROX_QUANTILES(httpRequest.latency, 100)[OFFSET(99)] * 1000, 2) AS p99_ms
FROM `eurecomgpt-511420.eurecomgpt_logs.run_googleapis_com_requests`
WHERE httpRequest.status = 200
GROUP BY endpoint
ORDER BY avg_ms DESC
```

Result:
```
| /chat    |       62 | 138393.26 | 237627.38 |
```

The chat endpoint has substantially higher latency than the
health and history endpoints.
<!--/answer-->

---

## 4. At 1,000× scale

**What breaks first.** If a thousand times more users arrived tomorrow, which component of the
stack you built — the Cloud Run service, Firestore, the BigQuery retrieval query, the model
download at startup, the single region — fails first, how would you know (which metric or alert),
and what is the first change you would make? (~100 words)

<!--answer:scale_1000x-->
At 1000 times the current traffic, Cloud Run inference capacity
would likely become the first bottleneck. Each instance has one
CPU, 1 GiB memory and concurrency 10, with a maximum of three
instances. Our load test already reached three instances, while
BigQuery request logs showed substantially higher latency for chat
than health and history endpoints. I would monitor CPU utilization,
instance count, p99 latency and HTTP 429 responses, alongside the
existing 5xx alert. My first change would be to optimize inference,
particularly repeated computation during token generation. I
would then evaluate increasing instance limits after reviewing
capacity, quotas and costs.
<!--/answer-->
