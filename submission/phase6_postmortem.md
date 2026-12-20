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
| Load test: requests sent (`loadtest.requests`) | <!--answer:load_requests-->2263<!--/answer--> |
| Load test: p50 latency, ms (`loadtest.latency_ms.p50`) | <!--answer:load_p50_ms-->162.9<!--/answer--> |
| Load test: p99 latency, ms (`loadtest.latency_ms.p99`) | <!--answer:load_p99_ms-->10523.2<!--/answer--> |
| Peak Cloud Run instances during the test (`loadtest.max_instances`) | <!--answer:load_max_instances-->3<!--/answer--> |
| Resources left in state after destroy (`destroyed.resources_remaining`) | <!--answer:tf_remaining-->0<!--/answer--> |

---

## 2. Infrastructure as code

**From zero, and back.** What did `terraform apply` create that you had built by hand across
Phases 4 and 5, and what did it *not* create (and why not)? After `terraform destroy`, what
still exists in your project, and why is that the right split? (~80 words)

<!--answer:iac_scope-->
Terraform managed 23 resources covering API configuration, service identity, IAM bindings, BigQuery datasets, Parquet loading, Cloud Run, monitoring, alerting and log export. It excluded the existing artifacts bucket, model weights, TF-IDF Parquet file, Firestore database and container image because these are durable inputs from previous phases. After the final destroy, Terraform state contained zero managed resources and the Cloud Run URL returned HTTP 404, as confirmed by the final report. The durable inputs remain available, allowing serving infrastructure to be rebuilt without losing data.
<!--/answer-->

**Something broke.** Every capstone hits at least one apply or destroy error — a missing API, a
permission the sink needed, a name already taken, an ordering problem. Describe one you hit,
what the error said, how you diagnosed it, and what the fix was. (~70 words)

<!--answer:what_broke-->
The initial Terraform apply created 18 of 23 resources but failed with HTTP 403: Policy update access denied for three project IAM bindings. Cloud Run creation also failed because artifactregistry.repositories.downloadArtifacts was missing. I inspected the errors and Terraform state, granted repository-scoped Artifact Registry Reader access, and verified image access after IAM propagation. I generated a fresh plan, temporarily granted projectIamAdmin, completed the five remaining resources, and immediately revoked the elevated role. The privilege window lasted 95 seconds.

The original load-test script also caused a thundering-herd failure. All clients started together, saturating the request queue. Platform logs showed 429 responses when initial /chat requests failed to create sessions, followed by 404 errors on subsequent session reads. I correctly diagnosed the issue from the logs rather than blaming the inference code. Professor Raja confirmed the script was responsible and supplied a corrected version with warm-up, gradual client ramping and initial-session retries.

During the final teardown, Terraform initially failed to delete the logging metric and Cloud Run public IAM binding because of IPv6 connectivity errors in Cloud Shell. I disabled IPv6 using the documented sysctl settings and retried terraform destroy. The retry successfully destroyed the remaining 14 resources. The final report confirmed zero managed resources and HTTP 404 from the old Cloud Run URL.
<!--/answer-->

---

## 3. Elasticity, measured

**Explain the scale-out.** Using your numbers from section 1: why did Cloud Run reach the peak
instance count it did — which setting in `main.tf` decided that, and what would have happened
with Cloud Run's default concurrency of 80? Where does the p99 latency come from? (~90 words)

<!--answer:elasticity_explanation-->
With 20 clients, concurrency 5 and max_instance_count 3, Cloud Run scaled to its configured cap of three instances. The original script started all clients together; 429 responses showed queue saturation at the scale-out cap, and failed initial /chat calls led to 404s on subsequent session reads. Professor Raja's fix added warm-up, gradual client ramping and retries for initial session creation. The corrected test recorded 2,263 requests, 5 errors (0.22%), 18.1 RPS, p50 162.9 ms, p95 5,834.0 ms and p99 10,523.2 ms. BigQuery showed /chat p99 at 11,475.08 ms, versus 158.06 ms for /sessions and 60.62 ms for /health, identifying inference as the main source of tail latency. With concurrency 80, concurrency-driven scale-out would be less likely, though CPU may still trigger scaling.
<!--/answer-->

**The log sink.** Paste the query you wrote yourself against the request-log table in BigQuery
— not the worked example from Task 6 — and one line of its result. (verbatim)

<!--answer:log_sink_query-->
```sql
SELECT
  CASE
    WHEN REGEXP_CONTAINS(httpRequest.requestUrl, r'/chat([/?]|$)') THEN '/chat'
    WHEN REGEXP_CONTAINS(httpRequest.requestUrl, r'/sessions/') THEN '/sessions'
    WHEN REGEXP_CONTAINS(httpRequest.requestUrl, r'/health([/?]|$)') THEN '/health'
    ELSE 'other'
  END AS endpoint,
  COUNT(*) AS requests,
  COUNTIF(httpRequest.status BETWEEN 200 AND 299) AS successful,
  COUNTIF(httpRequest.status >= 400) AS failed,
  ROUND(AVG(httpRequest.latency) * 1000, 2) AS avg_latency_ms,
  ROUND(APPROX_QUANTILES(httpRequest.latency, 100)[OFFSET(99)] * 1000, 2) AS p99_latency_ms
FROM `eurecomgpt-511420.eurecomgpt_logs.run_googleapis_com_requests`
WHERE resource.labels.service_name = 'chat-tf'
  AND timestamp >= TIMESTAMP('2026-12-20 11:58:00+00')
  AND timestamp < TIMESTAMP('2026-12-20 12:01:00+00')
GROUP BY endpoint
ORDER BY requests DESC;
```

Result:
```
| /chat | 106 | 104 | 2 | 5475.49 | 11475.08 |

```

The chat endpoint has substantially higher latency than the health and sessions endpoints.
<!--/answer-->

---

## 4. At 1,000× scale

**What breaks first.** If a thousand times more users arrived tomorrow, which component of the
stack you built — the Cloud Run service, Firestore, the BigQuery retrieval query, the model
download at startup, the single region — fails first, how would you know (which metric or alert),
and what is the first change you would make? (~100 words)

<!--answer:scale_1000x-->
At 1,000 times the current traffic, Cloud Run inference capacity would likely become the first bottleneck. Each instance has one CPU, 1 GiB memory and concurrency 5, with a maximum of three instances. Our load test already reached three instances, while BigQuery request logs showed substantially higher latency for chat than health and sessions endpoints. I would monitor CPU and memory utilization, instance count, p99 latency and HTTP 429 responses, alongside the existing 5xx alert. My first change would be to optimize inference, particularly repeated computation during token generation. I would then evaluate increasing instance limits after reviewing capacity, quotas and costs.
<!--/answer-->
