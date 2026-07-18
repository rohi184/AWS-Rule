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



---

<!-- Start adding your daily entries below this line -->

## 2026-07-18 —
Rule: Never use long-term IAM user credentials inside AWS services. Use IAM Roles instead.
| Service                 | Purpose                                                              |
| ----------------------- | -------------------------------------------------------------------- |
| **AWS WAF**             | Filters HTTP/HTTPS traffic, rate limiting, blocks malicious requests |
| **AWS Shield Standard** | Automatic protection against common DDoS attacks                     |
| **AWS Shield Advanced** | Enhanced DDoS protection for critical applications                   |
| **Amazon GuardDuty**    | Detects threats and suspicious behavior                              |
| **Amazon Inspector**    | Finds software vulnerabilities                                       |
| **Network ACL**         | Basic subnet-level IP filtering                                      |

