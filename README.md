<div align="center">

<img src="/header.svg" alt="Mayur Bhusare - Backend & Distributed Systems Engineer" width="100%"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=A78BFA&center=true&vCenter=true&width=1100&height=45&lines=Go+%7C+Node.js+%7C+Distributed+Systems;OSS+Contributor+%40+GitHub+MCP+Server%2C+Grafana+Tempo%2C+Supabase+%26+Canonical+LXD;Reliable+Systems+Expect+Failure;GoQueue+~2.9k+req%2Fsec+%7C+resilient-queue+2k%2B+downloads" alt="Typing SVG" />
</a>

<br/>

[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mayurbhusare8262@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mayur-bhusare/)
[![Portfolio](https://img.shields.io/badge/Portfolio-7c3aed?style=for-the-badge&logo=vercel&logoColor=white)](https://bhusaremayur.github.io/portfolio/)
<!-- [![Coding Profiles](https://img.shields.io/badge/Coding_Profiles-0f172a?style=for-the-badge&logo=leetcode&logoColor=FFA116)](https://codolio.com/profile/mayurbhusare) -->
[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/bhusareMayur/badge.svg)](https://hub.xerj.org/contributors/bhusareMayur)

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=bhusareMayur&color=7c3aed&style=for-the-badge&label=PROFILE+VIEWS)
![Followers](https://img.shields.io/github/followers/bhusareMayur?style=for-the-badge&logo=github&color=4f46e5&labelColor=0f172a)
![Stars](https://img.shields.io/github/stars/resilient-queue/resilient-queue?style=for-the-badge&logo=github&label=resilient-queue%20Stars&color=7c3aed&labelColor=0f172a)
![npm](https://img.shields.io/npm/dt/@mayurbhusare/resilient-queue?style=for-the-badge&logo=npm&label=npm%20downloads&color=CB3837&labelColor=0f172a)

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f172a,50:4f46e5,100:7c3aed&height=2" width="100%"/>

## <img src="https://raw.githubusercontent.com/MartinHeinz/MartinHeinz/master/wave.gif" width="28"/> About Me

```yaml
name       : Mayur Bhusare
role       : Backend & Distributed Systems Engineer
location   : Pune, India
education  : B.Tech. Computer Engineering (Expected Jun 2027) | CGPA: 9.00/10
opensource : GitHub MCP Server . Grafana Tempo · Supabase Terraform Provider · Canonical LXD · Dedalus Labs Hollywood
packages   : resilient-queue (npm · 2000+ downloads)
focus      : Go, Node.js, queueing primitives, observability & failure recovery
DSA        : LeetCode Knight | Contest Rating 1960+ | Top 3.11% Globally
```

> I don't just write backend code - I **engineer reliability**. I focus on understanding *why* distributed systems fail and building primitives that help them recover cleanly.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f172a,50:4f46e5,100:7c3aed&height=2" width="100%"/>

## 🌍 Open Source

| Project | Role & Impact | Contributions |
| :--- | :--- | :---: |
| **GitHub MCP Server** | **Contributor** - Fixed OAuth cancellation races, implemented off-lock single-flight token refresh, token generation rechecks, and terminal vs. retryable error classification with concurrent recovery tests. Corrected HTTP ETag cache lookup and revalidation by enforcing `Vary` header semantics and response representation isolation. Added concurrency and integration tests. | [PR #4101](https://github.com/github/github-mcp-server/pull/4101) (Merged)<br>[PR #4152](https://github.com/github/github-mcp-server/pull/4152)<br>Merged via [#4161](https://github.com/github/github-mcp-server/pull/4161) |
| **Grafana Tempo** | **Contributor** - Fixed a data race in concurrent livestore block searches by synchronizing `combiner.IsCompleteFor` with the existing results mutex while preserving parallel block execution. Added concurrent regression tests covering WAL and completed blocks across default and `most_recent` search modes. Fixed silent storage error masking in `vparquet5` and `vparquet4` `MultiBlockIterator` by propagating non-`io.EOF` read errors. Added regression tests for bookmark failure and exhaustion paths. | [PR #8711](https://github.com/grafana/tempo/pull/8711)<br>[PR #8613](https://github.com/grafana/tempo/pull/8613)<br>(All Merged) |
| **Supabase Terraform Provider** | **Contributor** - Fixed `terraform plan` failures caused by null `static_files` entries in Edge Functions by skipping null elements during checksum calculation and deployment while preserving the original configuration. Added regression tests for mixed and all-null inputs. Resolved IPv4/IPv6 CIDR state drift using canonical prefix matching, plan-time `ValidateConfig` diagnostics, and acceptance tests. Improved API endpoint validation and whitespace normalization for `SUPABASE_API_ENDPOINT`. Fixed Terraform plan-state inconsistency during in-place database branch updates by preserving known planned values, preventing apply failures and redundant API reads. | [PR #564](https://github.com/supabase/terraform-provider-supabase/pull/564)<br>[PR #550](https://github.com/supabase/terraform-provider-supabase/pull/550)<br>[PR #492](https://github.com/supabase/terraform-provider-supabase/pull/492)<br>[PR #352](https://github.com/supabase/terraform-provider-supabase/pull/352)<br>(All Merged) |
| **Canonical LXD** | **Contributor** - Prevented `uint32` integer overflow in `ParseUint32Range` by rejecting inclusive ranges exceeding `math.MaxUint32`, preventing silent wraparound to zero. Added boundary and overflow regression tests. | [PR #19719](https://github.com/canonical/lxd/pull/19719)<br>(Merged) |
| **Dedalus Labs Hollywood** | **Contributor & Code Reviewer** - Implemented opt-in `no-unnecessary-needs` advisory linting for GitHub Actions workflows through API and CLI integration, with dependency analysis, diagnostics, and regression tests while preserving existing workflow behavior. | [PR #82](https://github.com/dedalus-labs/hollywood/pull/82)<br>(Merged) |
| **resilient-queue** | **Maintainer** - Published a lightweight, TypeScript-friendly Node.js/Redis job processing library with durable exponential-backoff retries, DLQs, atomic idempotency, concurrency, rate limiting, and stalled-job recovery (**2,000+ npm downloads**). Indexed in the [XERJ Corpus Hub](https://hub.xerj.org/contributors/bhusareMayur), a public code retrieval registry for AI agents. | [GitHub](https://github.com/resilient-queue/resilient-queue)<br>[npm](https://www.npmjs.com/package/@mayurbhusare/resilient-queue) |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f172a,50:4f46e5,100:7c3aed&height=2" width="100%"/>

## 🚀 Featured Projects

### ⚙️ GoQueue - Distributed Background Job Processing Engine
`Go` `Redis` `PostgreSQL` `Docker` `Prometheus` `Grafana` `k6`

- Architected a distributed job-processing engine in Go using **Redis** for queueing and **PostgreSQL** for job state, supporting fan-out, priority queues, and deferred scheduling.
- Implemented concurrent worker pools with Go goroutines, exponential-backoff retries, DLQ routing, visibility timeouts, graceful shutdown, and stuck-job recovery via a background reaper.
- Built **Prometheus & Grafana** dashboards tracking queue depth, throughput, retry rates, worker utilization, and latency; load-tested with k6 at **~2.9k req/sec** with zero crashes or job loss.

[![GoQueue](https://img.shields.io/badge/GitHub-GoQueue-7c3aed?style=for-the-badge&logo=github&logoColor=white&labelColor=0f172a)](https://github.com/bhusareMayur/GoQueue)

### 📨 Scalable Multi-Channel Notification System
`Node.js` `RabbitMQ` `Docker` `MySQL` `k6`

- Engineered an asynchronous notification pipeline for email, SMS, and push channels using **RabbitMQ** with channel-specific retries, dead-letter queues, and idempotent consumers.
- Recorded **p99 notification-processing latency below 450 ms** under load testing with zero observed message loss across tested retry and failure scenarios.

[![Notification System](https://img.shields.io/badge/GitHub-notification--system-4f46e5?style=for-the-badge&logo=github&logoColor=white&labelColor=0f172a)](https://github.com/bhusareMayur/notification-system)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f172a,50:4f46e5,100:7c3aed&height=2" width="100%"/>

## 💼 Experience

**Backend Developer - Lagnify (Freelance)** · *Jun 2025 - Nov 2025*
- Built a 3-module REST API backend (auth, orders, admin) for `lagnify.com` using Node.js and MongoDB.
- Owned deployment on Render, including DNS configuration, HTTPS provisioning, environment management, and production availability.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f172a,50:4f46e5,100:7c3aed&height=2" width="100%"/>

## ⚡ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=go,js,java,py,postgres,mysql,mongodb,redis,rabbitmq,nodejs,express,docker,kubernetes,aws,linux,git,prometheus,grafana&perline=9" alt="Tech icons"/>

</div>

| Category | Technologies |
| :--- | :--- |
| **Languages** | `Go` `JavaScript` `Java` `Python` `SQL` |
| **Backend & APIs** | `Node.js` `Express.js` `REST APIs` `API Gateways` `Microservices` |
| **Distributed Systems** | `Redis` `RabbitMQ` `Worker Pools` `Concurrency` `Retries` `DLQs` `Async Processing` |
| **Reliability & Obs.** | `Fault Tolerance` `Idempotency` `Rate Limiting` `Backpressure` `Load Shedding` `Prometheus` `Grafana` |
| **Databases** | `PostgreSQL` `MySQL` `MongoDB` |
| **Cloud & Tools** | `Docker` `Kubernetes` `AWS (EC2, S3, RDS, Lambda)` `Linux` `Git` `k6` |
| **Fundamentals** | `DSA` `Operating Systems` `DBMS` `Computer Networks` `OOP` `System Design` |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f172a,50:4f46e5,100:7c3aed&height=2" width="100%"/>

## 📊 GitHub Stats

<div align="center">

<img height="180" src="https://github-readme-stats.vercel.app/api?username=bhusareMayur&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0f172a&title_color=a78bfa&icon_color=7c3aed&include_all_commits=true" alt="GitHub stats"/>
<img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=bhusareMayur&layout=compact&theme=tokyonight&hide_border=true&bg_color=0f172a&title_color=a78bfa" alt="Top languages"/>

<img src="https://streak-stats.demolab.com?user=bhusareMayur&theme=tokyonight&hide_border=true&background=0f172a&ring=7c3aed&fire=a78bfa&currStreakLabel=a78bfa" alt="GitHub streak"/>

<!-- <img src="https://github-readme-activity-graph.vercel.app/graph?username=bhusareMayur&bg_color=0f172a&color=a78bfa&line=7c3aed&point=ffffff&area=true&area_color=4f46e5&hide_border=true" alt="Activity graph" width="100%"/> -->
<img src="https://github-profile-trophy.vercel.app/?username=bhusareMayur&theme=onedark&no-frame=true&no-bg=true&row=7&column=7" alt="GitHub trophies" width="100%"/>

</div>

### 🐍 Contribution Snake

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bhusareMayur/bhusareMayur/output/github-snake-dark.svg"/>
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/bhusareMayur/bhusareMayur/output/github-snake.svg" width="100%"/>
</picture>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f172a,50:4f46e5,100:7c3aed&height=2" width="100%"/>

## 🏆 Achievements

- 🏅 **LeetCode Knight** - Contest Rating **1960+** | **Top 3.11% globally** | Weekly Contest 508: Rank **361 / 37,970** (Top **0.95%**)
- 📄 **IEEE Conference Publication (2026)** - *CoastalGuard: A Community-Driven Coastal Hazard Warning System Using NLP*
- ©️ **Copyright Registered (2025)** - *AI-Based Exam Paper Recognition and Automatic Grading System* ([Certificate](https://drive.google.com/file/d/1iPYp4dcJyFGy87I2OnKSsK44vpekrOmg/view))
- 🥈 **Recursion 3.0** -  Runner-up out of 100 teams, National-level coding competition

<div align="center">

<br/>

<a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&pause=1500&color=C4B5FD&center=true&vCenter=true&width=700&lines=Reliable+systems+are+built+by+engineers+who+expect+failure." alt="Quote" /></a>

*- Mayur Bhusare*

<br/>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,50:4f46e5,100:7c3aed&height=130&section=footer"/>

</div>
