<div align="center">
  <a href="https://gh-insights.vercel.app/">
    <img src="public/images/github-cat-mascot.png" alt="GH Insights cat mascot" width="168">
  </a>
  <h1>GH Insights</h1>
  <p><strong>Public data. Clearer picture.</strong></p>
  <p>Explore the story behind any GitHub developer.<br>Discover projects, technologies, contribution patterns and public collaboration.</p>
  <p>
    <a href="https://gh-insights.vercel.app/"><img src="https://img.shields.io/badge/Explore_GH_Insights-6D3DF5?style=for-the-badge&logo=github&logoColor=white" alt="Explore GH Insights"></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-1677E8?style=for-the-badge" alt="Apache 2.0 license"></a>
  </p>
  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
    <img src="https://img.shields.io/badge/CSS3-663399?style=flat-square&logo=css&logoColor=white" alt="CSS3">
    <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
    <img src="https://img.shields.io/badge/Node.js_20%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js 20 or newer">
    <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel">
  </p>
  <p>
    <img src="https://img.shields.io/badge/GitHub_REST-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub REST API">
    <img src="https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white" alt="GraphQL">
    <img src="https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Optional Google Gemini">
  </p>
  <p><a href="https://gh-insights.vercel.app/">Live application</a> · <a href="#quick-start">Quick start</a> · <a href="#architecture">Architecture</a> · <a href="docs/API_DOCUMENTATION.md">API reference</a> · <a href="#community">Community</a></p>
  <sub>No user sign-in required · No runtime npm dependencies · Independent open-source project</sub>
</div>

---

## Overview

**GH Insights** is a GitHub developer intelligence and personality analyzer built with native web technologies. It transforms public GitHub profile and repository data into interactive reports, side-by-side comparisons and contribution analytics. Optional Google Gemini insights provide contextual interpretations, separate from measured statistics.

Designed around transparent data coverage, explainable indicators and a playful, colorful interface, GH Insights helps you explore a developer's public work rather than reduce their ability to a single number.

<div align="center">

| Analysis modes | Insights report sections | Public API paths | Vercel functions |
| :---: | :---: | :---: | :---: |
| **3** | **6** | **15** | **4** |

</div>

## Three ways to explore

| Insights | V/S | Activity |
| :--- | :--- | :--- |
| Explore a developer's public profile, repositories, language preferences and development patterns. | Compare two public GitHub profiles using consistent, observable metrics. | Explore contribution history, collaboration patterns and repository-level activity. |
| Six report sections, repository filters, coverage and optional AI. | Side-by-side statistics, languages, repositories and activity. | Commits, issues, formal reviews, merged pull requests and date filters. |

