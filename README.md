# Hi, I'm Jothirmai Karri 👋

**Backend engineering · Payments & distributed systems · IIT Indore, B.Tech 2027**

Former backend engineering intern at Razorpay, with experience in KYC workflows using Go and Kafka. I'm interested in building reliable systems, debugging difficult edge cases, and making software more measurable and resilient.

**Open to work — 2027 Graduate | Backend / Software Engineering | India**

📩 **Contact:** [jothirmaikarri@gmail.com](mailto:jothirmaikarri@gmail.com)

## Featured engineering projects

| Project | What it demonstrates |
| --- | --- |
| **[PayProof](https://github.com/Jothirmai/PayProof)** | Go and PostgreSQL payment-correctness prototype for Stripe test-mode workflows. Includes bounded failure-schedule exploration, approval-bound execution, scoped audit and evidence reconciliation. |
| **[MixCheck](https://github.com/Jothirmai/mixcheck)** · [Demo](https://jothirmai.github.io/mixcheck/) | Independent Go auditor for campaign metrics. Flags audience-mix reversals, incomplete periods and unsupported A/B test conclusions; 18 labeled synthetic regression fixtures. |
| **[Delivery NDR Rescue](https://github.com/Jothirmai/Dellivery-NDR-Rescue)** | Python delivery-exception pilot with multilingual conversation flows, a SQLite action journal and an operations desk. Sandbox and simulated workflows are explicitly distinguished. |
| **[Chest Xpert](https://github.com/Jothirmai/CheXpert)** | Research prototype combining CNN finding scores, a vision-language model, FastAPI and React. Editable reports require qualified human review; not a clinically validated diagnostic system. |
| **[ChitChat](https://github.com/Jothirmai/ChitChat)** | MERN-stack chat application with authentication and account workflows. |
| **[AI Code Optimizer](https://github.com/Jothirmai/AI-Code-Optimizer)** | Code review chatbot prototype for identifying potential bugs and suggesting improvements. |

## Open-source engineering

Selected contributions and bug investigations. Each link points to the upstream discussion or pull request, and measurements refer to reproducible local tests rather than production traffic.

### Submitted pull requests

| Upstream PR | Problem addressed | Evidence |
| --- | --- | --- |
| [Razorpay Go #159](https://github.com/razorpay/razorpay-go/pull/159) | Truncated HTTP success responses could be treated as successful | 6/6 regression scenarios passing; 600 repeated cases |
| [Razorpay Go #160](https://github.com/razorpay/razorpay-go/pull/160) | JSON serialization errors were ignored in write requests | 9/9 regression scenarios passing; 900 repeated cases; net +9 production lines; CI review feedback addressed |
| [Zomato Predixy exporter #4](https://github.com/Zomato/predixy_exporter/pull/4) | Overflow observations omitted from latency histogram totals | Synthetic count corrected from 1 to 3; 3/3 regression scenarios passing |
| [Blinkit pyautomaxprocs #2](https://github.com/grofers/pyautomaxprocs/pull/2) | cgroup v2 CPU quotas and visible ancestor limits were ignored | 10/10 regression fixtures; 33/33 full-suite tests |

### Reported issues and tested proposals

| Upstream issue | Investigation |
| --- | --- |
| [Stripe Go #2519](https://github.com/stripe/stripe-go/issues/2519) | V2 pagination error path could panic; 5/5 regression scenarios passed. [Tested patch branch](https://github.com/Jothirmai/stripe-go/tree/jothirmai/v2-pagination-errors). |
| [Databricks SQL Go #651](https://github.com/databricks/databricks-sql-go/issues/651) | CloudFetch download buffer allocation; 52–58% fewer allocated bytes/op in local synthetic benchmarks across 1–20 MiB payloads. |
| [Rubrik Polaris Go SDK #479](https://github.com/rubrikinc/rubrik-polaris-sdk-for-go/issues/479) | Token-refresh waiters ignored context cancellation; 20/20 canceled waiters returned before a stalled refresh completed with proposed fix. |

**Status (28 Dec 2026):** The four PRs above are open, not merged. The three issue reports are accompanied by locally tested proposals, not upstream PRs. Contributions were AI-assisted, with regression evidence and limitations documented for review.

## Technology and engineering interests

- **Languages:** Go, Python, JavaScript, SQL
- **Backend:** HTTP APIs, PostgreSQL, Kafka, authentication, webhooks
- **Reliability:** concurrency, idempotency, retries, cancellation, failure recovery, regression testing
- **Developer tools:** Git, Docker, race detection, benchmarking, API testing

I value small, well-tested changes that solve real problems and can be explained with evidence.

---

[Explore my repositories](https://github.com/Jothirmai?tab=repositories) · [View my open-source pull requests](https://github.com/pulls?q=is%3Apr+author%3AJothirmai)
