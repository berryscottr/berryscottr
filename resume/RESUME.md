# SCOTT FOXLEY-BERRY

**Backend & Platform Engineer**

Atlanta, Georgia 30317 • [berryscottr@gmail.com](mailto:berryscottr@gmail.com) • [berryscottr.github.io/berryscottr](https://berryscottr.github.io/berryscottr/) • [linkedin.com/in/scott-foxley-berry-44685694/](https://www.linkedin.com/in/scott-foxley-berry-44685694/)

## Summary

Backend and platform engineer with 8 years of experience building and operating production systems. Design Go services and automation on Kubernetes and GKE at The Home Depot for a platform serving more than 4,000 internal services and over 2 billion requests a day, and lead incident response for it. Own work end to end, from requirements through deployment, observability, and operational support, and apply a data-science background (M.S., Indiana University) to reliability and analysis problems.

## Technical Skills

**Languages:** Go, Python, SQL, Bash; also Rust, Scala

**Backend:** REST APIs, OpenAPI, PostgreSQL, GraphQL clients, server-rendered web (htmx), distributed systems

**Platform & Cloud:** Kubernetes, GKE, Docker, Terraform, Ansible, AWS, Linux, Railway

**Reliability & CI/CD:** GitHub Actions, Prometheus, Grafana, incident response and root-cause analysis, automated testing, release automation

**Data:** BigQuery, Kafka, Elasticsearch, MongoDB, Spark, ETL pipelines, Polars, NumPy, Numba, statsmodels, NLP, machine learning

## Professional Experience

### The Home Depot — Systems Engineer II | Dec 2020 – Present

*Atlanta, Georgia*

- Design and build backend services, APIs, and operational tooling in Go and Python for a Kubernetes/GKE platform serving more than 4,000 internal services and over 2 billion requests a day
- Lead incident response, root-cause analysis, and long-term remediation for critical production issues and service disruptions
- Own CI/CD pipelines in GitHub Actions that automate testing, validation, and deployment across Go and Python projects
- Build observability with Prometheus, Grafana, and custom telemetry to speed up debugging and improve service reliability
- Turn requirements from infrastructure, security, and application teams into scalable self-service tooling

**Selected projects**

- **Watchdog:** architected, and continue to lead, a production Go service that makes traffic-advertisement and health-validation decisions for thousands of services. Rule-based and anomaly-detection health evaluation determines service readiness and traffic eligibility. Exposes REST/JSON APIs with OpenAPI specifications, automated API documentation, and Prometheus metrics
- **Bifrost Bot:** designed and maintain a Go Slack application on GKE that automates infrastructure promotions, service health reporting, documentation discovery, and customer escalations, integrating multiple internal systems
- **Infrastructure validation:** created a centralized smoke-testing platform (Go, Python, GitHub Actions) that validates infrastructure health and deployment readiness, with automated certificate-expiration detection, service validation, and documentation quality checks
- **Proxy migration data platform:** led an ETL and migration platform for moving customer services to a new proxy architecture. Python and BigQuery workflows apply NLP and machine-learning classification to identify ownership and migration requirements, reducing manual triage and speeding adoption

### Featurespace — Implementation Engineer | Jul 2019 – Dec 2020

*Atlanta, Georgia*

- Deployed and supported financial fraud-detection platforms on AWS-hosted Linux infrastructure
- Operated Kafka, Elasticsearch, MongoDB, and Zookeeper for large-scale event processing and analytics workloads
- Automated deployment, configuration management, and operational support in Python and Bash
- Supported customers through system integrations, data migrations, and production deployments

### Noble Systems Corporation — Implementation Engineer | May 2018 – Jul 2019

*Atlanta, Georgia*

- Installed, configured, and supported enterprise software platforms across Linux and Windows environments
- Administered PostgreSQL databases, including configuration management, operational reporting, and customer data
- Wrote Python and Bash automation for deployment and operations, and delivered technical training to customers

## Projects

### Parkinson's Risk Factor Map — free US map of solvents linked to Parkinson's | 2026 – Present

*Python, JavaScript, MapLibre GL, GitHub Actions* · Live: [berryscottr.github.io/parkinsons-risk-factors](https://berryscottr.github.io/parkinsons-risk-factors/)

- Built an open-source Python pipeline that turns four EPA datasets and cleanup records from 22 states (CSV exports, ArcGIS services, site PDFs) into about 18,400 dated places on a static map, designed for older and colorblind readers, with no trackers and 97 tests gating each deploy
- Rank each search by population across all 84,778 US census tracts and flag spatial clusters with local Moran's I under a false-discovery-rate cutoff; the copy reports associations, never personal risk

### Magic 8-Ball — live web app for APA pool league teams | 2022 – Present

*Go, PostgreSQL, htmx, Docker, GitHub Actions, Railway* · Live demo: [magic-8ball.up.railway.app/demo](https://magic-8ball.up.railway.app/demo)

- Built and run a production web app, in private beta with real league teams, for attendance, legal-lineup checks, and match-night tools. Rosters, skill levels, and schedules sync from the APA's GraphQL API every 15 minutes
- Hardened it for the public internet (APA sign-in without storing passwords, hashed session tokens, strict CSP, same-origin writes, rate limits, parameterized SQL) and made CI the deploy gate: staticcheck, race tests on Postgres with a coverage floor, govulncheck, and headless-Chrome smoke tests
- Moved it from a Go Discord bot with Python helpers to an all-Go web app in a ~29 MB distroless image, with parity tests against the original outputs and 21 architecture decision records

### Shelved — daily word puzzle for BookTok readers | 2026 – Present

*Go, PostgreSQL, JavaScript, Claude Code, Docker, Railway* · Live: [shelved.up.railway.app](https://shelved.up.railway.app)

- Launched and run a free daily puzzle game with no player accounts or trackers. A Claude Code skill drafts 30-day puzzle batches, CI validates each one, and rejecting a day on the dev site reschedules the rest
- Gated every deploy on CI (race tests on Postgres, coverage floor, govulncheck, browser smoke tests), with a strict CSP and 20 decision records

### Pairs Engine — statistical-arbitrage research platform | 2026 – Present

*Python, Polars, NumPy, Numba, statsmodels, Parquet, Astro* · Results: [berryscottr.github.io/berryscottr/quant](https://berryscottr.github.io/berryscottr/quant/)

- Scan 1,000 to 3,000 US stocks each week for cointegrated pairs using vectorized Engle-Granger and ADF tests, verified against statsmodels, on resumable, validated minute-bar data ingestion
- Built a walk-forward minute-bar backtester with no look-ahead, logged all 4,699 configurations tried for Deflated Sharpe and overfitting checks, and read a one-shot holdout against pre-registered bands (140+ tests)

## Education

### Indiana University — Master of Science in Data Science | 2022

Machine learning and cybersecurity concentration; GPA 3.63. Research project on detecting crime rationalizations in online discussions using NLP and classification models.

### Georgia Institute of Technology — Bachelor of Science in Industrial Engineering | 2018

Quality and statistics concentration. Senior design project with TUG Technologies, an integer-programming optimizer for assembly lines, won Overall Best Project.

## Activities & Volunteering

Competitive swimmer · Billiards team captain · Former swim coach and referee · Math tutor · Trees Atlanta volunteer · Special Olympics fundraiser