Visit the [live application](https://gh-insights.vercel.app/), select a mode and enter a public GitHub username. No account creation or personal access token is required from visitors.

## Features

### Insights — developer intelligence

| Report section | What you can explore |
| --- | --- |
| **Overview** | Profile statistics, language distribution, notable repositories, public events and push recency. |
| **Repositories** | Search and filter collected repositories; explore ownership, stars, forks and portfolio metadata. |
| **Technology** | Primary-language distribution and observed technology evolution signals. |
| **Activity** | Recent public events and their observed date range. |
| **AI Insights** | Optional evidence-based developer summary and gentle roast powered by Gemini. |
| **Methodology** | Collection coverage, calculation formulas, data limitations and detailed repository information. |

Push recency is reported for 30-, 90- and 365-day windows. Repository and event records are deduplicated, and unavailable indicators are distinguished from measured values. See [Insights V2](docs/INSIGHTS_V2.md) for the implementation milestone and outstanding work.

### V/S — profile comparison

Compare two developers across the same available public signals: repositories, stars, forks, technology preferences and recent activity. Optional Gemini comparison perspectives describe observed differences without declaring an overall winner.

### Activity — contribution tracker

| Metric | Meaning |
| --- | --- |
| Total commits | GitHub-attributed commit contributions where available. |
| Issues created | Issues authored by the selected developer, excluding pull requests. |
| Code reviews | Formal pull-request reviews submitted by the developer. |
| Pull requests merged | Pull requests authored by the developer and successfully merged. |

- **Time filters:** All time, current year, last 12 months, last 6 months, last 30 days and custom date range.
- **Visualizations:** Monthly activity, cumulative contribution trends, collaboration distribution and repository breakdown.
- **Highlights:** Most active repository, most active month, average monthly contribution volume and recent collaboration records.

The tracker uses authenticated server-side GraphQL when configured, with REST-based collection as a fallback for applicable failures or when no token is configured. Historical accuracy and coverage vary with the available data.

### Interface and usability

- Original GitHub cat mascot, colorful illustrations and light/dark themes.
- Responsive layouts for phones, tablets and desktop browsers.
- Recent username history stored in the browser (up to six entries), with a clear-history control.
- Printable reports and downloadable SVG language charts.
- No frontend framework or client-side credential configuration.

## Architecture

```mermaid
flowchart TD
    Browser["Browser · HTML / CSS / JavaScript"] --> Router["Native Node.js server or Vercel Functions"]
    Router --> Handlers["Shared API handlers · 15 public routes"]
    Handlers --> Guard["Validation · request limits · bounded cache"]
    Guard --> GitHub["GitHub REST / GraphQL APIs"]
    Guard --> Gemini["Google Gemini API · optional"]
    GitHub --> Analysis["Coverage-aware analysis"]
    Analysis --> Reports["Insights · V/S · Activity"]
    Gemini --> Reports
    Reports --> Browser
```

| Layer | Implementation |
| --- | --- |
| Frontend | Semantic HTML, CSS, vanilla JavaScript modules and SVG charts |
| Local development | Native Node.js HTTP server |
| Production | Four grouped Vercel function entrypoints |
| GitHub integration | REST, Search API and GraphQL |
| Optional intelligence | Google Gemini GenerateContent API |
| Caching and rate limits | Bounded, in-memory, per-process state |
| Persistence | Browser-local recent history and theme preference |
| Runtime npm dependencies | None |

The frontend and API share an origin by default. Both the standalone development server and Vercel use the same route-specific handlers. No database, separate backend host or paid cache is required.

## Quick start

**Requirements:** Node.js 20+ and Git.

```bash
git clone https://github.com/ayushcmd/gh-insights.git
cd gh-insights
npm run dev
```

Open **[http://localhost:3000](http://localhost:3000)**.

There is no runtime package installation or frontend compilation step. `npm start` runs the same native development server.

### Optional environment configuration

Copy the example configuration if you want higher GitHub limits or Gemini analysis:

```bash
cp .env.example .env.local
```

| Variable | Purpose |
| --- | --- |
| `GITHUB_TOKEN` | Optional server-side token for higher GitHub rate limits and GraphQL activity access. Use least-privilege public-data access. |
| `GEMINI_API_KEY` | Optional server-side key for Gemini. |
| `GEMINI_MODEL` | Model ID available to your Gemini project; configure together with the API key. |
| `ALLOWED_ORIGINS` | Optional comma-separated exact origins for a separately hosted frontend. |

Public REST-based analysis works without credentials, subject to rate limits. Gemini is disabled until both its key and model are configured. Keep secrets out of browser code, URLs and Git. See the [environment setup guide](docs/ENVIRONMENT_SETUP.md).

### Quality checks

```bash
npm run check
```

The existing check scripts cover syntax, analysis, API validation and dispatch, Gemini response handling, local HTTP behavior and activity-tracker regressions. Upstream responses are mocked; live provider access and visual rendering require separate verification.

## API reference

All endpoints return JSON. The 15 public paths are grouped into four Vercel functions using rewrites, with shared handlers in `lib/api-routes/`.

<details>
<summary><strong>Health and GitHub endpoints (7)</strong></summary>

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/api/health` | Application health and safe Gemini configuration status |
| GET | `/api/github/profile` | Public profile |
| GET | `/api/github/repositories` | Public repositories and coverage |
| GET | `/api/github/languages` | Primary-language distribution |
| GET | `/api/github/activity` | Recent public events |
| GET / POST | `/api/github/activity-tracker` | Contribution analytics |
| GET / POST | `/api/github/activity-summary` | Activity tracker alias |

</details>

<details>
<summary><strong>Insights endpoints (5)</strong></summary>

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/insights/analyze` | Developer report |
| POST | `/api/insights/personality` | Explainable activity pattern labels |
| POST | `/api/insights/score` | Derived indicator and formula |
| POST | `/api/insights/deep` | Detailed repository report |
| POST | `/api/insights/compare` | Two-profile comparison |

</details>

<details>
<summary><strong>Optional AI endpoints (3)</strong></summary>

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/api/ai/summary` | Structured developer summary |
| POST | `/api/ai/roast` | Gentle, evidence-based roast |
| POST | `/api/ai/verdict` | Neutral comparison perspective |

</details>

Example request to a locally running server:

```bash
curl -X POST http://localhost:3000/api/insights/analyze \
  -H "Content-Type: application/json" \
  -d '{"username":"octocat"}'
```

See [API documentation](docs/API_DOCUMENTATION.md) for complete request formats, time filters, response schemas, error codes and coverage details.

## Deployment

<a href="https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fayushcmd%2Fgh-insights"><img src="https://img.shields.io/badge/Deploy_to_Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Deploy to Vercel"></a>

Import the repository into Vercel, keep the project root at the repository root, and use the supported Node.js runtime. No framework preset or custom build command is required. Configure optional environment variables in Vercel settings and redeploy after changing them.

The [deployment guide](docs/DEPLOYMENT_GUIDE.md) explains the grouped functions, origin configuration and post-deployment verification. The `/api/health` endpoint reports configuration status, not provider quota or key validity.

## Repository structure

```text
gh-insights/
├── .github/           Community guidelines and issue templates
├── api/               Four Vercel function entrypoints
├── docs/              API, setup, deployment, Insights and SEO guides
├── lib/
│   ├── api-routes/    Shared endpoint handlers
│   ├── analysis.js    Report metrics and derived indicators
│   ├── github.js      GitHub data collection
│   ├── gemini.js      Optional AI integration
│   └── ...            Validation, caching and security
├── public/
│   ├── css/           Themes and responsive styles
│   ├── images/        Original mascot and app icons
│   ├── js/            Browser modules and SVG charts
│   └── index.html     Application entry point
├── scripts/           Regression checks
├── server/            Native Node.js development server
├── vercel.json        Rewrites and deployment configuration
├── package.json       Node.js scripts and runtime requirement
├── LICENSE            Apache License 2.0
└── NOTICE             Attribution and historical license notices
```

## Data transparency and privacy

GH Insights analyzes public GitHub information, not private repository contents. GitHub may expose anonymous restricted-contribution totals when a profile enables them; these are reported separately where available.

- Repository collection is bounded to 1,000 repositories; recent public event collection is bounded to 300 events. Coverage and observed dates matter.
- Primary-language distribution counts repository language labels, not lines of code, expertise or quality.
- Activity metrics rely on GitHub's available records, API limitations and selected dates. REST fallback cannot guarantee complete historical coverage.
- Application scores and pattern labels are derived signals, not official GitHub ratings or hiring recommendations.
- Gemini is optional. If requested, bounded public profile and repository metadata is sent to the configured provider. AI interpretations may be inaccurate and are distinct from measured statistics.
- The app stores recent usernames and theme choices in browser local storage. Server caching and rate limiting are per-instance, not a permanent shared profile database.

For implementation safeguards and known limitations, see [Security](SECURITY.md) and the [API reference](docs/API_DOCUMENTATION.md).

## Documentation

| Guide | Description |
| --- | --- |
| [API documentation](docs/API_DOCUMENTATION.md) | Endpoints, schemas and data coverage |
| [Environment setup](docs/ENVIRONMENT_SETUP.md) | Optional credentials and diagnostics |
| [Deployment guide](docs/DEPLOYMENT_GUIDE.md) | Vercel and local deployment |
| [Insights V2](docs/INSIGHTS_V2.md) | Report architecture and outstanding improvements |
| [SEO](docs/SEO.md) | Metadata, sitemap and search discoverability |

## Community

Contributions to data accuracy, accessibility, performance, documentation and usability are welcome.

| Resource | Link |
| --- | --- |
| Contribution guidelines | [CONTRIBUTING](.github/CONTRIBUTING.md) |
| Community standards | [Code of Conduct](.github/CODE_OF_CONDUCT.md) |
| Accessibility | [Accessibility guide](.github/ACCESSIBILITY.md) |
| Support and troubleshooting | [Support](.github/SUPPORT.md) |
| Security and private vulnerability reporting guidance | [Security notes](SECURITY.md) |
| Bug reports, data issues and feature requests | [Issue chooser](https://github.com/ayushcmd/gh-insights/issues/new/choose) |

## License

Original contributions controlled by the copyright holder are offered under the [Apache License, Version 2.0](LICENSE) for new distributions. Earlier [MIT license grants](LICENSES/MIT-previous.txt) remain valid. See [NOTICE](NOTICE) for attribution and historical licensing information.

GH Insights is an independent project, not affiliated with or endorsed by GitHub or Google.

---

<div align="center">
  <img src="public/images/icon-192.png" alt="" width="48">
  <p><strong>A developer's work tells a story.</strong></p>
  <p>Maintained by <a href="https://github.com/ayushcmd">Ayush Raj</a> · <a href="https://gh-insights.vercel.app/">Explore GH Insights</a> · <a href="https://github.com/ayushcmd/gh-insights">Star the repository</a></p>
</div>
