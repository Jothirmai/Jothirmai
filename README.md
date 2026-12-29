# Hi, I'm Jothirmai Karri 👋

**Creator of Binwake · Backend & infrastructure engineering · Distributed systems · IIT Indore, B.Tech 2027**

Former backend engineering intern at Razorpay, with experience in KYC workflows using Go and Kafka. I build reliability-focused developer tools, investigate difficult infrastructure and backend failures, and validate fixes with reproducible tests.

**Open to work — 2027 Graduate | Software Engineering (Backend / Infrastructure) | India**

📩 **Contact:** [jothirmaikarri@gmail.com](mailto:jothirmaikarri@gmail.com)

## Flagship project — Binwake

**[Binwake v2.0.0](https://github.com/Jothirmai/binwake)** · [GitHub Marketplace](https://github.com/marketplace/actions/binwake) · [Release](https://github.com/Jothirmai/binwake/releases/tag/v2.0.0)

An open-source, daemonless container startup compatibility gate written in Go. It checks whether an OCI image's declared platform matches its actual entrypoint, interpreters and native executables, without executing target code or requiring Docker or emulation. Optional checks cover selected shared-library dependencies and ABI requirements.

**Measured on GitHub Actions (`ubuntu-latest`, 29 Dec 2026):**

| Result | Verified measurement |
| --- | --- |
| Injected architecture mismatches detected | 12/12 |
| `ARCH_MISMATCH` detection on a 350.86 MiB synthetic image | 0.759 s |
| Largest paired good-image fixture: Binwake vs Google Container Structure Test + Docker pull | 0.758 s vs 6.889 s (median) |
| Median accounted client writes in primary good-image trials | 0 B |

Binwake also reproduced previously reported container packaging and startup defects in [Calico](https://github.com/projectcalico/calico/issues/13183), [Bitnami Minideb](https://github.com/bitnami/minideb/issues/241) and [LiteLLM](https://github.com/BerriAI/litellm/issues/47887).

[Benchmark results and methodology (including Datadog Tare)](https://github.com/Jothirmai/binwake#benchmark-startup-validation-on-github-actions) · [Real-world validation evidence](https://github.com/Jothirmai/binwake/blob/main/docs/validation.md)

*Measurements use controlled images and a local fixture registry. The workflows have different scopes; static startup validation complements runtime tests.*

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
| [Razorpay Go #161](https://github.com/razorpay/razorpay-go/pull/161) | Document upload failures could panic or terminate the caller | 1,200 repeated regression subcases passing; race and vet checks passing |
| [Zomato Predixy exporter #4](https://github.com/Zomato/predixy_exporter/pull/4) | Overflow observations omitted from latency histogram totals | Synthetic count corrected from 1 to 3; 3/3 regression scenarios passing |
| [Blinkit pyautomaxprocs #2](https://github.com/grofers/pyautomaxprocs/pull/2) | cgroup v2 CPU quotas and visible ancestor limits were ignored | 10/10 regression fixtures; 33/33 full-suite tests |
| [Blinkit pyautomaxprocs #3](https://github.com/grofers/pyautomaxprocs/pull/3) | Worker-count recommendations ignored process CPU affinity | Tested real Linux affinity restrictions; 32/32 full-suite tests passing |
| [Datadog Tare #22](https://github.com/DataDog/tare/pull/22) | Runtime checks could overwrite filesystem-discovery warnings | Regression repeated 20 times; local race, vet and OCI tests passing |

### Reported issues and tested proposals

| Upstream issue | Investigation |
| --- | --- |
| [Stripe Go #2519](https://github.com/stripe/stripe-go/issues/2519) | V2 pagination error path could panic; 5/5 regression scenarios passed. [Tested patch branch](https://github.com/Jothirmai/stripe-go/tree/jothirmai/v2-pagination-errors). |
| [Databricks SQL Go #651](https://github.com/databricks/databricks-sql-go/issues/651) | CloudFetch download buffer allocation; 52–58% fewer allocated bytes/op in local synthetic benchmarks across 1–20 MiB payloads. |
| [Rubrik Polaris Go SDK #479](https://github.com/rubrikinc/rubrik-polaris-sdk-for-go/issues/479) | Token-refresh waiters ignored context cancellation; 20/20 canceled waiters returned before a stalled refresh completed with proposed fix. |

**Status (29 Dec 2026):** All seven PRs above are open, not merged. The three issue reports are accompanied by locally tested proposals, not upstream PRs. Contributions were AI-assisted, with regression evidence and limitations documented for review.

## Technology and engineering interests

- **Languages:** Go, Python, JavaScript, SQL
- **Backend:** HTTP APIs, PostgreSQL, Kafka, authentication, webhooks
- **Reliability:** concurrency, idempotency, retries, cancellation, failure recovery, regression testing
- **Infrastructure & developer tools:** OCI images, ELF inspection, Docker, GitHub Actions, Git, race detection, benchmarking, API testing

I value small, well-tested changes that solve real problems and can be explained with evidence.

---

[Explore my repositories](https://github.com/Jothirmai?tab=repositories) · [View my open-source pull requests](https://github.com/pulls?q=is%3Apr+author%3AJothirmai)
