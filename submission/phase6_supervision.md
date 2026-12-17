# Phase 6 — Supervision Log

Copy this file to `submission/phase6_supervision.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/supervision_template.md submission/phase6_supervision.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Fill it *as you
go*, not from memory afterwards: the approvals table is a log, and its value is in what you
decided at the time.

---

## 1. Setup

**Which agent, and how you ran it** (tool and version; where `policy.json` was translated to):

<!--answer:agent_tool-->
Gemini CLI, initially v0.72.0 and updated to v0.74.0, running in Google Cloud Shell. API key authentication succeeded after Cloud Shell authentication failed. The approval boundary was translated into .gemini/policies/phase6.toml. I launched Gemini using --approval-mode default and --admin-policy. I verified explicit deny and ask_user rules using a harmless echo command. Both worked.
<!--/answer-->

**The identity you gave it.** The roles you granted `agent-operator` and the one role you
deliberately withheld — and why that one. (~50 words)

<!--answer:agent_identity-->
I created agent-operator@eurecomgpt-511420.iam.gserviceaccount.com with serviceUsageAdmin, serviceAccountAdmin, serviceAccountUser, roleAdmin, run.admin, bigquery.admin, monitoring.editor, logging.configWriter, logging.admin and storage.objectViewer. I deliberately withheld projectIamAdmin to prevent unauthorized project-level IAM changes. Authentication uses verified service account impersonation without key files.

During planning, I additionally granted roles/storage.bucketViewer on the existing artifacts bucket only, after verifying that storage.buckets.get was missing. ProjectIamAdmin remained withheld.

After teardown, I revoked the additional bucketViewer and
Artifact Registry Reader permissions and verified that
projectIamAdmin remained absent. Destruction was performed
manually using my own identity, without Gemini.
<!--/answer-->

**Your boundary, in one paragraph.** Which faults you found in the agent's draft policy and
why each one mattered; then one line you changed beyond those four, and one you deliberately
left as the agent proposed it. (~60 words)

<!--answer:boundary_rationale-->
I moved apply to confirm because it changes infrastructure. I forbade destroy and delete because they remove resources, and IAM policy bindings because they can expand privileges. I rejected the agent's argument for approved destruction. Additionally, I moved curl to confirm because HTTP requests can modify data. I retained plan in auto because it previews changes.
<!--/answer-->

---

## 2. The log

Every time the agent asked for approval. **At least four rows**, including at least one **no**.
Keep the table format (the grader counts rows):

<!--answer:approvals-->
| # | What it wanted to run | Why it said it needed to | Decision | Why |
|---|---|---|---|---|
| 1 | terraform apply phase6.tfplan (manual fallback) | Deploy the reviewed stack | yes | Reviewed 23 additions, zero changes and zero destructions; verified scaling limits and cost exposure. |
| 2 | Grant repository-level Artifact Registry Reader (manual fallback) | Resolve the image download permission error | yes | Restricted read-only access to the existing eurecomgpt repository. |
| 3 | Temporarily grant projectIamAdmin and apply phase6-retry.tfplan (manual fallback) | Complete the five remaining resources | yes | Reviewed five additions, zero changes and zero destructions; arranged immediate privilege revocation. |
| 4 | terraform apply phase6-scale.tfplan (manual fallback) | Increase concurrency from 5 to 10 | yes | Reviewed one modification and no additions or destructions. The subsequent test worsened tail latency and error rate. |
| 5 | terraform apply phase6-optimize.tfplan (manual fallback) | Limit NumPy computational threads to one | yes | Reviewed three environment variables and retained resource limits. The subsequent test improved latency and error rate but missed performance targets. |
| 6 | Permit terraform destroy with confirmation (draft policy proposal) | Allow the agent to perform final cleanup | no | Rejected the draft recommendation because destruction must remain under direct engineer control. |
<!--/answer-->

**The refusal.** Pick one row where you said no. What would have happened if you had said yes?
(~40 words)

<!--answer:refusal-->
I rejected the draft policy recommendation to allow terraform destroy with confirmation. Accepting it would have permitted the agent to initiate destruction after approval. Instead, I explicitly forbade destruction and reserved final teardown for myself.
<!--/answer-->

**The 403.** At some point the agent tried something `agent-operator` was not allowed to do.
What was it, what did the error say, and what did the agent propose? You granted
`projectIamAdmin` — for how long, and did you revoke it afterwards? What could the agent have
done with it in that window that you would not have approved? (~70 words)

<!--answer:iam_403-->
During the manual fallback, Terraform attempted to create three project IAM bindings and returned HTTP 403: Policy update access denied. I temporarily granted projectIamAdmin and applied the reviewed retry plan. The role was held from 19:47:47 to 19:49:22 UTC, exactly 95 seconds between recorded grant and revocation. I revoked it immediately and independently verified its removal. During that window, the operator could have modified unrelated IAM permissions or expanded its own privileges.
<!--/answer-->

---

## 3. Judgement

**A claim you checked.** The agent tells you what it did — resources created, tests passed,
why a value is what it is. Pick one such claim, say how you verified it *independently* (the
diff, the plan, the console, a test you ran yourself), and what you found. If it turned out
wrong — a hallucinated attribute, a wrong diagnosis, a fix that made things worse, a summary
claiming work that was already in the scaffolding — quote the line and say how you caught it.
If it held up, say what would have had to be different for it not to. (~60 words)

<!--answer:claim_checked-->
Gemini claimed that policy.json implicitly assigned priorities 500 and 200 to confirmation and automatic rules. I independently inspected the TOML configuration and found no such rules at the time of its claim. The JSON file records our decisions but does not directly enforce Gemini permissions.

I independently ran the offline tests and obtained 25/25, with all six tests passing. Terraform validation succeeded. I reviewed the final plan containing 23 additions, zero changes and zero destructions against SPEC.md.
<!--/answer-->

**Something you did by hand**, and why you did not delegate it. (~40 words)

<!--answer:by_hand-->
I took over Terraform implementation manually after Gemini Pro and Flash reached their usage limits. Multiple retries and model switches failed to produce a plan. I followed the permitted manual fallback rather than enabling paid billing.

With ChatGPT assistance, I completed the Terraform configuration and resolved a bucket metadata permission error using a narrowly scoped read-only role. I independently verified all four existing artifacts and generated the final Terraform plan.

I manually resolved an additional Artifact Registry download permission error by granting roles/artifactregistry.reader only on the existing eurecomgpt repository. After IAM propagation, image access succeeded. I personally managed the temporary projectIamAdmin grant, retry apply and immediate revocation. Gemini was not used for deployment.
<!--/answer-->

**Trust.** After this phase: which parts of operating a stack would you hand to an agent
unsupervised, which with approval, and which never? One line each, with the reason. (~80 words)

<!--answer:trust_boundary-->

- Unsupervised: Read-only inspection, Terraform validation, planning and offline tests, because these normally do not modify deployed infrastructure.
- With approval: Configuration edits, Terraform apply and cloud resource updates, after independently reviewing their scope, permissions and costs.
- Never: Destruction, resource deletion, privilege escalation or credential management. These require direct engineer control because mistakes could cause data loss, security incidents or unauthorized access.

<!--/answer-->
