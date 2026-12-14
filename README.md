<a href="https://berryscottr.github.io/berryscottr/">
  <img src="docs/assets/banner.png" alt="Scott Foxley-Berry: Backend & Data Engineer, Atlanta GA" width="100%">
</a>

<p align="center">
  <a href="https://berryscottr.github.io/berryscottr/"><img src="https://img.shields.io/badge/Portfolio-berryscottr.github.io-0ea5e9?style=for-the-badge&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="resume/RESUME.pdf"><img src="https://img.shields.io/badge/Resume-PDF-10b981?style=for-the-badge&logo=readdotcv&logoColor=white" alt="Resume"></a>
  <a href="https://www.linkedin.com/in/scott-foxley-berry-44685694/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:berryscottr@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20hello-f59e0b?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<p align="center"><i>Hello there.</i> I'm a backend engineer with a focus on data integrity and reliable processes.</p>

|  |  |  |  |
|:---:|:---:|:---:|:---:|
| **8 years**<br><sub>backend, data & platform engineering</sub> | **2B+ requests/day**<br><sub>across 4,000+ services at The Home Depot</sub> | **M.S. Data Science**<br><sub>Indiana University · ML & cybersecurity</sub> | **B.S. Industrial Eng.**<br><sub>Georgia Tech · best senior design project</sub> |

---

## 🚀 Featured work

Each of these four projects has something you can open right now. The Parkinson's map is a public repo; the other three are private.

### 🗺️ Parkinson's Risk Factor Map: a free US map of solvents linked to Parkinson's

<a href="https://berryscottr.github.io/parkinsons-risk-factors/"><img src="docs/assets/parkinsons-map.png" alt="Parkinson's Risk Factor Map: desktop and phone views of the live map" width="100%"></a>

<p>
  <a href="https://berryscottr.github.io/parkinsons-risk-factors/"><img src="https://img.shields.io/badge/▶%20Search%20an%20address-live%20map-cf6b30?style=flat-square" alt="Live map"></a>
  <a href="https://github.com/berryscottr/parkinsons-risk-factors"><img src="https://img.shields.io/badge/Source-public%20repo-181717?style=flat-square&logo=github&logoColor=white" alt="Source"></a>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/JavaScript%20(no%20framework)-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JavaScript">
  <img src="https://img.shields.io/badge/MapLibre%20GL-396CB2?style=flat-square&logo=maplibre&logoColor=white" alt="MapLibre GL">
  <img src="https://img.shields.io/badge/GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white" alt="GitHub Pages">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

Two dry-cleaning and degreasing solvents, TCE and PCE, are linked to Parkinson's disease in large studies. This map gathers their documented sources from EPA and state records in one place. Search any US address, now or with the years you lived there, to see what the records show nearby, a plain-language concern level, and what you can do next. It's free and saves nothing you type. Live since December 4, 2026.

- **A pipeline over messy public records:** Python reads four EPA datasets (the Toxics Release Inventory back to 1987, Superfund decision documents, AirToxScreen air estimates and drinking-water violations) plus cleanup records from 22 states, which arrive as CSV exports, ArcGIS services and even site PDFs. The output is about 18,400 mapped places with the years each was active, and each state's records keep that state's own wording.
- **Scored against the whole country:** every search gets a concern level ranked by population across all 84,778 census tracts, so most places read "no" or "low". Local Moran's I (999 permutations, with a false-discovery-rate cutoff) shows whether a whole area scores high or just one tract. The page calls these associations and never estimates anyone's personal risk.
- **Written for older readers:** short cards with the detail folded away, address suggestions as you type, and a share button that sends a relative only the town, level and score. Colors use one orange scale with the level's word always shown, checked for color-vision deficiency in both light and dark themes.
- **Static and private:** it runs on GitHub Pages with no backend, cookies or trackers, under a strict CSP. CI runs ruff, pytest and Node tests (97 in all) on every pull request before anything deploys.

### 🎱 Magic 8-Ball: match-night app for APA pool league teams

<a href="https://magic-8ball.up.railway.app/demo"><img src="docs/assets/m8b.png" alt="Magic 8-Ball: desktop and phone views of the live demo" width="100%"></a>

