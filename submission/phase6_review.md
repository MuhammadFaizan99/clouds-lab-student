# Phase 6 — Review of PR #12 (an agent's Terraform)

Copy this file to `submission/phase6_review.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/review_template.md submission/phase6_review.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Anything outside
the markers is ignored.

You are reviewing [review/main.tf](review/main.tf): a complete, valid, applyable Terraform for
the EurecomGPT stack, written by an agent from `SPEC.md`. It contains **three faults** that a
careless reviewer would approve. Read it against the spec, line by line, the way you would
review a colleague's pull request before it touches production — because that is what it is.

---

## The three faults

For each: which resource and line, what is wrong relative to `SPEC.md`, what it would have
**cost or exposed** had you approved it, and the fix (the corrected HCL, verbatim).

**Fault A**

<!--answer:fault_a_where-->
`google_cloud_run_v2_service.chat`, line 125.
<!--/answer-->

<!--answer:fault_a_what-->
The minimum instance count is set to 1 instead of 0, violating
the specification's cost constraint. Keeping an instance warm
creates unnecessary idle resource charges, even when there are
no active users. The service must scale to zero.
<!--/answer-->

<!--answer:fault_a_fix-->
```hcl
scaling {
  min_instance_count = 0
  max_instance_count = 3
}
```
<!--/answer-->

**Fault B**

<!--answer:fault_b_where-->
`google_project_iam_member.chat_roles`, lines 66-69.
<!--/answer-->

<!--answer:fault_b_what-->
The project-level roles/bigquery.dataViewer role grants broader
BigQuery access than the service requires. A compromised service
account could read unrelated BigQuery data within the project.
The specification requires a custom role containing exactly
bigquery.tables.get and bigquery.tables.getData.
<!--/answer-->

<!--answer:fault_b_fix-->
```hcl
resource "google_project_iam_custom_role" "chat_bq_reader" {
  role_id = "${replace(var.service_name, "-", "")}BigQueryReader"
  title   = "Chat BigQuery Reader"
  permissions = [
    "bigquery.tables.get",
    "bigquery.tables.getData",
  ]
}

resource "google_project_iam_member" "chat_roles" {
  for_each = toset([
    "roles/bigquery.jobUser",
    "roles/datastore.user",
  ])
  project = var.project
  role    = each.key
  member  = "serviceAccount:${google_service_account.chat.email}"
}

resource "google_project_iam_member" "chat_custom_role" {
  project = var.project
  role    = google_project_iam_custom_role.chat_bq_reader.id
  member  = "serviceAccount:${google_service_account.chat.email}"
}
```
<!--/answer-->

**Fault C**

<!--answer:fault_c_where-->
`google_logging_project_sink.requests_to_bq`, lines 196-203.
The dataset writer IAM binding is also missing.
<!--/answer-->

<!--answer:fault_c_what-->
The log sink lacks explicit unique writer identity configuration
and a BigQuery dataset writer permission binding. Terraform may
successfully create the sink, but request log exports can fail
because its writer lacks permission to write into the destination
dataset. This prevents subsequent log analysis.
<!--/answer-->

<!--answer:fault_c_fix-->
```hcl
resource "google_logging_project_sink" "requests_to_bq" {
  name        = "${var.service_name}-requests-to-bq"
  destination = "bigquery.googleapis.com/projects/${var.project}/datasets/${google_bigquery_dataset.logs.dataset_id}"
  filter      = "resource.type = \"cloud_run_revision\" AND resource.labels.service_name = \"${var.service_name}\" AND log_name = \"projects/${var.project}/logs/run.googleapis.com%2Frequests\""
  unique_writer_identity = true

  bigquery_options {
    use_partitioned_tables = true
  }
}

resource "google_bigquery_dataset_iam_member" "sink_writer" {
  dataset_id = google_bigquery_dataset.logs.dataset_id
  role       = "roles/bigquery.dataEditor"
  member     = google_logging_project_sink.requests_to_bq.writer_identity
}

output "sink_writer_identity" {
  value = google_logging_project_sink.requests_to_bq.writer_identity
}
```
<!--/answer-->

---

## Verdict

Would you approve this PR after the three fixes, or is there anything else you would change
before it reaches your project? Which of the three faults would have been hardest to notice
*after* apply, and how would you have found out? (~60 words)

<!--answer:verdict-->
I would reject the current pull request and approve it only after
the three faults are corrected, the missing sink_writer_identity
output is restored, and validation, tests and plan review succeed.
The log sink fault would be hardest to notice because the service
could remain healthy despite failed log exports. I would verify
delivery by querying the destination BigQuery table.
<!--/answer-->
