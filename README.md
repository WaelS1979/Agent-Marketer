<div align="center">

<img src="docs/assets/agent-marketer-hero.jpg" alt="Agent-Marketer — Operating Framework for Marketing Agents" width="100%"/>

# Agent-Marketer `v0.19.0`
### Open-Source Operating Framework for Marketing Agents

**Reusable marketing skills, local runtime tools, provider workflows, and operational safeguards for coding agents.**

[![Version](https://img.shields.io/badge/Version-v0.19.0-6D28D9?style=for-the-badge)](VERSION)
[![License](https://img.shields.io/badge/License-AGPL--3.0%20%7C%20Commercial-DC2626?style=for-the-badge)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](pyproject.toml)
[![MCP Ready](https://img.shields.io/badge/MCP-Google%20Ads%20%7C%20Meta%20%7C%20Pipeboard%20%7C%20Adspirer-0284C7?style=for-the-badge)](tools/google_ads/tools_config.yaml)
[![Video Studio](https://img.shields.io/badge/Studio-Remotion%20%7C%20FFmpeg%20%7C%20Veo-0F766E?style=for-the-badge)](docs/content-and-cro/video-studio.md)
[![RTL & LTR](https://img.shields.io/badge/BiDi-English%20%26%20Arabic%20RTL-4F46E5?style=for-the-badge)](README.ar.md)

[ English ](README.md) • [ العربية ](README.ar.md) • [ Documentation Portal ](https://alwkala-digital-labs.github.io/Agent-Marketer/) • [ Discussions ](https://github.com/Alwkala-Digital-Labs/Agent-Marketer/discussions) • [ Support ](SUPPORT.md)

</div>

---

> [!NOTE]
> **Agent-Marketer is the operating framework around your marketing agent.**
> It connects host agents such as Codex and Claude Code to specialized marketing skills and local runtime capabilities through MCP, CLI, Python SDK, and HTTP/OpenAPI. Use it for defined workflows across SEO, B2B prospecting, campaign analysis, and reporting, with explicit boundaries between local tools, external providers, and human-approved actions.

---

## Why Agent-Marketer

| For Marketing Operators & Agencies | For Agent Developers | For Contributors |
|---|---|---|
| **Run repeatable workflows**: Use playbooks for SEO, prospecting, campaign review, and executive reporting. External account access depends on separately configured providers. | **One runtime, multiple hosts**: Connect through MCP, CLI, Python SDK, or HTTP/OpenAPI instead of forking marketing logic per agent. | **Extend one layer at a time**: Add a skill, a deterministic runtime capability, a provider adapter, or a host package using documented contribution boundaries. |
| **Review before acting**: Distinguish sourced findings and recommendations from actions that require provider access and human approval. | **Clear capability boundaries**: Discover tools, schemas, safety effects, and supported providers without implying unsupported live access. | **Bilingual and testable docs**: Follow the architecture, synthetic examples, verification gates, and release guidance. |

---

## Core Capabilities & Feature Suite

### 1. Paid Performance Marketing (`Google Ads` & `Meta Ads`)
- **Official Google Ads MCP Integration (`googleads/google-ads-mcp` `v0.0.6`)**: Structured GAQL querying via [`tools/google_ads/gaql_library.yaml`](tools/google_ads/gaql_library.yaml), resource schema inspection (`metadata_get_resource_metadata`), accessible/MCC account discovery, and guarded asset/label mutations (`Propose -> Checksum -> Confirm`) governed by [`tools/google_ads/tools_config.yaml`](tools/google_ads/tools_config.yaml).
- **Pipeboard All Ads MCP (`https://ads.mcp.pipeboard.co/`)**: Optional OAuth Streamable HTTP provider exposing its available Google Ads, Meta Ads, GA4, and Search Console tools. Access and write operations depend on the provider's current scopes, account setup, plan, and approval gates; Agent-Marketer does not own that connector's availability or quotas.
- **Read-Only Fallback & Quota-Aware Analytics (`Adspirer`)**: Supports live Keyword Planner CPC/volume research, geo constant resolution, conversion tracking grading (`A–F`), wasted-spend diagnostics, and Meta Ads campaign/creative/placement/demographic audits.
- **Google Ads Editor `v2.14.2` Bulk Bridge**: Generates character-validated, multi-campaign CSV build sheets (`Exact`/`Phrase` keywords, 15-headline/4-description RSAs, Sitelinks, Callouts, Negatives) defaulting to `Paused` with `Presence` geo-targeting, `EU political ads = No`, `AI Max = Off` under `Maximize clicks`, and `Observation` audiences.
- **Business-Model-Agnostic Optimization**: Dedicated playbooks in [`.agents/skills/google-ads-performance/SKILL.md`](.agents/skills/google-ads-performance/SKILL.md) and [`.agents/skills/meta-ads-performance/SKILL.md`](.agents/skills/meta-ads-performance/SKILL.md) for empirical segment pruning, video retention funnels (`25% -> 50% -> 75% -> 100%`), creative fatigue thresholds, and 48h/72h kill-scale rules.

### 2. B2B Prospecting, Web Crawling & Intelligence
- **Iterative SQLite Prospect Pipeline (`tools/prospect_pipeline.py`)**: End-to-end state machine (`Discover -> Store raw evidence -> Normalize -> Deduplicate -> Verify -> Enrich -> Score -> Export`) documented in [`tools/PROSPECT_PIPELINE.md`](tools/PROSPECT_PIPELINE.md).
- **Layered Public-Web Discovery (`tools/discover_prospects.py`)**: Uses configured browser/search tooling (Camoufox, Playwright, or DuckDuckGo fallback) for public business research. Respect access controls; do not bypass authentication or CAPTCHAs.
- **Multi-Platform Channel & SMTP Verification (`tools/scout/`)**: Discovers official public company channels (LinkedIn, Instagram, TikTok, YouTube, GitHub, Linktree) and verifies email deliverability via DNS/SMTP checks.
- **AI Crawling & Extraction (`crawl4ai` & `scrapegraphai` via `requirements.txt`)**: Clean Markdown conversion and structured entity/pricing extraction powered by local `llama-cpp` (`http://localhost:8080`) with cloud fallback.

### 3. Local Mission Control WebUI & CRM Export
- **Local Discovery Dashboard (`web/app.py`)**: FastAPI + Uvicorn RTL web interface (`http://127.0.0.1:8000`) for filtering prospects by country/category/status, running async discovery jobs, and exporting CSVs.
- **CRM Import Files (`tools/export_crm.py`)**: Generates CSV files formatted for **HubSpot**, **Zoho**, **Salesforce**, and **Google Contacts**. These are user-reviewed imports, not live CRM API synchronization; runtime outputs in `data/` remain git-ignored.

### 4. Executive Print & Document Engineering (`QAHERA-PRINT-001` & `doc-craft`)
- **`QAHERA-PRINT-001` A4 HTML Standard (`tools/google_ads/qahera_report_template.html`)**: Fixed `210mm × 297mm` `.qhr-print-sheet` layout, dark executive cover with `2×2` TOC, `Alexandria` / `Cairo` / `Inter` typography, `<bdi dir="ltr">` isolation, zero emojis, pure inline SVGs, and floating `A4 PDF` print toolbar hidden on `@media print`.
- **Multi-Format `doc-craft` Engine (`tools/doc-craft/`)**: Programmatic synthesis from Python or Markdown into **A4 PDF**, **Interactive HTML**, **Word (`.docx`)**, and **16:9 Widescreen PowerPoint (`.pptx`)**.

### 5. Core AI Engine & Unified `FastAPI + HTMX` Workspace (`v0.17.0`+)
- **Provider-Agnostic `AIEngine` ([`src/agent_marketer/ai/`](src/agent_marketer/ai/__init__.py), [`docs/architecture/ai-engine.md`](docs/architecture/ai-engine.md))**: Unified `Gemini`, `OpenAI`, and local `LlamaCpp` adapters with `ProviderRouter` priority failover (`AI_PROVIDER_ORDER`), circuit breaker, SQLite `ai_request_log` telemetry, bounded `AgentLoop` with Pydantic self-repair, and `agent-marketer ai health`.
- **Encrypted Multi-Platform `TokenVault` & OAuth Bridge ([`meta_token_vault.py`](src/agent_marketer/integrations/meta_token_vault.py), [`tools/oauth_bridge/callback.php`](tools/oauth_bridge/callback.php))**: Fernet-encrypted SQLite vault storing `meta` and `google_ads` credentials, `appsecret_proof` signing, rate-limit header awareness, `/auth/{meta,google}/*` OAuth routes, and a zero-storage PHP relay.
- **Unified `FastAPI + HTMX` Dashboard & Settings Hub ([`web/htmx/`](web/htmx_routes.py), [`docs/architecture/htmx-dashboard.md`](docs/architecture/htmx-dashboard.md))**: RTL/Dark-Mode/AR-EN workspace at `/ui` with 13 HTMX modules (`overview`, `accounts`, `campaigns`, `google_ads`, `google_builder`, `publishing`, `video_studio`, `settings`), interactive sorting/search/column presets (`all`/`perf`/`cost`), `run=1` zero-auto-fetch controls, `AGENT_MARKETER_UI_TOKEN` guard, and 6+1 focused settings tabs (`general`, `ai`, `integrations`, `video`, `google`, `meta`, `doctor`).
- **Dual-Mode Google Ads CSV Studio ([`google_ads_builder.py`](src/agent_marketer/modules/google_ads_builder.py))**: `Easy Mode` AI generation (with optional SEO landing-page context) and `Advanced Mode` multi-campaign editor compiling `Paused`-default Google Ads Editor CSVs (`Search`, `PMax`, `Display`, `Demand Gen`, `Shopping`, `Video`) with `Policy Self-Repair` and live char counters.
- **Meta Publishing, Automated Rules & Watchdog ([`meta_publisher.py`](src/agent_marketer/modules/meta_publisher.py), [`config/meta_inbox_automation_pack.yaml`](config/meta_inbox_automation_pack.yaml))**: `PAUSED`-default campaign creation, FB/IG organic posts/stories/videos, batch scheduling, `adrules_library` dayparting rules, and `Watchdog` account health checks.

### 6. Alwkala Video Studio, Audio Studio & Remotion Bridge (`v0.18.0`)
- **Video & Audio Skills ([`alwkala-video-studio`](.agents/skills/alwkala-video-studio/SKILL.md), [`remotion-brand-video-studio`](.agents/skills/remotion-brand-video-studio/SKILL.md), [`docs/content-and-cro/video-studio.md`](docs/content-and-cro/video-studio.md))**: End-to-end storyboard-to-render workflow with bundled Arabic fonts (`Cairo`, `tmanya-display`), Meta Paid Reels safe zones (`270 / 672 / 65`), and multi-tenant playbooks ([`config/video_playbooks.yaml`](config/video_playbooks.yaml)).
- **Shared Remotion Runtime & Boilerplate ([`templates/remotion-brand-video-boilerplate/`](templates/remotion-brand-video-boilerplate/README.md), [`toolchains/remotion/`](toolchains/remotion/README.md))**: Reusable `src/motion/` library (`WordReveal`, `FittedTitle`, `TikTokCaptions`, `SafeZoneGuide`, `Appear`), `TransitionSeries`, and static motion/Arabic/safe-zone validation.
- **`VideoStudioService`, `AudioStudio` & `AV Providers` ([`video_studio.py`](src/agent_marketer/modules/video_studio.py), [`audio_studio.py`](src/agent_marketer/modules/audio_studio.py), [`av_providers.py`](src/agent_marketer/modules/av_providers.py))**: `GeminiVeoProvider` (with no-silent-fallback guard), `CustomHttpVideoProvider`, `edge_tts`/`gemini_tts`/`openai_tts` voice routing, 3-layer audio mastering, and full CLI (`video`, `audio`), HTTP (`/v1/video/remotion/*`), and MCP (`video_remotion_*`) surfaces.

### 7. Marketing Agent Runtime & Host Interfaces (`v0.18.0`)
- **Python SDK & `agent-marketer` CLI ([`pyproject.toml`](pyproject.toml))**: Install with modular extras (`[web]`, `[crawl]`, `[browser]`, `[reports]`, `[mcp]`) and embed `MarketingRuntime` with isolated `WorkspaceContext` and `DatabaseManager` (`SQLite WAL`).
- **Host-Agnostic Sidecar & Skills Bridge ([`docs/architecture/runtime-sdk.md`](docs/architecture/runtime-sdk.md))**: Run `agent-marketer serve --mode http` (OpenAPI 3.1 + async `/v1/jobs`) or `agent-marketer serve --mode mcp` with programmatic discovery over `.agents/skills/` via `SkillsRegistry`.
- **Codex and ChatGPT Ads:** Configure the local MCP server using the [Codex integration guide](docs/integrations/codex.md). ChatGPT Ads planning and exported-data reporting are supported through [OpenAI Ads Manager workflows](docs/integrations/openai-ads.md); no public account API/MCP is currently verified.
- **One Runtime, Multiple Agent Hosts:** Use the [host integration strategy](docs/integrations/agent-hosts.md) for Codex, Claude Code, other MCP clients, CLI, and HTTP. Native plugins are thin optional adapters when they add host-specific value; there is no separate Plugin Creator product.
- **Community Growth & Contributions:** See the [adoption and community plan](docs/product/adoption-and-community.md), [contribution guide](CONTRIBUTING.md), and [host adapter checklist](docs/development/host-adapters.md).

---

## System Architecture

```mermaid
flowchart TB
    User["Marketing operator / agent developer"] --> Host["Agent host: Codex, Claude Code, MCP client, CI"]
    Host --> Interfaces["MCP / CLI / Python SDK / HTTP Sidecar"]
    Host --> UI["FastAPI + HTMX Dashboard (/ui)"]
    Host --> Skills["13 Marketing & Video Skills (.agents/skills/)"]
    Interfaces --> Runtime["MarketingRuntime"]
    UI --> Runtime
    Skills --> Runtime
    Runtime --> AI["AIEngine (Gemini / OpenAI / LlamaCpp)"]
    Runtime --> Modules["SEO / Prospecting / Ads Builders / Video & Audio Studio"]
    Runtime --> Vault[("Encrypted TokenVault (SQLite + Fernet)")]
    Modules --> Remotion["Remotion Boilerplate + FFmpeg"]
    Modules --> External["External Providers (Google / Meta / Pipeboard / Adspirer / Veo)"]
    Modules --> Outputs["QAHERA A4 / Editor CSV / CRM CSV / MP4 Reels"]
```

---

## Repository Structure

```text
Agent-Marketer/
├── LICENSE                            # AGPL-3.0 open-source license
├── COMMERCIAL_LICENSE.md              # Commercial / enterprise dual-licensing terms
├── SECURITY.md                        # Vulnerability disclosure & secret hygiene policy
├── CONTRIBUTING.md                    # Open-source contribution guidelines
├── GEMINI.md                          # Workspace rules: QAHERA-PRINT-001 & secret safety
├── agent.md                           # Master routing matrix & governance rules
├── VERSION                            # Authoritative SemVer version (0.19.0)
├── CHANGELOG.md                       # Semantic release history
├── ROADMAP.md                         # Project milestones & release tracking
├── status.md                          # Operational status snapshot
├── requirements.txt                   # Root Python dependencies (WebUI, crawl4ai, doc-craft, scout)
├── .env.example                       # Environment variables template (no secrets)
├── config/
│   ├── vertical_preset.yaml           # Configurable markets & B2B vertical presets
│   ├── meta_inbox_automation_pack.yaml # Multi-vertical Meta Inbox automation templates
│   └── video_playbooks.yaml           # Reels safe zones, typography & video playbooks
├── src/agent_marketer/                # Embeddable runtime SDK, CLI & sidecar
│   ├── ai/                            # AIEngine, ProviderRouter, AgentLoop & types
│   ├── core/                          # SettingsRegistry, SettingsService, Skills, Safety, Doctor
│   ├── integrations/                  # TokenVault, MetaGraphClient, GoogleAdsClient, OAuth routes
│   ├── modules/                       # video_studio, audio_studio, av_providers, meta_publisher, google_ads_builder
│   └── adapters/                      # http_sidecar.py (OpenAPI 3.1) & mcp_server.py
├── templates/
│   └── remotion-brand-video-boilerplate/ # Reusable Remotion Reels motion library & validator
├── toolchains/
│   └── remotion/                      # Shared Remotion Node.js runtime & package lock
├── .github/                           # CI secret/link/IP hygiene, Dependabot, CODEOWNERS & templates
├── .agents/
│   ├── plugins/marketer/              # Plugin adapter, safety hooks & auditor/guardian/operator agents
│   └── skills/                        # 13 domain skills (ads, organic, SEO, research, prospecting, video)
├── tests/                             # 15 automated pytest suites (runtime, AI, ads, HTMX, AV/video)
├── tools/
│   ├── google_ads/                    # tools_config.yaml, gaql_library.yaml & qahera_report_template.html
│   ├── oauth_bridge/                  # Zero-storage PHP OAuth callback relay
│   ├── doc-craft/                     # Multi-format PDF, HTML, DOCX & PPTX engine
│   ├── scout/                         # Social channel & SMTP email verification
│   ├── seo_landing_audit.py           # Deterministic HTML SEO, Schema JSON-LD & TTFB preflight
│   ├── safety_gate.py                 # PreToolUse destructive-command & secret blocker
│   ├── discover_prospects.py          # Unified Camoufox / Playwright / DDG discovery
│   ├── prospect_pipeline.py           # SQLite-backed prospect state & dedup pipeline
│   ├── merge_prospects_master.py      # Generic multi-CSV deduplicator & Excel merger
│   └── export_crm.py                  # HubSpot, Zoho, Salesforce & Google Contacts exporter
├── web/
│   ├── app.py                         # FastAPI + Uvicorn entrypoint (/ and /ui)
│   ├── htmx_routes.py                 # HTMX router aggregator
│   └── htmx/                          # 13 modular UI panels (overview, ads, publishing, video-studio, settings)
└── data/
    └── examples/                      # Synthetic schema fixtures (runtime client data is git-ignored)
```

---

## Quickstart & Technical Setup

### 0. First success (light install, no API keys)

Clone, install only the core + web extra, and open the local dashboard.
No ad-platform credentials are needed for this step:

```bash
git clone https://github.com/Alwkala-Digital-Labs/Agent-Marketer.git
cd Agent-Marketer
python -m venv .venv
# Windows (PowerShell): .venv\Scripts\Activate.ps1
# Linux / macOS:        source .venv/bin/activate
pip install -e ".[web]"
cp .env.example .env
uvicorn web.app:app --host 127.0.0.1 --port 8000 --reload
```

Open `http://127.0.0.1:8000/ui`, then follow the
[First Project walkthrough](docs/getting-started/first-project.md)
(synthetic data, about 10 minutes). Add the `crawl`, `browser`,
`reports`, and `mcp` extras — or `pip install -e ".[all]"` — only when
a module needs them. See [Installation](docs/getting-started/installation.md)
for the light/full/developer paths.

### 1. Full environment preparation (all tools)
```powershell
git clone https://github.com/Alwkala-Digital-Labs/Agent-Marketer.git
cd Agent-Marketer
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env
```

### 2. Google Ads MCP (`googleads/google-ads-mcp` `v0.0.6`)
Requires **Python 3.11+** and **`uv`** (already verified with `Python 3.12.4` and `uv 0.13.5`):

```powershell
# Install persistent MCP binary
uv tool install "google-ads-mcp==0.0.6"

# Authenticate Application Default Credentials (OAuth Desktop JSON, no GCP billing required for OAuth)
gcloud auth application-default login --scopes="https://www.googleapis.com/auth/adwords,https://www.googleapis.com/auth/cloud-platform" --client-id-file="PATH_TO_DESKTOP_CLIENT.json"
```

> [!TIP]
> **GCP Access Levels & Port Safety:**
> - Creating an OAuth Desktop Client in Google Cloud requires **no Free Trial or Cloud Billing**; remember to add your Google Ads account email under **Test users** when your OAuth consent screen is in *Testing*.
> - Production Google Ads API access (`Explorer Access`) requires an active paid Google Cloud Billing account. When a project is limited to **Test Access**, use the read-only **Adspirer Marketing Analytics** plugin (`adspirer-analytics_analytics`) for live Google Ads & Meta Ads audits.
> - Port `8080` is reserved for `llama-cpp` in `.env.example`; if running `google-ads-mcp` in HTTP OAuth Proxy mode, set `PORT=8090` and `GOOGLE_ADS_MCP_BASE_URL=http://localhost:8090`.

### 3. Launch Local Dashboard (`FastAPI + HTMX`) & Portfolio CLI
```powershell
pip install -e ".[web]"
uvicorn web.app:app --host 127.0.0.1 --port 8000 --reload
```
- Open `http://127.0.0.1:8000/ui` (or `http://127.0.0.1:8000/`) for the unified HTMX RTL/Dark-Mode workspace.
- Set `AGENT_MARKETER_UI_TOKEN` in `.env` if exposing `/ui` beyond `127.0.0.1`.
- Run read-only Meta & Google Ads portfolio diagnostics via CLI:
```powershell
agent-marketer ai health
agent-marketer meta status
agent-marketer meta probe --account act_<id>
agent-marketer meta insights --account act_<id> --range last_7d
agent-marketer meta sweep --range last_7d
agent-marketer meta rules list --account act_<id>
agent-marketer meta watchdog --account act_<id>
agent-marketer google status
agent-marketer video env --with-remotion
agent-marketer video remotion check
agent-marketer audio synthesize --text "Welcome" --out data/vo.mp3
```

#### Meta Ads Credential Setup Matrix
| Method | Best For | Setup Time | Limits & Notes |
|---|---|---|---|
| **Partner + Employee System User** | Agency managing `< 100` client accounts | ~1 day (client adds Partner ID) | Permanent token; requires client to share assets with agency Business Portfolio |
| **TokenVault + User OAuth (`ads_read`)** | Quick read-only audits (`Ad account admin`) | ~15 mins (app roles) / weeks (`App Review`) | 60-day User Token expiry (`expires_soon < 7d`); `App Review` required for external users |
| **Chrome `browser` Subagent** | Emergency UI edits or quota fallback | Immediate | Manual/visual session; respects `PAUSED` gate |
| **`pipeboard-ads` / `adspirer-analytics`** | Multi-platform quick start | ~5 mins | Subject to Free plan quotas (`30/wk` Pipeboard, `15/mo` Adspirer) |

---

## Skills & Routing Matrix

| Domain | Primary Skill | Execution Layer | Key Deliverables |
|---|---|---|---|
| **Google Ads Growth** | [google-ads-performance](.agents/skills/google-ads-performance/SKILL.md) | `google-ads-mcp` + `pipeboard-ads` + Editor CSV | `data/reports/google_ads/*.html, *.md, *.csv` |
| **Meta Ads Growth** | [meta-ads-performance](.agents/skills/meta-ads-performance/SKILL.md) | `TokenVault` + `meta-ads` + `pipeboard-ads` + `adspirer-analytics` | `data/reports/meta_ads/*.html, *.md` |
| **Meta Organic Publishing** | [meta-organic-publishing](.agents/skills/meta-organic-publishing/SKILL.md) | Graph API `v21.0` + `MetaPublisherService` | Scheduled FB/IG posts, Stories, Reels |
| **OpenAI / ChatGPT Ads** | [openai-ads-performance](.agents/skills/openai-ads-performance/SKILL.md) | Ads Manager + user-provided exports | `data/reports/openai_ads/*.html, *.md, *.csv` |
| **Landing Page Architect** | [landing-page-architect](.agents/skills/landing-page-architect/SKILL.md) | UI engines + mandatory `tidyfactor-seo` preflight | Conversion-ready landing pages |
| **AI Video Production** | [alwkala-video-studio](.agents/skills/alwkala-video-studio/SKILL.md) | `VideoStudioService` + `AudioStudio` + `Veo` / `Flow` / `FFmpeg` | Storyboards, `shots.csv`, `plan.json`, `.mp4` |
| **Remotion Brand Videos** | [remotion-brand-video-studio](.agents/skills/remotion-brand-video-studio/SKILL.md) | `templates/remotion-brand-video-boilerplate/` + `toolchains/remotion/` | Safe-zone `9:16` Arabic/EN Reels |
| **Agency Operations** | [agency-ops](.agents/skills/agency-ops/SKILL.md) | `MarketingRuntime` + `QAHERA-PRINT-001` | Onboarding sprints, audits & proposals |
| **Direct-Response Copy & CRO** | [tidyfactor-marketing](.agents/skills/tidyfactor-marketing/SKILL.md) | CDL Layer + 7-Axis Self-Critique (`P/H/E/S/R/V/D`) | Ad matrices, landing wireframes, email flows |
| **Market & Competitor Intel** | [market-research](.agents/skills/market-research/SKILL.md) | `crawl4ai` + `scrapegraphai` (`requirements.txt`) | `data/crawls/*.json`, `data/insights/*.json` |
| **B2B Lead Pipeline** | [prospect-pipeline](.agents/skills/prospect-pipeline/SKILL.md) | `tools/prospect_pipeline.py` + `tools/scout/` | `data/prospects/*.xlsx, *.sqlite3` |
| **Technical SEO & Landing Preflight** | [tidyfactor-seo](.agents/skills/tidyfactor-seo/SKILL.md) | `tools/seo_landing_audit.py` + Search Console MCP | SEO scorecards, Schema JSON-LD, XML sitemaps |
| **Plugin Harness & Safety Gates** | [`plugins/marketer`](.agents/plugins/marketer/plugin.json) | `auditor` · `guardian` · `operator` + `safety_gate.py` | Verified DoD checks & guarded tool execution |
| **Executive Documents** | [GEMINI.md](GEMINI.md) | `tools/google_ads/qahera_report_template.html` + `tools/doc-craft/` | `A4 HTML`, `PDF`, `DOCX`, `PPTX` |

---

## Governance & Quality Standards

- **Relative Paths Discipline**: All internal documentation, skills, and reports use project-relative links (`file:///` links are strictly prohibited inside repository files).
- **Data & Currency Integrity**: Every performance report explicitly declares currency, exact date window, attribution window, and read-only vs. mutated status; incompatible currencies are never merged.
- **Release Consistency**: Every functional or documentation change updates `VERSION`, `CHANGELOG.md`, `ROADMAP.md`, and `status.md` together under strict SemVer rules.

---

## Alwkala Digital Labs Ecosystem

`Agent-Marketer` is part of **[Alwkala Digital Labs](https://github.com/Alwkala-Digital-Labs)**, the AI research, product engineering, and open-source development arm of **[Alwkala Digital Agency](https://alwkala.com/agency/home)** (Cairo):

| Project / Model | Focus | Link |
|---|---|---|
| **Akhet-Ra (آخت-رع)** | Local-first AI runtime with persistent SQLite memory & strict context isolation | [Overview](https://alwkala.com/akhet-ra/) · [AR](https://alwkala.com/akhet-ra/?lang=ar) |
| **alwkala/Akhet-Ra1** | 4.2B Arabic-aware local language model (`GGUF`, `llama.cpp`) | [Hugging Face](https://huggingface.co/alwkala/Akhet-Ra1) |
| **alwkala/Aton** | 2B bilingual edge agent & multimodal model (`Qwen3.5-2B` + optional `CLIP`) | [Hugging Face](https://huggingface.co/alwkala/Aton) |
| **Qahera UI Kit** | Executable design language & component registry for agents and humans | [Site](https://alwkala.com/qahera/) · [Showcase](https://alwkala.com/qahera/showcase/) |
| **ALWKALA Creative Studios** | AI creative suite & Ad Lab for prompt engineering and visual generation | [Studios](https://alwkala.com/studios/) |
| **ClientX & SHAHEEN-OPS** | Agency operations & client delivery management platforms | [ClientX](https://alwkala.com/agency/products/clientx) · [All Products](https://alwkala.com/agency/products) |

---

## Built On & Upstream Projects

`Agent-Marketer` builds on and integrates the following open-source projects, design kits, and MCP ecosystems:

| Project / Ecosystem | Repository / Link | Role in `Agent-Marketer` |
|---|---|---|
| **Qahera UI Kit (`مكتبة تصميم قاهرة`)** | [alwkala/Qahera-UI-Kit](https://github.com/alwkala/Qahera-UI-Kit) | Visual foundation and bilingual RTL/LTR A4 layout tokens powering `QAHERA-PRINT-001` executive reports ([`qahera_report_template.html`](tools/google_ads/qahera_report_template.html)). |
| **TidyFactor & TidyFactor Marketing** | [TidyFactor](https://github.com/TidyFactor) · [TidyFactor/Marketing](https://github.com/TidyFactor/Marketing) | Contextual Decision Layer (CDL), 7-Axis CRO self-critique, MENA direct-response copywriting skills ([`.agents/skills/tidyfactor-marketing/`](.agents/skills/tidyfactor-marketing/SKILL.md)), and repository/CI governance standards. |
| **Google Ads MCP** | [googleads/google-ads-mcp](https://github.com/googleads/google-ads-mcp) | Official Google Ads API MCP server (`v0.0.6`) for GAQL audits, metadata lookup, and guarded asset/label mutations. |
| **Pipeboard & Adspirer** | [Pipeboard](https://pipeboard.co/) · [Adspirer](https://www.adspirer.com/) | Unified All-Ads OAuth MCP (`ads.mcp.pipeboard.co`) and read-only cross-channel analytics & conversion audits. |
| **Scout, Crawl4AI & ScrapeGraphAI** | [kiryano/Scout](https://github.com/kiryano/Scout) · [Crawl4AI](https://github.com/unclecode/crawl4ai) · [ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai) | Official channel discovery, DNS/SMTP email verification, Markdown crawling, and local-first LLM extraction. |
| **doc-craft** | [`tools/doc-craft/`](tools/doc-craft/pyproject.toml) | Multi-format document synthesis engine (`PDF`, `HTML`, `DOCX`, `PPTX`, MIT licensed). |

---

## Licensing (`Open-Core Dual License`)

`Agent-Marketer` is dual-licensed:
- **Open-Source (`AGPL-3.0`):** Available under [`LICENSE`](LICENSE) for open-source workflows, research, and AGPL-compliant deployments.
- **Commercial / OEM License:** Required for closed-source SaaS embedding or proprietary white-label agency distribution (see [`COMMERCIAL_LICENSE.md`](COMMERCIAL_LICENSE.md)).

---

<div align="center">

**Engineered & Maintained by [Alwkala Digital Agency](https://alwkala.com) — `الوكالة للحلول الرقمية`**
<br/>
<sub>Agent-Marketer `v0.19.0` • Marketing Intelligence, Paid Acquisition & Executive Reporting</sub>

</div>
