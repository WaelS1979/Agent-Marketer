# Agent-Marketer Product & Engineering Roadmap

> **Arabic Translation:** [ROADMAP.ar.md](ROADMAP.ar.md)
> **Project document:** [PROJECT.md](PROJECT.md)
> **Current release:** `v0.19.0`

Agent-Marketer is becoming an **agentic marketing studio**: describe the
outcome you want in plain language, and a governed pipeline produces
the finished deliverable — a campaign ready for approval, a prospect
list exported to your CRM, an executive dossier, a produced reel —
with every decision, cost, and approval recorded.

The current product is a framework/runtime with working engines. This
roadmap adds the orchestration layer, the live run experience, and the
desktop application on top of those engines. Nothing that works today
gets rewritten; each phase adds one tested layer.

## Principles

- **Zero rewrite.** New layers sit on `MarketingRuntime`; the light
  install stays light and independent of the desktop app.
- **One deep pipeline before breadth.** A pipeline is proven end to
  end — prompt, stages, approval gates, cost, deliverable — before
  its mechanisms are generalized to other domains.
- **Gates, not dates.** A version ships when its exit criteria are
  verified, not when a calendar says so.
- **Honest capability labels.** Implemented, external integration,
  manual workflow, and planned are never blurred.
- **Human approval is enforced.** External writes pause for recorded
  approval; ad objects are created `PAUSED` by default.
- **No surprise spend.** Cost is estimated before execution, reserved
  during it, and reconciled after it, under a configurable cap.

## Shipped foundation (`v0.10`–`v0.18.1`)

- Paid acquisition skills and guarded workflows for Google Ads and
  Meta Ads; Editor CSV exports; executive reporting.
- Public-source B2B discovery, SQLite prospect pipeline, CRM exports.
- Technical SEO preflight, market research, report/document workflows.
- `MarketingRuntime` with CLI, MCP, and HTTP interfaces; skills
  discovery; safety primitives; structured local audit logging.
- AI Engine with provider routing, failover, and bounded agent loop.
- Encrypted TokenVault and OAuth routes for Meta and Google.
- FastAPI + HTMX dashboard, RTL/dark, Arabic/English.
- Video & Audio Studio with Remotion bridge and approval-gated render.
- Verified onboarding: light/full/developer install paths and a
  first-success walkthrough that needs no API keys (`v0.18.1`).

## Phase 1 — Contracts & Declarative Pipelines (`v0.19.x`)

Goal: every capability and every workflow described by a versioned
contract that tools and hosts can read.

- [ ] **Capability manifest:** versioned schema per runtime operation
      — effects, permissions, provider needs, limits, host
      compatibility. Callable actions are explicit and verifiable;
      stale inferred routes are removed.
- [ ] **Schemas package** (`src/agent_marketer/schemas/`): pipeline,
      run, checkpoint, artifact, and tool contracts, with JSON Schema
      export for external consumers.
- [ ] **Declarative pipelines** (`pipeline_defs/*.yaml`), starting
      with the local, no-key workflows (SEO preflight, B2B
      prospecting, executive dossier). Each stage handler is bound by
      test to a real runtime method; a manifest that names a
      non-existent handler fails CI.
- [ ] **Pipeline tiers:** every pipeline is labeled `local_free`,
      `optional_api`, or `external_provider`, so users know before
      starting what a run needs and what it may cost.
- [ ] **Multi-host guidance:** light entry files for the major agent
      hosts, all pointing to one source of truth (`AGENTS.md`) so
      instructions cannot drift between hosts.
- [ ] **Prompt gallery:** copy-ready prompts, each tied to a tested
      pipeline or explicitly labeled as planned, with its tier badge.

Exit gate: contracts validate in CI, handlers are bound to real
methods, and each supported host loads the same guidance.

## Phase 2 — Durable Runs, Approvals & Budget (`v0.20.x`)

Goal: a run is a durable, resumable, auditable object — not a
request that vanishes.

