<p align="center">
  <img src="./header.svg" alt="Alejandro López Header" />
</p>

<p align="center">
  Semi-Senior backend and full-stack engineer (UTC-5, Remote).<br/>
  I debug state issues in distributed B2B services, optimize cloud workloads, and build CLI workflows for AI-assisted development.
</p>

<p align="center">
  Open to remote Backend or Full-Stack roles and technical consulting on APIs, cloud integrations, and AI automation.
</p>

<p align="center">
  <a href="https://linkedin.com/in/alejandro-lopez-llano">
    <img src="https://img.shields.io/badge/LinkedIn-Alejandro_López-7aa2f7?style=for-the-badge&logo=linkedin&logoColor=1a1b27" alt="LinkedIn" />
  </a>
  <a href="mailto:devlopezllano@gmail.com">
    <img src="https://img.shields.io/badge/Email-devlopezllano@gmail.com-bb9af7?style=for-the-badge&logo=gmail&logoColor=1a1b27" alt="Email" />
  </a>
</p>

---

### Production Experience

I have worked on multi-service B2B platforms deployed across Latin America and the US, focusing on backend reliability and cloud performance:

- **Production debugging:** I traced state bugs introduced during monolith-to-microservices migrations (including in-memory .NET caches breaking across Kubernetes pods during long user flows), alongside client-side timer drift and third-party API failures.
- **Cloud performance and FinOps:** I tuned Azure Data Factory ETL pipelines and backend workloads to cut execution time and lower monthly cloud spend.

---

### Currently Building

Both projects live in private repositories while I prepare them for public release:

#### SharedShopping
A household shopping, expense-splitting, and price-history app structured with Clean Architecture.
- I modeled the relational database in DBML (41 tables, 76 foreign keys) using strict decimal precision for money, multi-user expense redistribution, and immutable JSONB invoice snapshots.
- For offline-first sync, the app pairs PostgreSQL (Neon) as the primary store and Redis for distributed caching with local SQLite on the client so it works without a connection.
- Changes follow a task-scoped Gitflow (`feat/*` -> `branch-dev` -> `main`) with written DTO contracts before implementation and Mermaid diagrams updated from code diffs.

#### Multi-Agent Engineering & Governance CLI
A local CLI setup built around Claude Code and Gemini CLI to keep specs aligned with code and control token spend.
- A local LiteLLM proxy routes requests by task complexity (heavy models for code review and quality gates, standard models for implementation, fast models for AST scans and Git tasks) with automatic fallback across providers.
- Python hooks and CLI scripts truncate noisy tool outputs (`output-guard`), flag documentation drift (`check-doc-drift`), compact finished tasks while preserving architectural decisions, and log token cost per task.
- Code navigation combines Tree-sitter AST graphs (`graphify`) for repository structure with LSP semantic resolution (`Serena MCP`) for refactors across multiple files.
- Each task runs in a fresh context session with prompt ordering structured for prompt caching, human review on every pull request (no auto-merge), and product notes/ADRs kept separate in an external Obsidian vault.

---

### Tech Stack

| Area | Core & Working Technologies |
| :--- | :--- |
| **Backend & APIs** | Node.js, NestJS, Go, C# / .NET Core, Clean Architecture, REST / DTO Contracts, GraphQL |
| **Frontend & Mobile** | React, React Native, Angular 18, TypeScript, RxJS, Tailwind CSS |
| **Data & Caching** | PostgreSQL (Neon), Redis, SQLite, Elasticsearch, SQL Server, MongoDB |
| **Cloud & Observability** | AWS (Cognito, S3, Parameter Store, Bedrock), GCP, Microsoft Azure (DevOps, Entra ID, Data Factory, Blob Storage), Docker, Kubernetes, Datadog, Sentry |
| **AI Tooling & DevOps** | Claude Code, Gemini CLI, LiteLLM Proxy, MCP (Serena, Tree-sitter / Graphify), Python Hooks, GitHub Copilot, GitHub Actions |

---

### GitHub Activity

<p align="center">
  <img src="./profile-summary-card-output/tokyonight/0-profile-details.svg" alt="Alejandro López GitHub Profile Details" />
</p>

<p align="center">
  Interested in collaborating or discussing backend architecture, cloud optimization, or AI developer tooling? Reach out via <a href="mailto:devlopezllano@gmail.com">email</a> or <a href="https://linkedin.com/in/alejandro-lopez-llano">LinkedIn</a>.
</p>
