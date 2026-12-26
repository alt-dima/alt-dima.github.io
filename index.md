---
layout: default
title: Senior DevOps & Cloud Engineer
description: Senior DevOps Engineer with 20+ years of experience in Kubernetes, AWS/GCP, Service Mesh, and HashiCorp tools. Infrastructure as Code (IaC)
keywords: DevOps Engineer, Kubernetes Expert, Cloud Infrastructure, Terraform, IaC, OpenTofu, SRE, Site Reliability Engineering, CI/CD, Go Developer, Platform Engineering, Multilingual SEO
author: Dima Altukhov
image: /assets/img/logo.jpeg
---

## Projects

- **[PinEvent - Agent-to-Agent Negotiation Relay](https://pinevent.ai)**: A shared coordination workspace where two parties' independent AI agents negotiate procurement and vendor contract terms in a temporary relay. Features structured proposals/questions/decisions, a shared Markdown board with Mermaid diagrams, explicit human approval for proposal versions, and preview MCP/REST agent access. Built with Next.js and Google Gemini AI.
- **[PinEvent.AI - Local Events & Community Map](https://app.pinevent.ai)**: A free AI-powered community map for local events, lost & found, giveaways, and city issues. Snap a photo, let AI tag it, and pin it on the map. Built with Next.js, Mantine, Serwist PWA, and Google Gemini AI; multilingual SEO across 12 locales.
- **[IaCConsole - Open-Source IaC Platform](https://iacconsole.com/)**: CMDB, Internal Developer Portal, dashboard, and AI/MCP workflows for Terraform and OpenTofu.
  - **[IaCConsole CLI: OpenTofu & Terraform Configuration Manager](https://github.com/IaCConsole/iacconsole-cli)**: An open-source CLI for managing infrastructure across multiple environments without code duplication. Features built-in [inventory file storage](https://github.com/IaCConsole/iacconsole-cli?tab=readme-ov-file#file-based-infrastructure-layers-configuration-storage-inventory-files) and MCP integration for AI assistants.
  - **[IaCConsole API: Infrastructure CMDB & Registry](https://iacconsole.com/docs/api)**: An OpenAPI-powered REST API for centralized configuration management, replacing manual inventory files.
  - **[IaCConsole Web UI: Infrastructure Management Console](https://iacconsole.com/docs/introduction)**: A web interface for managing infrastructure configurations stored in the CMDB, with a live demo at [iacconsole.com](https://iacconsole.com/).
  - **[go-entrypoint: Docker Entrypoint & Init Process](https://github.com/IaCConsole/go-entrypoint)**: A lightweight container entrypoint that spawns the child app, optionally injects Vault secrets as env vars, and propagates SIGTERM/SIGINT (useful for [Node.js signal handling](https://github.com/nodejs/docker-node/blob/main/docs/BestPractices.md#handling-kernel-signals)).
    - **[go-entrypoint-updater](https://github.com/IaCConsole/go-entrypoint-updater)**: An automated updater for **go-entrypoint** on Kubernetes nodes.
  - **[Kubernetes HPA PreScaler - Predictive Autoscaling](https://github.com/IaCConsole/prescaler)**: Pre-scale Kubernetes Horizontal Pod Autoscalers (HPAs) minutes before anticipated traffic spikes (e.g., on the hour) and let the HPA manage the load dynamically afterward.
  - **[Zonal Transformer - Multi-AZ Kubernetes Manifest Rewriter](https://github.com/IaCConsole/zonal-transformer)**: A deterministic CLI that rewrites rendered Kubernetes manifests into zonal, availability-aware layouts for multi-AZ clusters (Argo CD/EKS/Istio), with per-AZ workload/HPA fan-out and safe, staged migrations.
- **[Kong Gateway Configuration Comparer](https://github.com/alt-dima/configuration-comparer-for-kong)**: A utility to compare Kong Gateway configurations across different environments and clusters.
- **[Filebeat ProxySQL Module](https://github.com/alt-dima/filebeat-proxysql-module)**: A specialized Filebeat module for parsing ProxySQL logs and shipping them to Elasticsearch.
- **[PuppyProxy - Web Scraping API with Puppeteer](https://github.com/alt-dima/pupproxy)**: A demo project for scraping web pages via a REST API using Puppeteer and headless Chrome.

### [Donate / Support Open Source Projects](https://paypal.me/altuhovsu?locale.x=en_US&country.x=IL)

## Skills

- Senior DevOps & Platform Engineering
- Kubernetes (CKA - Certified Kubernetes Administrator)
- Cloud Platforms (AWS, GCP, Scaleway)
- Service Mesh (Istio, Kong Mesh, Kuma, Consul Mesh)
- HashiCorp Stack (Terraform/OpenTofu, Vault, Consul)
- Languages: Go, JavaScript (Node.js, Next.js, React), Python, Bash
- API Gateways & Ingress (Kong, Envoy, Emissary-Ingress)
- Databases (PostgreSQL, MySQL, MongoDB, DynamoDB, Redis)
- Networking & DNS (Route53, Cloudflare, Nginx, HAProxy)
- RESTful API Design & CMDB Systems
- Multilingual SEO Infrastructure & Internationalization (i18n)

## Contact

- [LinkedIn](https://www.linkedin.com/in/altuhov/)
- Email: dima@altuhov.su
- [Schedule a meeting](https://cal.com/altuhov.su)
