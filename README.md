# Jaime Pérez Alarcón

I work on Linux infrastructure and DevOps in Madrid. I build and run my own production systems end to end: containers, PostgreSQL, reverse proxy, DNS and TLS, monitoring, backups and recovery. Most recently I was a SOC analyst at DXC Technology.

[LinkedIn](https://www.linkedin.com/in/jaimeperezalarcon) · alarconjaimeperez@gmail.com · Spanish (native), English (C1)

## Production environment

Self-hosted since 2023, now on Ubuntu Server 24.04. It runs Adjudicia, several client websites and a self-hosted photo library, all in Docker behind an Nginx reverse proxy.

- A disk failed in a non-redundant LVM volume. I recovered 1.2 TB (140,147 objects) without losing anything, rebuilt the server and split storage into separate mergerfs pools for data and for backups.
- Backups follow 3-2-1: a full local mirror plus an off-site copy encrypted client-side with restic and rclone. Restores are tested every month, and an alert fires if 48 hours go by without a good backup.
- Off-site replication went from 395 to 28 minutes once I removed per-object listing and directory metadata calls.
- Monitoring with Netdata, Scrutiny (SMART), Uptime Kuma and Healthchecks.io, with push alerts through ntfy.
- Key-only SSH, fail2ban and a host firewall. Services sit behind the reverse proxy rather than on open ports, credentials are rotated, and there is a management path that does not depend on the VPN.
- A runbook covers every service, past incidents with their root cause, and six recovery scenarios.

## Adjudicia

[adjudicia.es](https://adjudicia.es) is a public procurement data platform. I am its sole technical owner; the code is private.

- FastAPI and PostgreSQL with pgvector in Docker, a Next.js frontend, Nginx, and Cloudflare in front with TLS Full (strict).
- Ingestion of the CODICE/ATOM feeds from Spain's national procurement platform and the regional ones: more than 5 million tenders and awards.
- REST API, Word add-in, connectors for Claude, ChatGPT, Copilot and Cursor, Slack and Teams alerts, authenticated email (SPF, DKIM, DMARC) and Stripe billing with webhooks.
- AI processing built around cost: rule-based classification first, batches on cheap models, and LLM analysis only when a customer asks for it.
- I also publish a public [Apify Actor](https://apify.com/datospublicos/licitaciones-publicas-espana) that extracts and filters tenders from the national feed.

## Lab

[alarc-lab](https://github.com/JAAIMEPEREZ/alarc-lab) deploys one app on k3s in three ways: plain manifests, my own Helm chart through a Jenkins pipeline, and Terraform. The host is configured with Ansible.

- Jenkins runs inside the cluster and builds on ephemeral agent pods whose ServiceAccount can only touch one namespace.
- The chart rolls the pods when its config changes (checksum annotation). Upgrade and rollback are tested, and the pipeline deploys with `--rollback-on-failure`.
- Terraform, with the Kubernetes and Helm providers, owns a namespace with Pod Security Admission labels, a ResourceQuota and the Helm release. A manual change shows up as drift on the next plan.
- The Ansible role passes `--check --diff` and reports `changed=0` on a second run.

## Security operations

SOC analyst at DXC Technology, October 2025 to January 2026.

- Triaged and escalated several hundred alerts a day for enterprise clients, each one documented through to closure.
- Investigated indicators of compromise across endpoint, network and authentication logs.
- Worked in Microsoft Sentinel, Splunk, IBM QRadar and OpenText ArcSight.

## Tools

| Area | Tools |
|---|---|
| Systems | Linux (Ubuntu Server), Bash, systemd, LVM, mergerfs, SSH |
| Containers and delivery | Docker, Docker Compose, Kubernetes (k3s), Helm, Jenkins, Ansible, Terraform, Git |
| Web and data | Nginx, Cloudflare, DNS, TLS, PostgreSQL (pgvector), MySQL, Python, FastAPI |
| Reliability | Netdata, Scrutiny, Uptime Kuma, Healthchecks.io, ntfy, restic, rclone |
| Security | Microsoft Sentinel, Splunk, IBM QRadar, OpenText ArcSight, fail2ban, SPF/DKIM/DMARC |

## Certifications

- IBM RAG and Agentic AI Professional Certificate, 2026 ([verify](https://coursera.org/verify/professional-cert/DNH6LNS4F7MM))
- Cambridge English C1 Advanced, 2023