<p>
  <a href="https://magic-8ball.up.railway.app/demo"><img src="https://img.shields.io/badge/▶%20Try%20the%20live%20demo-magic--8ball.up.railway.app-22c55e?style=flat-square" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/htmx-3366CC?style=flat-square&logo=htmx&logoColor=white" alt="htmx">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white" alt="Railway">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

Captains share one link per team. Players tap their name once, answer In, Late, or Out, and see a legal lineup form as answers arrive. One answer covers every team a player has that night. Captains sign in with their APA account to get the full board, opponent rosters, and match-night strategy tools. Rosters, skill levels, and schedules sync from the APA every 15 minutes.

- **Production service, owned end to end:** a single Go binary that runs the web app, the background APA sync, and the demo, backed by Postgres with embedded migrations. It deploys to Railway with separate dev and production environments.
- **Built to be safe on the public internet:** captains sign in with APA credentials, but passwords are never stored. Session tokens are kept only as hashes. The app uses a strict CSP with no inline script, same-origin checks on every write, per-IP rate limits, and parameterized SQL only.
- **CI is the deploy gate:** gofmt, vet, staticcheck, race-enabled tests against a real Postgres with a coverage floor, govulncheck, a Docker build, and a headless-Chrome smoke test. Railway deploys only after CI passes, and CI also enforces the branching policy.
- **Grown from a Discord bot:** it started in 2022 as a Go Discord bot that leaned on Python for the APA login and the skill math. Now it's a web app with no Python left. The original formulas were ported to Go and parity-tested against the old outputs, and the image shrank from Python + Chromium to a ~29 MB distroless binary. 21 architecture decision records document why things are the way they are.

### 📚 Shelved: a daily word puzzle for BookTok readers

<a href="https://shelved.up.railway.app"><img src="docs/assets/shelved.png" alt="Shelved: desktop and phone views of the live game" width="100%"></a>

<p>
  <a href="https://shelved.up.railway.app"><img src="https://img.shields.io/badge/▶%20Play%20today's%20puzzle-shelved.up.railway.app-e0a458?style=flat-square" alt="Play Shelved"></a>
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/JavaScript%20(no%20framework)-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="Vanilla JavaScript">
  <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white" alt="Railway">
</p>

A free daily puzzle: sixteen tiles, usually character names, hide four groups of four that only readers can sort. One puzzle a day, the same for everyone, new at midnight Eastern. No accounts; you share your result as an emoji shelf. Live since November 10, 2026.

- **AI content pipeline with a human editor:** a Claude Code skill writes puzzles in 30-day batches that follow what's trending on BookTok. A validator checks every batch in CI, I fact-check on a dev site, and rejecting a puzzle slides the later days up automatically.
- **Small and fast on purpose:** one Go binary serves the game, the play API, and a dev-only admin on Postgres. The browser side is plain ES modules with no framework, no build step, and no web fonts. Hosting settings live in code.
- **Private by design:** no player accounts, cookies, or trackers. Streaks stay on the device, and the server keeps only a random device ID and the result. A strict CSP allows no inline code, and tests prove the admin never exists in production.
- **Same release discipline as my day job:** CI enforces the branch policy and runs staticcheck, race tests against Postgres with a coverage floor, game-logic tests, govulncheck, a Docker build, and a headless-Chrome smoke test before anything deploys. 20 decision records explain the design.

### 📈 Pairs Engine: market-neutral statistical-arbitrage research platform

<a href="https://berryscottr.github.io/berryscottr/quant/"><img src="docs/assets/quant.png" alt="Pairs Engine: interactive research results site" width="100%"></a>

<p>
  <a href="https://berryscottr.github.io/berryscottr/quant/"><img src="https://img.shields.io/badge/▶%20Explore%20the%20results-interactive%20site-3b82f6?style=flat-square" alt="Results site"></a>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white" alt="Polars">
  <img src="https://img.shields.io/badge/NumPy%20%2B%20Numba-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy + Numba">
  <img src="https://img.shields.io/badge/statsmodels-4051b5?style=flat-square" alt="statsmodels">
  <img src="https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white" alt="Astro">
</p>

Every week the engine scans 1,000 to 3,000 liquid US stocks for pairs whose prices are cointegrated. It trades their temporary divergences in a minute-bar simulator with realistic costs. The main goal was to avoid fooling myself with a good-looking backtest.