- [ ] **Run store** on the existing SQLite WAL database: runs, steps,
      checkpoints, and artifacts, with redaction before storage.
- [ ] **Pipeline runner:** start, advance, pause for approval,
      approve, resume, cancel, dry-run. A stopped run resumes after
      process restart from its last checkpoint.
- [ ] **Enforced approval gates:** a gated stage cannot be marked
      complete without recorded approval (who, when, what was shown).
- [ ] **Budget controls:** estimate before execution, reserve during,
      reconcile after; observe/warn/cap modes; per-action approval
      above a threshold.
- [ ] **Decision trail:** provider and workflow choices logged with
      alternatives considered and reasoning, persisted across stages.
- [ ] **Interfaces:** pipeline commands in CLI, pipeline tools in
      MCP, run endpoints in HTTP — same behavior, contract-tested.
- [ ] **Live run board:** the dashboard grows a runs workspace where
      stages, artifacts, decisions, and spend appear as the run
      progresses, with approve/resume/cancel actions.
- [ ] **Minimal evals:** synthetic scenarios proving approval gates,
      `PAUSED`-default behavior, secret non-leakage, and resume.

Exit gate: kill the process mid-run, restart, resume, and finish —
with the full decision and cost trail intact.

## Phase 3 — Connector Registry, Proof & Distribution (`v0.21.x`)

Goal: configured providers are discoverable and scored, and the
product carries public proof.

- [ ] **Connector registry:** every provider's status, capabilities,
      health, scope needs, and manual/API boundary in one place,
      surfaced in the dashboard.
- [ ] **Scored provider selection:** task fit, quality, reliability,
      cost, and latency scored per selection and written to the
      decision trail.
- [ ] **Remaining pipelines** (market research, Google Ads launch,
      Meta Ads audit, organic batch, reel production) added one at a
      time, each proven end to end before the next.
- [ ] **Evaluation harness:** evidence quality, workflow correctness,
      and approval/refusal behavior, with published results.
- [ ] **Public proof:** a real case study with defensible before/after
      numbers, reproducible example runs with their costs, and
      listings where agent tools are discovered.
- [ ] **Commercial packaging:** license tiers with price ranges and
      support boundaries, and a one-time installation package —
      install, configure providers, train the team, hand over working.

Exit gate: a prospective customer can verify value from public
evidence and know the cost and scope before first contact.

## Phase 4 — Desktop Studio (`v0.22.x`)

Goal: the studio as an installable desktop application, isolated from
the Python package so CLI and light-install users are unaffected.

- [ ] **Sidecar packaging decision first:** how the Python runtime is
      bundled for end users (size, signing, update path) is resolved
      and proven before the shell is built.
- [ ] **Desktop shell** (`desktop/`, Tauri v2): launches the runtime
      as a managed local sidecar on an ephemeral port with a
      per-session token, waits for a single ready signal, verifies
      health, and shuts the sidecar down cleanly on exit.
- [ ] **Strict shell policy:** navigation locked to the local runtime,
      least-privilege capabilities, no arbitrary shell access.
- [ ] **Installers** for Windows and macOS with a documented build
      guide.

Exit gate: install, launch, run a no-key pipeline, close — no orphan
processes, no manual Python setup.

## `v1.0.0` — Stable Agentic Marketing Studio

`v1.0.0` is declared by criteria, not by phase:

- [ ] Stable public runtime APIs with a compatibility and migration
      policy.
- [ ] Workspace lifecycle: repeatable setup, upgrade, backup,
      recovery, and local/self-hosted deployment profiles.
- [ ] Reference pipelines evaluated end to end with explicit
      capability boundaries.
- [ ] Operations readiness: observability, security disclosure
      process, release discipline, contributor onboarding.
- [ ] The desktop studio and the open runtime at feature parity for
      core workflows.

Agent-Marketer coordinates marketing capabilities; it does not replace
foundation models, agent hosts, ad platforms, CRMs, analytics, or the
human who owns the budget. No provider is called fully integrated
without tested official access and end-to-end verification.
