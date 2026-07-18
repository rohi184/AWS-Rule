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
1) Rule: Never use long-term IAM user credentials inside AWS services. Use IAM Roles instead.

2) Security Rule:
| Service                 | Purpose                                                              |
| ----------------------- | -------------------------------------------------------------------- |
| **AWS WAF**             | Filters HTTP/HTTPS traffic, rate limiting, blocks malicious requests |
| **AWS Shield Standard** | Automatic protection against common DDoS attacks                     |
| **AWS Shield Advanced** | Enhanced DDoS protection for critical applications                   |
| **Amazon GuardDuty**    | Detects threats and suspicious behavior                              |
| **Amazon Inspector**    | Finds software vulnerabilities                                       |
| **Network ACL**         | Basic subnet-level IP filtering                                      |

3)
| **AWS Service**          | **What it Does**                                               | **When to Use (Exam Clue)**                                      | **Can Block Traffic?**     | **Layer**                          |
| ------------------------ | -------------------------------------------------------------- | ---------------------------------------------------------------- | -------------------------- | ---------------------------------- |
| **AWS WAF**              | Filters HTTP/HTTPS requests using rules                        | SQL Injection, XSS, bots, rate limiting, malicious web requests  | ✅ Yes                      | Layer 7 (Application)              |
| **AWS Shield Standard**  | Automatic DDoS protection                                      | Basic DDoS protection (enabled by default)                       | ✅ Yes (network attacks)    | Layer 3/4                          |
| **AWS Shield Advanced**  | Advanced DDoS protection with 24/7 DRT support                 | Mission-critical applications needing enhanced DDoS protection   | ✅ Yes                      | Layer 3/4 & integrated protections |
| **Amazon GuardDuty**     | Detects threats using logs                                     | Suspicious API calls, compromised EC2, malware, unusual behavior | ❌ No (Detection only)      | Monitoring                         |
| **Amazon Inspector**     | Scans workloads for vulnerabilities                            | EC2, ECR, Lambda vulnerability scanning, CVEs                    | ❌ No                       | Security Assessment                |
| **Network ACL (NACL)**   | Stateless subnet firewall                                      | Allow/Deny IPs or CIDR blocks at subnet level                    | ✅ Yes                      | Network (Subnet)                   |
| **Security Group**       | Stateful instance firewall                                     | Control inbound/outbound traffic to EC2, ALB, RDS, etc.          | ✅ Yes                      | Instance/ENI                       |
| **AWS Firewall Manager** | Centrally manages WAF, Shield, Security Groups across accounts | Multi-account security management                                | Depends on managed service | Organization                       |


