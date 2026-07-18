# AWS SAA-C03 — Rules & Gotchas Notebook

> Daily dump of exam-relevant rules, keywords, and "gotcha" facts.
> Add a new dated entry each study day. Rewatch/reread this whole file before the exam.

---

## How to use this file
- Every study day, add a new `## YYYY-MM-DD — <topic>` section at the bottom.
- Write rules as **short, exact statements** — the kind that flips a scenario question.
- Bold the trigger keyword from the exam question (e.g. **"least operational overhead"**, **"cross-region"**, **"strongly consistent"**).
- No explanations needed — this is a rules dump, not a course. Keep it scannable.

---

## Template (copy this block for each new day)

```
## YYYY-MM-DD — Topic

- **Keyword:** "..." → **Rule:** ...
- **Keyword:** "..." → **Rule:** ...
- Gotcha: ...
```

---

## 2026-07-18 — Example entries (delete once you start)

- **Keyword:** "least operational overhead" → **Rule:** favor managed/serverless (S3, Lambda, DynamoDB, Fargate) over self-managed EC2/EBS solutions.
- **Keyword:** "strongly consistent read" → **Rule:** DynamoDB supports it; S3 is strongly consistent for all operations since Dec 2020.
- **Keyword:** "cross-region, low latency read replica" → **Rule:** Aurora Global Database, not standard cross-region read replica.
- Gotcha: NAT Gateway is AZ-scoped — deploy one per AZ for HA, not one for the whole VPC.

---

<!-- Start adding your daily entries below this line -->

## 2026-07-19 —
Rule: Never use long-term IAM user credentials inside AWS services. Use IAM Roles instead.
