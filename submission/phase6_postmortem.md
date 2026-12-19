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
| Load test: requests sent (`loadtest.requests`) | <!--answer:load_requests-->1486<!--/answer--> |
| Load test: p50 latency, ms (`loadtest.latency_ms.p50`) | <!--answer:load_p50_ms-->190.6<!--/answer--> |
| Load test: p99 latency, ms (`loadtest.latency_ms.p99`) | <!--answer:load_p99_ms-->25076.0<!--/answer--> |
| Peak Cloud Run instances during the test (`loadtest.max_instances`) | <!--answer:load_max_instances-->3<!--/answer--> |
| Resources left in state after destroy (`destroyed.resources_remaining`) | <!--answer:tf_remaining-->0<!--/answer--> |

---

## 2. Infrastructure as code

**From zero, and back.** What did `terraform apply` create that you had built by hand across
Phases 4 and 5, and what did it *not* create (and why not)? After `terraform destroy`, what
still exists in your project, and why is that the right split? (~80 words)

<!--answer:iac_scope-->
Terraform managed 23 resources covering API configuration, service identity, IAM bindings, BigQuery datasets, Parquet loading, Cloud Run, monitoring, alerting and log export. It excluded the existing artifacts bucket, model weights, TF-IDF Parquet file, Firestore database and container image because these are durable inputs from previous phases. An earlier teardown verified that the durable inputs remained, the service returned HTTP 404, and the Terraform state was empty. However, the stack was subsequently deployed again for further testing. The current deployment is managed by Terraform and final teardown is pending. This separation protects existing data while allowing serving infrastructure to be rebuilt.
<!--/answer-->

**Something broke.** Every capstone hits at least one apply or destroy error — a missing API, a
permission the sink needed, a name already taken, an ordering problem. Describe one you hit,
what the error said, how you diagnosed it, and what the fix was. (~70 words)

<!--answer:what_broke-->
The initial Terraform apply created 18 of 23 resources but failed with HTTP 403: Policy update access denied for three project IAM bindings. Cloud Run creation also failed because artifactregistry.repositories.downloadArtifacts was missing. I inspected the errors and Terraform state, granted repository-scoped Artifact Registry Reader access, and verified image access after IAM propagation. I generated a fresh plan, temporarily granted projectIamAdmin, completed the five remaining resources, and immediately revoked the elevated role. The privilege window lasted 95 seconds.

During an earlier teardown, Terraform failed to refresh the logging metric and sink because of an IPv6 connectivity error. Disabling IPv6 did not resolve it. I manually deleted those two resources using gcloud, verified both returned NOT_FOUND, reconciled their state entries, and destroyed the remaining resources using Terraform. That teardown succeeded, but the stack was subsequently deployed again for further testing. Final teardown is still pending.
<!--/answer-->

---

## 3. Elasticity, measured

**Explain the scale-out.** Using your numbers from section 1: why did Cloud Run reach the peak
instance count it did — which setting in `main.tf` decided that, and what would have happened
with Cloud Run's default concurrency of 80? Where does the p99 latency come from? (~90 words)

<!--answer:elasticity_explanation-->
With 20 concurrent clients, Cloud Run reached the configured max_instance_count of 3. The final configuration used request concurrency 5, min_instance_count 0 and max_instance_count 3. With Cloud Run's default concurrency of 80, concurrency-driven scale-out would be less likely, although CPU utilization could still trigger scaling. The final test recorded 1,486 requests, zero errors and throughput of 11.9 requests per second. Overall client-side p50 latency was 190.6 ms, p95 was 8,373.5 ms and p99 was 25,076.0 ms. Chat inference was the slowest endpoint, with client-side p99 latency of 41,642.7 ms. Raw Cloud Monitoring data confirmed three active instances. Slow model inference and request queuing contributed to tail latency.
<!--/answer-->

**The log sink.** Paste the query you wrote yourself against the request-log table in BigQuery
— not the worked example from Task 6 — and one line of its result. (verbatim)

<!--answer:log_sink_query-->
```sql
SELECT
  CASE
    WHEN REGEXP_CONTAINS(httpRequest.requestUrl, r"/chat([?]|$)") THEN "/chat"
    WHEN REGEXP_CONTAINS(httpRequest.requestUrl, r"/health([?]|$)") THEN "/health"
    WHEN REGEXP_CONTAINS(httpRequest.requestUrl, r"/sessions/.*/messages") THEN "/history"
    ELSE "other"
  END AS endpoint,
  COUNT(*) AS total_requests,
  COUNTIF(httpRequest.status BETWEEN 200 AND 299) AS successful_requests,
  COUNTIF(httpRequest.status >= 400) AS failed_requests,
  ROUND(AVG(httpRequest.latency) * 1000, 2) AS avg_latency_ms,
  ROUND(APPROX_QUANTILES(httpRequest.latency, 100)[OFFSET(99)] * 1000, 2) AS p99_latency_ms
FROM
  `eurecomgpt-511420.eurecomgpt_logs.run_googleapis_com_requests`
WHERE
  resource.labels.service_name = "chat-tf"
  AND timestamp >= TIMESTAMP("2026-12-19 12:18:25+00")
  AND timestamp <= TIMESTAMP("2026-12-19 12:20:31+00")
  AND httpRequest.requestUrl IS NOT NULL
GROUP BY endpoint
ORDER BY total_requests DESC
```

Result:
```
| /chat | 74 | 74 | 0 | 12099.32 | 30383.69 |
```

The chat endpoint has substantially higher latency than the health and history endpoints.
<!--/answer-->

---

## 4. At 1,000× scale

**What breaks first.** If a thousand times more users arrived tomorrow, which component of the
stack you built — the Cloud Run service, Firestore, the BigQuery retrieval query, the model
download at startup, the single region — fails first, how would you know (which metric or alert),
and what is the first change you would make? (~100 words)

<!--answer:scale_1000x-->
At 1,000 times the current traffic, Cloud Run inference capacity would likely become the first bottleneck. Each instance has one CPU, 1 GiB memory and concurrency 5, with a maximum of three instances. Our load test already reached three instances, while BigQuery request logs showed substantially higher latency for chat than health and history endpoints. I would monitor CPU and memory utilization, instance count, p99 latency and HTTP 429 responses, alongside the existing 5xx alert. My first change would be to optimize inference, particularly repeated computation during token generation. I would then evaluate increasing instance limits after reviewing capacity, quotas and costs.
<!--/answer-->
