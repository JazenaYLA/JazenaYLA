# Jaime Lyndon "Jamz" Yaneza

**Cybersecurity MLOps & Detection Engineering · SOAR Architecture · Threat Intelligence Research**

[(in)Secure IT (`blog.threatresearcher.com`)](https://blog.threatresearcher.com) · [LinkedIn (`in/jlyndonyaneza`)](https://www.linkedin.com/in/jlyndonyaneza/) · [Curated GitHub Star Lists](https://github.com/JazenaYLA?tab=stars)

---

For over 26 years, my focus has been outpacing the adversary—spanning malware reverse engineering, global detonation sandboxes and honeypot telemetry grids, APT cyberespionage investigations (*Operation DRBControl*, *Virus Bulletin*), enterprise SOAR engineering, and production MLOps anomaly-detection ensembles and customized SLMs.

- **Industry Standards & Testing Leadership:** **AMTSO Board of Directors** (agentic AI security & sandbox evaluation frameworks), **App Defense Alliance Contributor**, and former **IEEE ICSG (MMDEF/AMSS)** & **Anti-Spyware Coalition** contributor.
- **Writing & Lab Notes:** Independent technical publication at [**(in)Secure IT**](https://blog.threatresearcher.com).

> **Note on Sovereign Git & Public Persona:** Active production workflows, custom detection pipelines, and private working trees live on my self-hosted **Forgejo** instance (bridged to AI workflows via [`forgejo-mcp`](https://github.com/JazenaYLA/forgejo-mcp) over MCP SSE). This GitHub profile serves as my **public architecture index**, **sanitized reference stacks**, and **curated CTI & AI tooling radar**.

---

## Public Reference Architectures & Companion Articles

| Repository | Focus & Architecture | Companion `(in)Secure IT` Write-Up |
|---|---|---|
| [`YAOC2`](https://github.com/JazenaYLA/YAOC2) | Brain–Gateway split for policy-gated CTI agents (`ProposedAction` capability guards & human-in-the-loop approvals inspired by OpenClaw + NemoClaw guardrails) | [Brain-Gateway Split for Policy-Gated CTI Agents in n8n](https://blog.threatresearcher.com/brain-gateway-split-policy-gated-cti-agents-n8n/) |
| [`threatlabs-cti-stack`](https://github.com/JazenaYLA/threatlabs-cti-stack) | Modular Proxmox VE + Docker `cti-net` fabric integrating OpenCTI/XTM, MISP, DFIR-IRIS, TheHive/Cortex, Wazuh, FlowIntel, AIL/Lacus/Lookyloo, Postgres 17 & Valkey | [Shared Docker Network cti-net and Fixing Volume UIDs](https://blog.threatresearcher.com/shared-docker-network-cti-net-fixing-volume-uids/) · [Proxmox LXC vs. Docker](https://blog.threatresearcher.com/proxmox-lxc-vs-docker-skipped-podman-casaos/) |
| [`n8n-ecosystem-unified`](https://github.com/JazenaYLA/n8n-ecosystem-unified) | PostgreSQL-isolated `n8n` LXC orchestration & SOAR automation across Wazuh, MISP, and OpenCTI | [Fixing n8n Node 24 Breakage & Decoupling Postgres on LXC](https://blog.threatresearcher.com/fix-n8n-node-24-error-decouple-postgres-proxmox-lxc/) |
| [`forgejo-mcp`](https://github.com/JazenaYLA/forgejo-mcp) | MCP SSE/stdio bridge connecting self-hosted Forgejo repositories, issues & PRs to policy-gated AI agents | [n8n on PostgreSQL, Outbound Bridge & Forgejo-MCP Sync](https://blog.threatresearcher.com/n8n-postgresql-outbound-bridge-forgejo-mcp-sync/) |

---

## Tooling & Architecture Evolution (`Used → Archived / Replaced By`)

A quick map of tools I previously deployed, forked, or benchmarked—and what replaced them as upstream projects archived or my CTI & MLOps architecture matured:

| Domain | Previously Used / Evaluated *(Archived or Superseded)* | Current Stack / Replacement |
|---|---|---|
| **Agentic AI & SOAR Orchestration** | `Flowise` *(archived upstream Aug 2026)*, monolithic `OpenClaw` / `n8n-claw` / `mimiclaw` / `picoclaw` / `nanobot` *(credential-heavy single-node agents)*, cloud `n8n-render`, linear `Make` | Policy-gated **`n8n` Brain–Gateway split** (Proxmox VE LXC + PostgreSQL 17 + MCP SSE), **`Shuffle` SOAR**, **`Dify`** & **`Langflow`** (MCP-native) |
| **Local LLMs & Research Workspaces** | `Quivr` *(pivoted)*, `Vector Admin` *(archived upstream Apr 2026)*, standalone `ollama-docker-compose` | **`Ollama`** & **`LocalAI`** runtimes paired with **`LibreChat`**, **`Open WebUI`**, **`AnythingLLM`**, and **`SurfSense`** |
| **Vector, Hybrid Search & GraphRAG** | `Chroma` *(local prototyping only)*, `Weaviate` *(heavy homelab footprint)*, `NebulaGraph` *(cluster-scale overkill)* | **`PostgreSQL 17` (`pgvector` / `Supabase`)** unified store, **`Qdrant`** dedicated Rust vector engine, **`Meilisearch`** hybrid lexical/vector search, **`Neo4j`** for multi-hop CTI knowledge graphs |
| **CTI, DFIR & Adversary Validation Fabric** | Isolated single-tool Docker Compose silos | Shared `cti-net` fabric integrating **Filigran XTM (`OpenCTI`, `OpenAEV`)**, **`MISP`** (`misp-stix`, `misp-galaxy`, `misp-modules`, `misp-airgap`), **`Wazuh`**, **`DFIR-IRIS`**, **`TheHive` & `Cortex`**, **`FlowIntel`**, **`Vulnerability-Lookup`**, **`DeTTECT`**, **`ransomware.live`** |
| **Malware Sandboxing, Telemetry & Deception** | Legacy Python IoT/Telnet honeypots (`iot_honeypot`, `hontel`, `telnet-iot-honeypot`), `Cuckoo` / `Cuckoo3`, `Dionaea`, `MHN`, `ESET Sampleshare` | **`CAPEv2`** (`CAPESandbox/community`, `cape2stix`), **`Mandiant capa`**, **`T-Pot` (`tpotce`)** & **`Glutton`**, **`Arkime`** PCAP telemetry (successor to Moloch), and behavioral ML clustering (`Malheur` lineage → modern ensemble MLOps) |
| **Dark Web OSINT & Sovereign Lab Infra** | Podman, CasaOS, LXC-hosted NAS | **Proxmox VE LXCs** (`ProxmoxVE` helper-scripts) + **Docker CE / Dockge**, **`AIL Framework` + `Lacus` + `Lookyloo`**, **Forgejo + `forgejo-mcp`**, **Caddy (`CaddyGen` / `caddymanager`)**, **Vaultwarden**, **Infisical**, **Headscale / Cloudflared** |

---

## Curated GitHub Star Lists

Explore my categorized tooling radar on the [**Stars tab**](https://github.com/JazenaYLA?tab=stars):

- [🚀 My stack](https://github.com/stars/JazenaYLA/lists/my-stack) — Core daily-driver pillars across CTI, DFIR, SOAR, and local AI
- [🛡️ CTI & Threat Intel](https://github.com/stars/JazenaYLA/lists/cti-threat-intel) — OpenCTI/XTM, MISP ecosystem, OpenAEV, FlowIntel, DeTTECT, ransomware.live
- [🔬 DFIR, Sandbox & Deception](https://github.com/stars/JazenaYLA/lists/dfir-sandbox-deception) — Wazuh, DFIR-IRIS, TheHive, CAPEv2, capa, T-Pot, Glutton, Arkime
- [🕵️ Dark Web & OSINT](https://github.com/stars/JazenaYLA/lists/dark-web-osint) — AIL Framework, Lacus, Lookyloo, Firecrawl
- [🤖 Agentic AI & SOAR](https://github.com/stars/JazenaYLA/lists/agentic-ai-soar) — n8n, Shuffle, Dify, Langflow, and flagship public reference stacks
- [🧠 Local LLMs, RAG & Vectors](https://github.com/stars/JazenaYLA/lists/local-llms-rag-vectors) — Ollama, LocalAI, LibreChat, Open WebUI, AnythingLLM, SurfSense, Qdrant, Supabase, Neo4j
- [🏗️ Sovereign Lab & GitOps](https://github.com/stars/JazenaYLA/lists/sovereign-lab-gitops) — Proxmox VE helper-scripts, Vaultwarden, Caddy tooling, OpenWISP
- [🗄️ Legacy & Archived Radar](https://github.com/stars/JazenaYLA/lists/legacy-archived-radar) — Previously deployed or benchmarked tools now archived upstream or superseded
