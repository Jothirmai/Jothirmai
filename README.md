# Hi, I'm Jothirmai Karri

**Creator of Binwake · Backend & infrastructure engineering · IIT Indore, B.Tech 2027**

Former backend engineering intern at Razorpay, with experience in KYC workflows using Go and Kafka. I build reliability-focused developer tools, investigate bugs and performance bottlenecks in upstream codebases, and validate proposed fixes with reproducible tests.

**Open to full-time graduate SWE opportunities in backend / infrastructure engineering, India — June 2027.**

Contact: [jothirmaikarri@gmail.com](mailto:jothirmaikarri@gmail.com)

## Binwake — static OCI startup compatibility validation

**[GitHub repository](https://github.com/Jothirmai/binwake)** · [v2.1.0 release](https://github.com/Jothirmai/binwake/releases/tag/v2.1.0) · [GitHub Marketplace](https://github.com/marketplace/actions/binwake)

A container image can build successfully yet fail at startup because its entrypoint, interpreter, or dynamic loader is incompatible with the declared platform. Binwake is my open-source Go tool for detecting these defects before deployment, without executing target code or requiring a Docker daemon or emulation.

It reads registry images and offline OCI layouts, reconstructs the filesystem view, resolves startup executables and interpreters, and optionally checks shared libraries and ABI compatibility. Machine-readable results distinguish PASS, FAIL and INCONCLUSIVE for CI/CD.

**Verified results — v2.1.0 scanner, controlled GitHub Actions benchmarks (29 Dec 2026)**

| Measurement | Result |
| --- | --- |
| Injected architecture mismatches rejected | 12/12 |
| Compatible architecture controls accepted | 12/12 |
| Independent injected startup defects detected (opt-in checks enabled) | 6/6 |
| 350 MiB registry-to-result median | Binwake **1.033 s** vs CST + Docker pull **7.696 s** (CST workflow took 7.45× as long) |
| Same fixture, Tare + OCI acquisition | 0.911 s |
| Accounted client filesystem writes during measured registry scans | 0 B |

The benchmark uses controlled local-registry fixtures; the configured workflows have different validation scopes. Tare was faster on the largest fixture. These results do not imply feature equivalence, universal performance, or a guarantee of zero physical disk activity. Binwake complements native runtime and smoke tests.

**Real-world validation:** Reproduced historical packaging/startup defects reported in [Calico](https://github.com/projectcalico/calico/issues/13183), [Bitnami Minideb](https://github.com/bitnami/minideb/issues/241), and [LiteLLM](https://github.com/BerriAI/litellm/issues/47887). The exact Calico and LiteLLM reproductions were recorded with v1.0.0; pinned bad and corrected Calico/Bitnami controls matched all four expected outcomes with the v2 scanner. These are maintainer-run reproductions, not claims of independent adoption.

[Benchmark methodology and raw data](https://github.com/Jothirmai/binwake#benchmark-startup-validation-on-github-actions) · [Validation evidence](https://github.com/Jothirmai/binwake/blob/main/docs/validation.md) · [Quick start](https://github.com/Jothirmai/binwake#quick-start)

## Open-source contributions

I investigate, reproduce, implement and test changes across infrastructure, SDKs, networking, data processing and reliability. Each link leads directly to the upstream PR and its discussion.

**As of 30 Dec 2026:** 36 upstream PRs (34 code contributions and 2 documentation/listing proposals), including **one merged upstream PR**. The five PRs in my own repositories/forks are listed separately below. Open does not mean accepted or merged. Performance figures are scoped to the synthetic/local workloads documented in the linked PRs; they are not production savings estimates. Contributions were AI-assisted, with regression evidence and limitations documented for review.

### Upstream code contributions

| Repository / PR | Contribution | Status | Evidence |
| --- | --- | --- | --- |
| [uber/causalml #1404](https://github.com/uber/causalml/pull/1404) | Avoid repeated feature-matrix copies during replacement matching | **Merged** | 30.9–32.1% lower median runtime; 24.7–36.0% lower peak RSS |
| [uber/causalml #1405](https://github.com/uber/causalml/pull/1405) | Prevent signed int64 overflow in nearest-neighbor matching | Open | 14/14 fork CI checks passed; upstream PR open |
| [uber/h3-py #527](https://github.com/uber/h3-py/pull/527) | Reduce intermediate allocations in GeoJSON conversion | Open | 27.4% lower conversion time and 46.9% lower additional peak RSS on largest polygon |
| [uber/h3-py #528](https://github.com/uber/h3-py/pull/528) | Reduce string cell collection decoding overhead | Open | 45.0% lower decode time; peak RSS 112.75 → 81.46 MiB |
| [uber-go/zap #1638](https://github.com/uber-go/zap/pull/1638) | Avoid temporary allocations in binary JSON field encoding | Open | 2 → 0 allocations/op for nonempty tested fields; 4 KiB: 6,881 → 2,700 ns/op |
| [databricks/databricks-sql-go #652](https://github.com/databricks/databricks-sql-go/pull/652) | Reduce known-length CloudFetch download allocations | Open | 40.7–57.6% fewer allocated bytes/op on 1–20 MiB payloads |
| [databricks/databricks-sql-go #653](https://github.com/databricks/databricks-sql-go/pull/653) | Reduce wide DECIMAL formatting allocations | Open | 76.2% fewer bytes/op; 268.4 → 83.34 ns/op on DECIMAL(38,18) |
| [databricks/databricks-sql-go #654](https://github.com/databricks/databricks-sql-go/pull/654) | Coalesce concurrent cached token refreshes | Open | 32 → 1 provider calls in cold/expired cache controls |
| [databricks/databricks-sql-go #655](https://github.com/databricks/databricks-sql-go/pull/655) | Skip schema-only IPC batches without ending result iteration | Open | 8/8 regressions passed; 100 repeated runs |
| [databricks/databricks-sql-python #1136](https://github.com/databricks/databricks-sql-python/pull/1136) | Throttle retries after failed feature flag refreshes | Open | Cold-cache test: 101 → 1 HTTP calls |
| [databricks/databricks-sql-python #1137](https://github.com/databricks/databricks-sql-python/pull/1137) | Isolate retry budgets across concurrent requests | Open | 28/28 expanded tests; 60/60 repeated regression cases |
| [databricks/databricks-sql-python #1138](https://github.com/databricks/databricks-sql-python/pull/1138) | Coalesce concurrent token federation refreshes | Open | 16 → 1 mocked token exchanges on cold/expired cache |
| [DataDog/datadog-go #425](https://github.com/DataDog/datadog-go/pull/425) | Eliminate temporary slices when flushing aggregated sets | Open | 1,024 contexts: 1,039 → 15 allocations/flush; 32.7% lower median time |
| [DataDog/tare #22](https://github.com/DataDog/tare/pull/22) | Preserve filesystem-discovery warnings alongside runtime checks | Open | 20 repeated regression runs; local race, vet and OCI tests passed |
| [redis/go-redis #4663](https://github.com/redis/go-redis/pull/4663) | Reduce ScanSlice allocations with bounded growth hints | Open | Local benchmarks and compatibility regression tests |
| [sarvamai/knowledge-fabric-memory-integrations #13](https://github.com/sarvamai/knowledge-fabric-memory-integrations/pull/13) | Skip transcript deduplication when recall returns no memories | Open | 256-turn empty recall: 95.4% lower median hook CPU time; 67 tests passed |
| [sarvamai/knowledge-fabric-memory-integrations #12](https://github.com/sarvamai/knowledge-fabric-memory-integrations/pull/12) | Preserve unsent memory turns during backlog recovery | Open | Before: 4/50 silently lost; after: 50/50 delivered in order |
| [sarvamai/dify-plugin-sarvam #9](https://github.com/sarvamai/dify-plugin-sarvam/pull/9) | Avoid quadratic scans of incomplete Markdown links | Open | 16k unmatched brackets: 1,653.275 → 2.684 ms; ordinary-text controls slightly slower |
| [sarvamai/sarvam-mcp #190](https://github.com/sarvamai/sarvam-mcp/pull/190) | Publish generated files atomically | Open | 5/5 simulated write-failure preservation cases passed; 292 unit tests |
| [razorpay/razorpay-go #159](https://github.com/razorpay/razorpay-go/pull/159) | Propagate read errors for truncated HTTP success responses | Open | 6/6 regression scenarios; 600 repeated cases |
| [razorpay/razorpay-go #160](https://github.com/razorpay/razorpay-go/pull/160) | Return JSON encoding errors before sending writes | Open | 9/9 scenarios; 900 repeated cases |
| [razorpay/razorpay-go #161](https://github.com/razorpay/razorpay-go/pull/161) | Return document upload errors instead of exiting the process | Open | 12/12 scenarios including nil file, closed file, invalid URL and success |
| [razorpay/razorpay-python #366](https://github.com/razorpay/razorpay-python/pull/366) | Isolate per-request headers from caller-owned mappings | Open | Executable header isolation regression tests |
| [razorpay/razorpay-python #369](https://github.com/razorpay/razorpay-python/pull/369) | Cache successful SDK version lookups | Open | 1,000 → 1 installed-version lookups on reused-client workload; 37.0% lower loopback GET median |
| [Zomato/espresso #66](https://github.com/Zomato/espresso/pull/66) | Make image URL replacement deterministic and non-cascading | Open | Byte-for-byte output controls; local allocation benchmarks |
| [Zomato/espresso #67](https://github.com/Zomato/espresso/pull/67) | Close PDF input readers on success and failure | Open | 128 → 0 leaked input handles in each synthetic scenario |
| [Zomato/espresso #68](https://github.com/Zomato/espresso/pull/68) | Avoid copying fresh in-memory PDF inputs | Open | 16 MiB payload: 20.4% lower median time and 20.0% fewer allocated bytes |
| [Zomato/predixy_exporter #4](https://github.com/Zomato/predixy_exporter/pull/4) | Include overflow observations in latency histogram totals | Open | Synthetic histogram count corrected from 1 to 3 |
| [grofers/pyautomaxprocs #2](https://github.com/grofers/pyautomaxprocs/pull/2) | Honor cgroup v2 quota and visible ancestor limits | Open | 10/10 regression fixtures; 33/33 full-suite tests |
| [grofers/pyautomaxprocs #3](https://github.com/grofers/pyautomaxprocs/pull/3) | Respect process CPU affinity in worker recommendations | Open | Real Linux affinity controls; 32/32 full-suite tests |
| [paypal/agent-toolkit #130](https://github.com/paypal/agent-toolkit/pull/130) | Propagate malformed nonempty response errors | Open | 12/12 malformed 2xx cases surfaced errors; valid controls unchanged |
| [paypal/agent-toolkit #131](https://github.com/paypal/agent-toolkit/pull/131) | Reuse OAuth access tokens until expiry | Open | 100 → 1 token requests sequentially; 32 → 1 concurrently (mocked) |
| [paypal/agent-toolkit #132](https://github.com/paypal/agent-toolkit/pull/132) | Bound OAuth and API connect/read timeouts | Open | Configurable positive timeouts; isolated delayed-response tests |
| [Netflix/spectator-py #122](https://github.com/Netflix/spectator-py/pull/122) | Preserve metric lines in oversized buffered UDP payloads | Open | 6/6 regressions; 164 local tests passed (Unix socket tests excluded) |

### Binwake ecosystem listing proposals

| Repository / PR | Contribution | Status | Evidence |
| --- | --- | --- | --- |
| [opencontainers/image-spec #1355](https://github.com/opencontainers/image-spec/pull/1355) | Propose listing Binwake as an OCI image implementation | Open | Documentation/listing proposal; not an accepted integration |
| [veggiemonk/awesome-docker #1710](https://github.com/veggiemonk/awesome-docker/pull/1710) | Propose listing Binwake under container image testing | Open | Documentation/listing proposal; not an accepted listing |

### Own-project and fork-validation PRs

| Repository / PR | Contribution | Status | Evidence |
| --- | --- | --- | --- |
| [Jothirmai/binwake #1](https://github.com/Jothirmai/binwake/pull/1) | Binwake v2 dependency, GNU ABI, shell and platform validation | **Merged** | Merged into own project |
| [Jothirmai/binwake #2](https://github.com/Jothirmai/binwake/pull/2) | Startup compatibility contracts and deployment gates | **Merged** | Merged into own project |
| [Jothirmai/binwake #3](https://github.com/Jothirmai/binwake/pull/3) | Release v2.1.0 deployment-aware startup compatibility | **Merged** | Merged into own project |
| [Jothirmai/causalml #1](https://github.com/Jothirmai/causalml/pull/1) | CI-only validation: signed int64 matching overflow | Open | Fork-only validation for upstream #1405 |
| [Jothirmai/causalml #2](https://github.com/Jothirmai/causalml/pull/2) | CI-only validation: replacement matching memory optimization | **Merged** | Fork-only validation for upstream #1404 |

[View all authored pull requests](https://github.com/pulls?q=is%3Apr+author%3AJothirmai)

### Selected bug investigations

| Upstream issue | Investigation |
| --- | --- |
| [Datadog Tare #24](https://github.com/DataDog/tare/issues/24) | Maintainer acknowledged a startup architecture validation gap and intends to address it after the code freeze. No Binwake adoption claimed. |
| [Uber CausalML #1367](https://github.com/uber/causalml/issues/1367) | Reproduced replacement-matching memory overhead; corresponding PR #1404 merged. |
| [Uber CausalML #1365](https://github.com/uber/causalml/issues/1365) | Reproduced signed int64 overflow; corresponding upstream PR #1405 open. |
| [Databricks SQL Go #651](https://github.com/databricks/databricks-sql-go/issues/651) | Investigated CloudFetch allocation overhead; corresponding upstream PR #652 open. |
| [Stripe Go #2519](https://github.com/stripe/stripe-go/issues/2519) | Reproduced a pagination error-path panic; [locally tested proposal](https://github.com/Jothirmai/stripe-go/tree/jothirmai/v2-pagination-errors). |
| [Rubrik Polaris Go SDK #479](https://github.com/rubrikinc/rubrik-polaris-sdk-for-go/issues/479) | Investigated token-refresh waiters ignoring cancellation; locally tested proposal. |

## Other engineering projects

| Project | What it demonstrates |
| --- | --- |
| **[PayProof](https://github.com/Jothirmai/PayProof)** | Go and PostgreSQL payment-correctness prototype for Stripe test-mode workflows. Includes bounded failure-schedule exploration, approval-bound execution, scoped audit and evidence reconciliation. |
| **[MixCheck](https://github.com/Jothirmai/mixcheck)** · [Demo](https://jothirmai.github.io/mixcheck/) | Independent Go auditor for campaign metrics. Flags audience-mix reversals, incomplete periods and unsupported A/B test conclusions; 18 labeled synthetic regression fixtures. |
| **[Delivery NDR Rescue](https://github.com/Jothirmai/Dellivery-NDR-Rescue)** | Python delivery-exception pilot with multilingual conversation flows, a SQLite action journal and an operations desk. Sandbox and simulated workflows are explicitly distinguished. |
| **[Chest Xpert](https://github.com/Jothirmai/CheXpert)** | Research prototype combining CNN finding scores, a vision-language model, FastAPI and React. Editable reports require qualified human review; not a clinically validated diagnostic system. |
| **[ChitChat](https://github.com/Jothirmai/ChitChat)** | MERN-stack chat application with authentication and account workflows. |
| **[AI Code Optimizer](https://github.com/Jothirmai/AI-Code-Optimizer)** | Code review chatbot prototype for identifying potential bugs and suggesting improvements. |

## Technology and engineering interests

- **Languages:** Go, Python, JavaScript, SQL
- **Backend:** HTTP APIs, PostgreSQL, Kafka, authentication, webhooks
- **Reliability:** concurrency, idempotency, retries, cancellation, failure recovery, regression testing
- **Infrastructure & developer tools:** OCI images, ELF inspection, Docker, GitHub Actions, Git, race detection, benchmarking, API testing

I value small, well-tested changes that solve real problems and can be explained with evidence.

---

[Explore my repositories](https://github.com/Jothirmai?tab=repositories) · [View my open-source pull requests](https://github.com/pulls?q=is%3Apr+author%3AJothirmai)
