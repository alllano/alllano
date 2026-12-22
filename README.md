<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,50:24283b,100:414868&height=215&section=header&text=Alejandro%20L%C3%B3pez&fontSize=42&fontColor=7aa2f7&desc=Backend%20%26%20Full%20Stack%20Engineer%20%7C%20Distributed%20Systems%20%26%20AI%20Workflows&descSize=16&descColor=a9b1d6&descAlignY=64&animation=fadeIn" alt="Alejandro López Header" />
</p>

<p align="center">
  Backend and full-stack software engineer based in Medellín, Colombia.<br/>
  I build distributed B2B services, debug production state issues, and design CLI agent workflows for predictable AI-assisted development.
</p>

<p align="center">
  <a href="https://linkedin.com/in/alejandro-lopez-llano">
    <img src="https://img.shields.io/badge/LinkedIn-Alejandro_López-7aa2f7?style=for-the-badge&logo=linkedin&logoColor=1a1b27" alt="LinkedIn" />
  </a>
  <a href="mailto:devlopezllano@gmail.com">
    <img src="https://img.shields.io/badge/Email-devlopezllano@gmail.com-bb9af7?style=for-the-badge&logo=gmail&logoColor=1a1b27" alt="Email" />
  </a>
  <img src="https://img.shields.io/badge/Medellín,_CO-Remote_Ready-9ece6a?style=for-the-badge&logo=googlemaps&logoColor=1a1b27" alt="Location" />
</p>

---

### Production Background

- **Distributed systems debugging:** Worked on multi-service B2B platforms deployed across Latin America and the US. Traced state bugs left behind by monolith-to-microservices migrations (such as in-memory .NET caches breaking across Kubernetes pods during multi-minute user flows), client-side timer drift, and third-party API failures.
- **Cloud performance and FinOps:** Tuned Azure Data Factory ETL pipelines and backend workloads to speed up execution and lower monthly cloud bills.
- **Availability:** Open to remote Backend or Full Stack roles (Semi-Senior) and technical consulting on APIs, cloud integrations, and AI automation.

---

### Currently Building

Two active projects hosted in private repositories before public release:

#### SharedShopping
A shared household shopping, expense-splitting, and price-history app built with Clean Architecture.
- **Database design:** Relational schema modeled in DBML (41 tables, 76 foreign keys) with strict decimal precision for money, multi-user expense redistribution, and immutable JSONB invoice snapshots.
- **Offline-first sync:** Uses PostgreSQL (Neon) as the primary store, Redis for distributed cache and live state, and local SQLite on the client so the app works without internet.
- **Delivery workflow:** Modular full-stack codebase with explicit DTO contracts, task-scoped Gitflow (`feat/*` -> `branch-dev` -> `main`), and Mermaid diagrams updated from code diffs.

#### Multi-Agent Engineering & Governance CLI
A CLI orchestration setup around Claude Code and Gemini CLI that enforces spec-driven development and keeps token costs predictable.
- **Model routing and failover:** Local LiteLLM proxy that splits traffic by task complexity (heavy models for code review and quality gates, standard models for implementation, fast models for AST scans and Git tasks) with automatic cross-provider fallback.
- **Deterministic guardrails:** Python hooks and CLI scripts that truncate noisy tool outputs (`output-guard`), catch documentation drift (`check-doc-drift`), compact completed tasks, and log token spend per task.
- **Hybrid code navigation:** Combines Tree-sitter AST graphs (`graphify`) for repository structure with LSP semantic resolution (Serena MCP) for multi-file refactors.
- **Knowledge boundary:** Separates repository execution context (`docs/tasks.md`, `docs/architecture-map.json`, Mermaid diagrams) from product discovery and ADRs stored in an external Obsidian vault.

---

### How I Work

- **Isolated task execution:** Fresh context session per task, written DTO contracts before implementation, and human review on every pull request (no auto-merge).
- **Context and token discipline:** Structured prompt ordering for prompt caching, automated pruning of finished tasks while keeping architectural decisions, and per-task token telemetry.
- **Architecture as code:** Relational schemas maintained in DBML and system topology synced through Mermaid diagrams.

---

### Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & APIs** | Node.js, NestJS, Go, C# / .NET Core, Clean Architecture, REST / DTO Contracts, GraphQL |
| **Frontend & Mobile** | React, React Native, Angular 18, TypeScript, RxJS, Tailwind CSS |
| **Data & Caching** | PostgreSQL (Neon), Redis, SQLite, Elasticsearch, SQL Server, MongoDB |
| **Cloud & Observability** | AWS (Cognito, S3, Parameter Store, Bedrock), GCP, Microsoft Azure (DevOps, Entra ID, Data Factory, Blob Storage), Docker, Kubernetes, Datadog, Sentry |
| **AI Engineering & DevOps** | Claude Code, Gemini CLI, LiteLLM Proxy, MCP (Serena, Tree-sitter / Graphify), Python Hooks, GitHub Copilot, GitHub Actions |

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,nodejs,nestjs,react,angular,go,cs,dotnet,tailwind,aws,gcp,azure,docker,kubernetes,postgres,redis,sqlite,elasticsearch,mongodb,py,git,githubactions&theme=dark" alt="Tech Stack Icons" />
</p>

---

### GitHub Activity

<p align="center">
  <img src="./profile-summary-card-output/tokyonight/0-profile-details.svg" alt="Profile Details" />
</p>
<p align="center">
  <img src="./profile-summary-card-output/tokyonight/1-repos-per-language.svg" width="49%" alt="Repos per Language" />
  <img src="./profile-summary-card-output/tokyonight/2-most-commit-language.svg" width="49%" alt="Most Commit Language" />
</p>
<p align="center">
  <img src="./profile-summary-card-output/tokyonight/3-stats.svg" width="49%" alt="Stats" />
  <img src="./profile-summary-card-output/tokyonight/4-productive-time.svg" width="49%" alt="Productive Time" />
</p>
