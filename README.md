# GitLab Fork Recognition & Repository Analyzer

<!--
Replace this title with the exact product/project name you want recruiters to remember.
Keep the one-line description outcome-oriented and specific.
-->

Analyze public GitLab repositories, compare fork activity, and surface the most active forks through a FastAPI backend and React dashboard.

<!-- Optional badges. Keep them factual; remove anything you do not actively support. -->

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688)
![React](https://img.shields.io/badge/React-Frontend-61DAFB)
![GitLab API](https://img.shields.io/badge/GitLab-REST%20API-FC6D26)
![Status](https://img.shields.io/badge/Status-Active%20Development-brightgreen)

---



<!--## Demo & Screenshots
Add a deployed demo URL when available. Recruiters should be able to try the project quickly.
Examples: Render, Railway, Fly.io, Vercel, Netlify, Azure App Service.


**Live demo:** _Add deployment URL here_-->

**Demo repository input:**

```text
https://gitlab.com/gitlab-org/ci-sample-projects/parent-child-pipelines
```

<!--
Recommended screenshot placeholders:
1. Landing / analyzer input state
2. Analysis results dashboard
3. Fork activity chart
4. API response or Swagger docs
Store screenshots in docs/screenshots/.
-->

| Analyzer Input | Results Dashboard |
| --- | --- |
| ![Analyzer input placeholder](docs/screenshots/analyzer-input.png) | ![Results dashboard placeholder](docs/screenshots/results-dashboard.png) |

| Fork Activity Chart | API Documentation |
| --- | --- |
| ![Fork activity chart placeholder](docs/screenshots/fork-activity-chart.png) | ![API docs placeholder](docs/screenshots/api-docs.png) |

---

## Problem Statement

<!--
Explain the engineering reason this project exists.
Focus on the problem, constraints, and users rather than implementation trivia.
-->

Open-source teams often need to evaluate whether a forked repository is still maintained before reusing, contributing to, or comparing it against the upstream project. GitLab exposes useful repository metadata, but fork activity is spread across API endpoints and is not presented as a compact decision-making view.

This project consolidates repository metadata, branch information, commit counts, fork activity, license information, and activity ranking into a single analysis workflow. The goal is to turn raw GitLab API data into an actionable repository health signal.

---

## Features

<!-- Keep this list short. Lead with user-visible capabilities. -->

- Analyze any public GitLab repository URL.
- Retrieve project metadata, default branch, license, branches, and fork count.
- Inspect a configurable number of forks for activity and license metadata.
- Rank forks by commit activity and identify the most active fork.
- Cache commit-count lookups for repeated branch/project analysis.
- Execute independent GitLab API calls concurrently using a thread pool.
- Expose analysis through a FastAPI endpoint.
- Visualize fork activity in a React dashboard with Chart.js.

---

## Architecture

<!--
Use Mermaid for a readable architecture diagram directly in GitHub.
For larger systems, move diagrams to docs/architecture.md and export PNG/SVG versions.
-->

```mermaid
flowchart LR
    User[User / Recruiter / Developer] --> UI[React + Vite Dashboard]
    UI -->|POST /analyze| API[FastAPI Service]
    API --> Core[Repository Analysis Engine]
    Core --> Cache[In-memory Commit Count Cache]
    Core --> GitLab[GitLab REST API]
    GitLab --> Core
    Core --> API
    API --> UI
    UI --> Charts[Charts + Fork Detail Table]
```

### Major Components

<!--
Describe responsibilities and boundaries. This helps the project feel system-designed.
-->

| Component | Responsibility |
| --- | --- |
| React dashboard | Accepts repository URLs, calls the backend, and renders project/fork metrics. |
| FastAPI service | Provides the HTTP boundary for repository analysis through `/analyze`. |
| Analysis engine | Coordinates project lookup, branch retrieval, fork analysis, ranking, and response shaping. |
| GitLab API client | Encapsulates GitLab REST API calls, request timeouts, pagination, and HTTP session reuse. |
| Commit-count cache | Avoids repeated commit-count calls for unchanged project/branch/activity-marker combinations. |

---

## Tech Stack

<!--
Keep this table clean. Add infrastructure, database, queue, observability, or AI services when used.
-->

| Layer | Technology | Purpose |
| --- | --- | --- |
| Frontend | React, Vite | Interactive repository analysis UI |
| Data Visualization | Chart.js, react-chartjs-2 | Fork commit comparison charts |
| Backend API | FastAPI, Pydantic | REST API and request validation |
| Core Runtime | Python | Repository analysis workflow |
| External API | GitLab REST API v4 | Repository, branch, fork, license, and commit metadata |
| HTTP Client | requests | GitLab API integration with connection pooling |
| Concurrency | ThreadPoolExecutor | Parallel project, branch, and fork analysis |
| Styling | CSS | Dashboard layout and responsive UI |

---

## Technical Highlights

<!--
Use this section to show engineering maturity. Keep every claim tied to real code or planned work.
-->

### Concurrent Analysis

The analysis engine overlaps independent I/O-bound GitLab API calls with `ThreadPoolExecutor`. Project commit counts, branch retrieval, and fork analysis can run in parallel, reducing total latency for repositories with multiple forks.

### API Client Design

GitLab API calls are centralized in `gitlab_api.py`, which keeps request construction, timeout configuration, pagination, and connection reuse outside the business logic. This separation makes the analysis workflow easier to test and extend.

### Commit Count Caching

Commit counts are cached by project ID, branch, and last activity marker. This avoids redundant API calls when a repository or fork has not changed between analysis runs.

### Pagination & Fallback Logic

The commit-count implementation uses GitLab response headers when available and falls back to link/header probing when totals are omitted. This makes the system more resilient across different GitLab API response shapes.

### System Design Decisions

| Decision | Rationale | Tradeoff |
| --- | --- | --- |
| FastAPI backend | Clear API boundary, automatic validation, Swagger docs | Requires separate frontend/backend runtime |
| React dashboard | Recruiter-friendly visual demo and fast feedback loop | Adds frontend build complexity |
| In-memory cache | Simple latency improvement for local/demo usage | Not shared across processes or deployments |
| Thread-based concurrency | Effective for I/O-bound GitLab API calls | Needs rate-limit and timeout handling for production scale |
| Public GitLab support first | Low-friction usage without credential setup | Private repositories require token-based authentication |

---

## Challenges & Learnings

<!--
Recruiters value realistic tradeoffs. Mention what was hard and how you handled it.
-->

- **API variability:** GitLab responses may expose commit totals through different headers or pagination links, so the client includes fallback logic instead of assuming a single response format.
- **Latency management:** Fork analysis requires multiple network calls. Running independent calls concurrently improves responsiveness without changing the API contract.
- **Data quality:** Fork metadata can be incomplete, so the analyzer fetches additional project details when required.
- **Scope control:** The current implementation focuses on public repositories and activity metrics before adding heavier production concerns such as authentication, queues, persistence, and rate-limit orchestration.

---

## Setup Instructions

<!--
Keep setup copy-pasteable. Add exact versions if the project depends on them.
-->

### Prerequisites

- Python 3.10+
- Node.js 20+
- Git

### Backend Installation

```bash
python -m venv .venv
source .venv/bin/activate
pip install fastapi uvicorn pydantic requests
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install fastapi uvicorn pydantic requests
```

Run the API:

```bash
python -m uvicorn app:app --reload
```

The backend will be available at:

```text
http://127.0.0.1:8000
```

FastAPI documentation:

```text
http://127.0.0.1:8000/docs
```

### Frontend Installation

```bash
cd frontend
npm install
npm run dev
```

The frontend will usually be available at:

```text
http://127.0.0.1:5173
```

### Environment Variables

<!--
Add values here when private repository support, rate-limit handling, or deployment config is introduced.
Never commit real tokens.
-->

| Variable | Required | Description |
| --- | --- | --- |
| `VITE_API_BASE_URL` | Optional | Frontend API base URL. Current frontend defaults to `http://127.0.0.1:8000`. |
| `GITLAB_TOKEN` | Future | Personal access token for private repositories or higher rate limits. |

### Docker Setup

<!--
Add Dockerfile and docker-compose.yml when containerization is implemented.
This section is intentionally kept as a professional placeholder.
-->

Docker support is planned for consistent local and deployment environments.

Recommended structure:

```text
Dockerfile
docker-compose.yml
.dockerignore
```

Example target workflow once Docker files are added:

```bash
docker compose up --build
```

---

## API Endpoints

### Analyze Repository

```http
POST /analyze
Content-Type: application/json
```

Request:

```json
{
  "repo_url": "https://gitlab.com/gitlab-org/ci-sample-projects/parent-child-pipelines"
}
```

Response:

```json
{
  "project": {
    "name": "parent-child-pipelines",
    "default_branch": "main",
    "license": "MIT License",
    "total_commits": 120
  },
  "branches": {
    "all": ["main", "develop"],
    "active": "main"
  },
  "forks": {
    "count": 10,
    "analyzed_count": 5,
    "details": [
      {
        "name": "namespace/project",
        "commits": 42,
        "license": "MIT License",
        "last_updated": "2026-01-01T12:00:00.000Z",
        "active": true
      }
    ],
    "most_active": {
      "name": "namespace/project",
      "commits": 42,
      "license": "MIT License",
      "last_updated": "2026-01-01T12:00:00.000Z",
      "active": true
    }
  }
}
```

---

## Future Improvements

<!--
Roadmaps should be credible. Prefer focused, architectural improvements over vague feature lists.
-->

- Add GitLab token support for private repositories and higher API rate limits.
- Persist analysis history in PostgreSQL for trend comparison.
- Move long-running analysis jobs to a background queue.
- Add Redis caching for multi-process deployments.
- Add repository health scoring based on commit recency, contributor activity, and fork divergence.
- Add automated tests for GitLab API edge cases and FastAPI endpoint behavior.
- Add Docker and CI workflows for repeatable deployment.
- Add observability: structured logs, metrics, and request tracing.

---

## Recommended Screenshot Strategy

<!--
Use screenshots to prove the project is real and polished.
Avoid screenshots of only code unless the project is a developer tool.
-->

1. Capture the first screen with a realistic GitLab repository URL entered.
2. Capture a completed analysis showing summary cards, chart, and fork table.
3. Capture FastAPI Swagger docs at `/docs` to show API professionalism.
4. Add one architecture diagram image or Mermaid diagram.
5. Store images under `docs/screenshots/` and keep filenames descriptive.

---

## Recommended Architecture Diagram Format

<!--
Mermaid is ideal for GitHub README files. For portfolio sites, export diagrams as SVG.
-->

Use a simple C4-style container diagram:

- User/browser
- React frontend
- FastAPI backend
- Analysis engine
- GitLab API
- Cache/storage layer

Recommended tools:

- Mermaid for README-native diagrams.
- Excalidraw for polished portfolio diagrams.
- Structurizr or PlantUML for larger system-design documentation.

---

## Recruiter Presentation Tips

<!--
This section can be removed from production README files if you prefer a purely product-focused page.
It is useful while preparing the project for a portfolio.
-->

- Lead with the problem and system design, not the fact that it was an assignment or experiment.
- Include a working demo link and screenshots above the fold.
- Keep setup instructions accurate and tested.
- Add one architecture diagram and one API response example.
- Show tradeoffs: caching, concurrency, pagination, API limits, and deployment constraints.
- Avoid claiming production readiness unless logging, tests, auth, rate limits, CI, and deployment are actually implemented.
- Add a short "Technical Highlights" section to make engineering judgment visible.
- Use issue/PR history, commit messages, and a small roadmap to show product ownership.

---

## Contributing

<!--
Keep this lightweight unless the project has formal contribution rules.
-->

Contributions are welcome. Please open an issue first for larger changes so the scope and design can be discussed before implementation.

Suggested workflow:

```bash
git checkout -b feature/your-feature-name
git commit -m "Add your feature"
git push origin feature/your-feature-name
```

Then open a pull request with:

- A short summary of the change.
- Screenshots for UI changes.
- Test notes or manual verification steps.

---

## License

<!--
Update this section once a LICENSE file is added to the repository.
Recruiters and companies care about clear licensing.
-->

No license file is currently included. Add a `LICENSE` file before distributing or publishing this project for reuse.
