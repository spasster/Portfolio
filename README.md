<div align="center">

<img src="assets/banner-en.svg" alt="Danila Nelin — Junior DevOps / SRE Engineer" width="100%">

<a href="./Nelin-Danila-DevOps-CV-EN.pdf"><img src="https://img.shields.io/badge/CV-English-2ea44f?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="CV in English (PDF)"></a>
<a href="./Nelin-Danila-DevOps-CV.pdf"><img src="https://img.shields.io/badge/%D0%A0%D0%B5%D0%B7%D1%8E%D0%BC%D0%B5-Russian-2ea44f?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="CV in Russian (PDF)"></a>
<a href="https://t.me/spaster"><img src="https://img.shields.io/badge/Telegram-@spaster-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"></a>
<a href="mailto:nelindanila7@gmail.com"><img src="https://img.shields.io/badge/Email-nelindanila7@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>

Moscow, hybrid or remote · English B2

</div>

## About

I deploy services to production and run them myself: releases, alerts, dashboards, backups. My production runs on Docker Compose. SolMeme has been live for about a year, SolPump is in beta with monitoring. I was the tech lead of a 4-person team that built an observability and self-healing study setup on Kubernetes. I am looking for an internship or a junior DevOps / SRE role.

I write the code too: fullstack with Vue 3, NestJS, TypeScript and Python. I built SolMeme, SolPump and PolyX end to end: website, backend, bots, deploys.

| ~1 year | 14 / 6 | 2nd place | Finalist |
|:---:|:---:|:---:|:---:|
| SolMeme in production, server and deploys on me | alert rules / dashboards in SolPump | "Telecom of the Future 2026", MTS case, tech lead | PROD 2026 |

## Stack

<img src="https://skillicons.dev/icons?i=linux,docker,githubactions,nginx,ansible,kubernetes,prometheus,grafana,sentry,py,ts,go,postgres,mongodb,redis&perline=15" alt="Linux, Docker, GitHub Actions, Nginx, Ansible, Kubernetes, Prometheus, Grafana, Sentry, Python, TypeScript, Go, PostgreSQL, MongoDB, Redis">

| Area | Tools |
|---|---|
| **CI/CD and servers** | GitHub Actions, Docker Compose, Nginx, systemd, Ansible, Linux |
| **Observability** | Prometheus, Alertmanager, Grafana, Loki, Alloy, Tempo, Blackbox, Sentry |
| **Kubernetes** | k3s (k3d), Helm, Istio, Chaos Mesh (study setup) |
| **Load and tests** | k6, pytest, Jest |
| **Languages** | TypeScript, Python (confident); Go (basic) |
| **Data** | PostgreSQL, MongoDB, Redis, ClickHouse |

## Projects

### SolMeme and SolPump

[sol-meme.com](https://sol-meme.com) · [solpump.gg](https://solpump.gg) (beta) · built from scratch, solo, about a year in production

Anyone can launch a Solana token in a couple of minutes: upload an image, confirm in the wallet, get a token, a trading pool and a referral link. SolPump grew out of it: short-term bets on whether a meme token's price goes up or down.

- **One-year result:** users created 619 tokens and 459 pools. The service earned 321 SOL in token-burn fees.
- **Operations:** I run the services alone: server, Nginx, Docker, deploys, monitoring, backups.
- **CI/CD:** GitHub Actions lints, runs tests, builds images and deploys over SSH, only from `main` and only when all checks pass. Daily database backup, 7 copies kept.
- **SolPump monitoring:** 14 alert rules and 6 dashboards covering business metrics, HTTP, backend, host, containers and Prometheus itself. Job queues export metrics. Errors go to Sentry, logs to Loki.
- **Alerts:** fire when any withdrawal fails, the price stops updating or the fee balance goes negative.

`Docker Compose` `Nginx` `GitHub Actions` `Prometheus` `Grafana` `Loki` `Sentry` `NestJS` `MongoDB` `PostgreSQL` `Redis`

### MTC SRE

[github.com/spasster/MTC-SRE](https://github.com/spasster/MTC-SRE) · "Telecom of the Future 2026" hackathon, MTS case #2, **2nd place** · team of 4, I was the tech lead · study stand, not production

A demo shop: the checkout request stores the cart in Redis and calls a payment service. The platform detects slow requests and 5xx errors, links the metric, trace and log, and returns the service to normal without taking risky actions blindly.

- **My part:** architecture, SLOs, self-healing thresholds and limits, technical review.
- **SLO:** at least 99.5% successful requests, p95 under 300 ms, Redis and payment service alive per Blackbox probes. Separate error-budget burn rules.
- **Self-healing:** automatic after a dry run: remove a pod that is at least 3x slower than the rest, scale checkout from 2 to 5 replicas when all pods are CPU-bound. Release rollback and Redis restart only via a Telegram button. At most 2 actions per incident.
- **Numbers:** 12 Prometheus rules, 5 Grafana dashboards, 7 runbooks, 276 pytest tests, 6 chaos scenarios, full e2e run on clean Ubuntu.

`k3s` `Helm` `Istio mTLS` `Chaos Mesh` `Prometheus` `Alertmanager` `Grafana` `Loki` `Tempo` `Blackbox` `Ansible` `k6` `Python`

### Lotty

[github.com/spasster/lotty-ab-platform](https://github.com/spasster/lotty-ab-platform) · A/B testing platform, PROD 2026 finals · backend and infrastructure, solo

An internal service for product teams: roll features out to a share of users, compare variants, view reports and stop an experiment automatically when a key metric drops.

- **Infrastructure and observability:** Docker Compose, 15 Prometheus metrics, 5 Grafana dashboards, structured logs, C4 diagrams and a runbook.
- **CI:** lint, tests with coverage, build, e2e against real MongoDB, Redis and ClickHouse, image builds, smoke check after compose up.
- **Load:** k6, 50 users, 30 seconds, target under 1% errors and p95 under 2 s. A quick post-deploy test covers health, ready, login, decide and events.

`NestJS` `MongoDB` `ClickHouse` `Redis` `Docker Compose` `Prometheus` `Grafana` `k6` `Jest`

### PolyX

[@polyxcopy_bot](https://t.me/polyxcopy_bot) · Polymarket copy-trading · in production since May 2026 · I am the developer, a partner owns the product

- Website, bot, background workers, wallets, deposits and server setup.
- The bot and API run as systemd services, the website runs in Docker via Compose.

`Python` `aiogram` `Nuxt 4` `PostgreSQL` `systemd` `Docker`

## Contests and hackathons

| Event | Result |
|---|---|
| **"Telecom of the Future 2026"** | 2nd place, MTS case #2 "SRE observability platform". Project MTC SRE, tech lead |
| **PROD 2026** | Finalist. Individual stage 65/100. The final case was Lotty |
| **Technostrelka 2025** | 1st place, Neymark case: a platform for student dormitories |
| **Hackathons in Ryazan** | 2nd and 3rd place |
| **IT-Quantum** | Telegram bots, computer vision, an Android app for transit payments |

---

<div align="center">

**[CV in English (PDF)](./Nelin-Danila-DevOps-CV-EN.pdf)** · [CV in Russian (PDF)](./Nelin-Danila-DevOps-CV.pdf) · [Telegram](https://t.me/spaster) · [nelindanila7@gmail.com](mailto:nelindanila7@gmail.com)

</div>