- **Whole-market discovery:** vectorized Engle-Granger and ADF tests, verified against statsmodels, run over the market every week. Data comes from Alpaca (SIP minute bars) and SEC EDGAR, stored in Parquet with resumable, validated ingest.
- **Guarding against overfitting:** a walk-forward design with no look-ahead (fills land on the next bar), a tune / validation / holdout split, and a trial ledger covering all **4,699 configurations** tried. That ledger feeds a Deflated Sharpe ratio and the probability of backtest overfitting (PBO). Parameters were chosen as interior points of profitable plateaus, never as the single best point.
- **A pre-registered holdout:** I set pass bands in advance and read the final year once. The result was an excess Sharpe of 0.16, "weak but positive," and that's the number published here.
- **Reproducible:** results are bit-identical for any worker count, invariant checks run on every result path, every known pitfall has a guard and a test (140+ tests), and every derived artifact carries a provenance fingerprint.

<sub>Simulated research results, not live trading or an offering. The codebase is private; the results site shows aggregates only.</sub>

---

## 🏢 At The Home Depot (Systems Engineer II · 2020 to present)

| Project | What I built |
|---|---|
| **Watchdog** | A Go service that decides which nodes receive live traffic. It runs against aggressive SLOs and has never missed one. |
| **Release automation** | A pipeline that takes dependency updates from detection to production in stages and halts on failure. Critical CVE patches can ship within three days. |
| **Canary testing** | A statistical release gate that tests each build under simulated load, up to three times production traffic, before it can ship. |
| **Change control** | Automated evidence gathering, so each production release enters the required audit process with its supporting data ready. |
| **Change-audit MCP server** | An AI tool, available to the owners of 4,000+ services, that answers who changed what, and when. 2nd place in an internal hackathon. |
| **Bifrost Bot** | A Go Slack app on GKE that automates promotions, health reporting, documentation search, and escalations. |
| **Infra validation** | Smoke tests (Go, Python, GitHub Actions) for deployment readiness, certificate expiry, and documentation quality. |
| **Migration ETL** | Python and BigQuery pipelines that use NLP and ML to classify service ownership for a proxy migration. |

<sub>Earlier: Implementation Engineer at <b>Featurespace</b> (fraud-detection platforms on AWS with Kafka, Elasticsearch, and MongoDB) and at <b>Noble Systems</b> (PostgreSQL, Linux, deployment automation). Full details in the <a href="resume/RESUME.md">resume</a>.</sub>

## 🧰 Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=go,py,rust,scala,bash,postgres,mongodb,elasticsearch,kafka,docker&perline=10" alt="Languages and data stores"><br>
  <img src="https://skillicons.dev/icons?i=kubernetes,gcp,aws,terraform,ansible,githubactions,prometheus,grafana,linux,astro&perline=10" alt="Cloud, infrastructure and observability">
</p>

**Also:** BigQuery · Spark · Hadoop · OpenAPI · htmx · MapLibre GL · GeoJSON · spatial statistics · vanilla ES modules · polars · numba · statsmodels · NLP · ML classification · time-series statistics · integer programming · AI-assisted engineering (agent-ready repos with per-package guides and project skills)

## 🗂️ More projects

| Project | About |
|---|---|
| [apa-rankings](https://github.com/berryscottr/apa-rankings) | Classification models that predict APA match results. This was the seed of Magic 8-Ball. |
| [nfl_ref_sentiment](https://github.com/berryscottr/nfl_ref_sentiment) | Reddit game-thread NLP: how win-probability swings change sentiment toward referees. |
| [palantir](https://github.com/berryscottr/palantir) | A Lord of the Rings chatbot trained on the books. |
| [DataVisualization](https://github.com/berryscottr/DataVisualization/blob/main/spotify.ipynb) | Visual analysis of my Spotify streaming history. |
| [Go-Thats-A-Baseball](https://github.com/berryscottr/Go-Thats-A-Baseball) | Machine learning in Go, aimed at beating Vegas MLB lines. |
| [cfb-rankings-superleague-edition](https://github.com/berryscottr/cfb-rankings-superleague-edition) | "The definitive CFB rankings." |
| [pure-pazaak](https://github.com/berryscottr/pure-pazaak) | The Pazaak card game, written in Rust. |

<p align="center"><sub>Atlanta, GA · swimmer, billiards team captain, Trees Atlanta volunteer</sub></p>
