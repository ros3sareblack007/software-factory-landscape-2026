# Building the 2026 Agentic Software Factory

## Multi-agent orchestration, harness engineering, model routing, isolation, reliability, observability, and end-to-end SDLC

**Research date:** 15 July 2026  
**Prepared for:** Michail Varouchakis  
**Evidence base:** 50 current GitHub repositories, 23 high-signal YouTube videos, official model and framework documentation, release metadata, and three independent research workstreams  
**Status labels:** **Verified** = official docs/repository/release directly inspected; **Claimed** = project/vendor self-description; **Observed** = directly visible in an inspected demo or artifact; **Recommended** = synthesis in this report.

> **Executive verdict:** Build a thin, event-sourced control plane around strong coding-agent workers. Do not build a giant “agent framework.” The durable product is the work/evidence/policy system; models and worker harnesses should remain replaceable.

## The recommended shape

A best-in-class 2026 software factory should combine four things that many projects still conflate:

1. **A deterministic control plane** owns work-item state, leases, retries, approvals, budgets, policies, idempotency, and audit history.
2. **Agentic workers** own bounded reasoning tasks: investigate, plan, implement, review, test, and diagnose. They never become the source of truth for workflow state.
3. **An isolated execution plane** gives every implementation attempt its own branch/worktree and ephemeral sandbox, with explicit secrets, egress, CPU, memory, time, and artifact rules.
4. **An evidence plane** records traces, model calls, context manifests, commands, diffs, tests, policy decisions, review findings, deployment signals, and costs as one proof bundle.

This is the shared center of gravity across the most useful 2026 references:

- [OpenAI Symphony](https://github.com/openai/symphony) moves management from supervising an agent to managing work, and requires proof such as CI status, review feedback, complexity analysis, and walkthroughs before landing a PR. **Verified.**
- [StrongDM Attractor](https://github.com/strongdm/attractor) separates the factory specification, coding-agent loop specification, and unified LLM client specification. **Verified.**
- [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent) demonstrates that a roughly 100-line bash-only loop can remain highly competitive as models improve, with a linear history and stateless subprocess actions. **Verified.**
- [Factory’s 2026 architecture talk](https://www.youtube.com/watch?v=ow1we5PzK-o) describes orchestrator, worker, and validator roles; validation contracts; structured handoffs; role-specific model selection; and a deliberate preference for serial execution when context coupling is high. **Claimed in a first-party engineering talk; official chapter metadata inspected.**
- [OpenAI’s GPT-5.6 demo](https://www.youtube.com/watch?v=-MPGU2a67Ls) explicitly shows programmatic tool calling, subagents, a sandbox, parallel work, and reintegration into one polished result. **Observed from official description and chapters.**
- [Anthropic’s Fable 5 release](https://www.anthropic.com/news/claude-fable-5-mythos-5) reports materially longer autonomous work, millions-of-tokens focus, improved use of persistent file memory, stronger self-validation at higher effort, and less need for helper scaffolding. **Claimed in official release material.**

## What to build first

The minimal v1 is intentionally small:

- one `work_items` table;
- one append-only `events` table;
- one `attempts` table with lease fencing;
- one `artifacts`/`evidence` table;
- one policy-based model router;
- one coding-agent adapter;
- git worktree plus container isolation;
- a planner → implementer → verifier sequence;
- GitHub PR/Checks integration;
- OpenTelemetry spans and a simple operator UI;
- human approval before merge and deployment.

Do **not** start with a visual DAG builder, marketplace, self-learning router, vector-memory layer, agent social graph, custom protocol, microVM control plane, or twenty specialist personas. Each can be added behind an interface after a measured need appears.

## Ten non-negotiable design decisions

1. **Artifacts over conversation.** Plans, acceptance contracts, diffs, tests, and decisions are durable artifacts; chat is transient execution detail.
2. **One source of workflow truth.** The control-plane database—not the model transcript, tmux pane, task board, or GitHub label—owns state.
3. **Serial by default, parallel by proof.** Parallelize only work packages with explicit independence, file ownership, and merge contracts.
4. **One attempt, one branch, one worktree, one sandbox.** Never let concurrent workers share a mutable checkout.
5. **Validation contracts before implementation.** Every task must define what evidence will count as done.
6. **Model routing is policy first.** Use deterministic role/complexity/risk/budget rules; let learned routing come later.
7. **Context is a manifest, not a dump.** Every run receives an explicit budgeted set of files, summaries, constraints, and prior artifacts.
8. **At-least-once execution, effectively-once effects.** Retries are normal; external effects need idempotency keys, confirmation, and reconciliation.
9. **Audit business events and model traces separately, then correlate them.** LLM observability is not a substitute for an immutable operational ledger.
10. **The platform improves by replacing components.** Worker, model, router, sandbox, evaluator, and workflow engine are ports, not foundations.

## Research method and limits

The repository inventory was collected through the live GitHub API on 15 July 2026, including repository URL, stars, forks, primary language, license metadata, latest detectable release, and last push. Popularity is included only as ecosystem context; it is not a quality score. Official READMEs were downloaded and inspected for the strongest candidates.

YouTube research used live search and `yt-dlp` metadata for titles, channels, dates, descriptions, chapters, and URLs. The YouTube transcript API rejected transcript retrieval from the cloud IP. Therefore this report quotes no unavailable transcript text; timestamped statements come only from official video descriptions/chapter metadata unless explicitly labeled otherwise.

No claim that a project was “built for GPT-5.6 Sol or Fable 5” is made merely because it was updated after those releases. The report distinguishes:

- **post-release activity** (a repository had commits/releases after the model release);
- **documented adoption** (the project names or configures the model/capability);
- **model-era architectural fit** (the design benefits from stronger long-horizon models, even if it predates them).

The goal is not a literally exhaustive list of every agent repository. GitHub contains thousands of small wrappers and demos. The report covers a broad 50-repository evidence set and gives deeper treatment to 33 projects that represent distinct architectures or reusable primitives.

---

# What the GPT-5.6 Sol / Fable 5 generation changes

## The factory can get thinner, while the control plane must get stricter

The newest models do not eliminate orchestration. They change **where orchestration belongs**. More task planning, tool choice, debugging, and adaptation can be delegated to the model; safety, isolation, state transitions, budgets, side-effect semantics, and evidence acceptance should become more deterministic.

### 1. Minimal harnesses are now a serious baseline

[mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent) explicitly attributes its radical simplification to stronger language models. Its default agent has only bash, a linear history, and independent `subprocess.run` actions; it supports multiple sandbox technologies and many models through LiteLLM-compatible gateways. Its maintainers argue that custom tool surfaces and elaborate history processors are often unnecessary for current models. **Verified.**

This is the strongest anti-bloat lesson in the landscape: start with a thin loop and add structure around **work**, **evidence**, and **policy**, not around speculative agent cognition.

### 2. Programmatic tool calling and subagents move into the model’s native operating style

OpenAI’s official [Meet GPT-5.6](https://www.youtube.com/watch?v=-MPGU2a67Ls) demo describes the model building and iteratively improving a complete game with programmatic tool calling, Max Reasoning, subagents, sandbox processing, parallel work, and reintegration. The official [GPT-5.6 Sol model page](https://developers.openai.com/api/docs/models/gpt-5.6-sol) lists a 1,050,000-token context window and 128,000 maximum output tokens. **Verified official sources.**

Implication: the factory should expose a small number of powerful, composable tools and let the model write local programs to transform large tool results. Do not force every data operation through a bespoke tool call. But programmatic execution must occur in a constrained sandbox with output quotas and provenance.

### 3. Long-horizon work is credible enough to design for—but not to trust blindly

Anthropic reports that [Claude Fable 5](https://www.anthropic.com/news/claude-fable-5-mythos-5) can remain focused across millions of tokens, improve through persistent file-based notes, and handle longer autonomous tasks than prior Claude models. Its official launch video says it can stay with complex tasks for days. **Claimed in official release materials.**

This justifies:

- multi-hour and multi-day attempt leases;
- file-based working memory inside a run;
- checkpoint/resume contracts;
- periodic evidence emission;
- bounded self-review loops;
- operator interventions without discarding the attempt.

It does **not** justify an endlessly growing transcript. Long context is still expensive, attention remains finite, and irrelevant instructions can reduce quality. Context must remain curated.

### 4. Vision and computer use reduce bespoke helper scaffolding

Anthropic’s release material contrasts Fable 5 completing a vision-only game environment with earlier models that needed a complex helper harness. **Claimed.** The broader lesson is not “remove tools”; it is “do not pre-build tools the model no longer needs.” Keep the tool surface empirical. If screenshot plus generic computer control works reliably, a domain-specific parser may be unnecessary. If a safety-critical decision depends on exact state, a structured API remains preferable.

### 5. Reasoning effort becomes a routable resource

The newest model families expose meaningful effort/cost/latency trade-offs. The architecture should treat model and reasoning effort as separate routing dimensions:

- **low effort / cheap model:** classification, metadata extraction, straightforward edits, formatting;
- **medium effort / balanced model:** implementation, test repair, normal code review;
- **high or maximum effort / frontier model:** ambiguous architecture, incident diagnosis, cross-repository migration, adversarial verification, security-sensitive changes.

[Oh My Codex](https://github.com/Yeachan-Heo/oh-my-codex) exposes reasoning profiles, model/environment routing, durable goals, and a warning against loading a large catalog of skills; [Oh My Claude Code](https://github.com/Yeachan-Heo/oh-my-claudecode) publishes role/model compatibility and cost-aware routing claims. **Verified project documentation; cost-saving percentages remain project claims.**

### 6. Better models amplify good harnesses more than they rescue bad systems

[OpenAI Symphony](https://github.com/openai/symphony) says it works best in repositories that have adopted harness engineering. [Matt Pocock’s 2026 AI Engineer workshop](https://www.youtube.com/watch?v=-QFHIoCo-Ko) structures the lifecycle as research/prototyping, a “grill” session, PRD, thin tracer-bullet issues, TDD implementation, human review, deployment, monitoring, and codebase design for agent effectiveness. **Verified repository and official video metadata.**

The compounding assets are therefore:

- fast deterministic setup;
- clear repository instructions;
- hermetic tests;
- machine-readable acceptance checks;
- typed interfaces;
- small modules and explicit ownership;
- reproducible fixtures;
- lint/type/security commands that agents can run;
- issue templates that carry constraints and evidence requirements.

### 7. Reliability shifts from “can it code?” to “can we prove and govern the result?”

The hard problem is no longer generating a plausible patch. It is knowing whether the patch is correct, safe, reviewable, deployable, and reversible. Factory’s 2026 talk emphasizes validation contracts, dedicated validators, structured handoffs, and mission control. OpenHands’ [Stop Shipping Slop](https://www.youtube.com/watch?v=y60vYnBAvBI) session centers testing and feedback loops; its official description states the key takeaway directly: tell the agent how to test. **Verified official video descriptions/chapters.**

The factory should spend more engineering effort on:

- acceptance-contract generation;
- independent verification;
- evidence quality;
- invariant checks;
- rollback readiness;
- production signals;
- post-merge and post-deploy monitoring;

than on adding more agent personas.

## Capabilities newly practical in this generation

The following are now practical enough to make first-class, though still gated:

1. **Long-running repository migrations** with periodic checkpoints and invariant suites.
2. **Parallel independent workstreams** in separate worktrees/sandboxes, coordinated by an artifact-level plan.
3. **Agent-generated micro-tools** inside a sandbox for one task rather than permanent platform code.
4. **Cross-modal QA** that reads screenshots, browser state, logs, test output, and code together.
5. **Role-specific model routing** where an expensive model plans or judges and cheaper models execute bounded steps.
6. **Autonomous repair loops** bounded by attempt/time/cost budgets and regression tests.
7. **Asynchronous phone-first supervision**: the human reviews plans, evidence, diffs, and exceptions rather than watching terminal tokens.
8. **Factory-level continuous improvement** from trace/eval datasets, prompt versions, failure taxonomies, and acceptance outcomes.

## What is still not solved

- Models remain jagged: a system can succeed at a large migration and fail at a simple environment assumption.
- Long context can preserve mistakes as effectively as it preserves insight.
- Multi-agent debate can multiply correlated errors.
- Parallel branches create merge, dependency, and ownership hazards.
- LLM self-evaluation is not independent evidence.
- Tool permission systems do not automatically provide sandbox isolation.
- A successful test suite can still encode the wrong acceptance contract.
- “Durable workflow” inside an agent library is not automatically equivalent to crash-safe side effects across GitHub, cloud deployments, billing, or messaging systems.

The architecture must therefore assume that every agent attempt can stop, repeat, contradict itself, exceed budget, produce an incomplete artifact, or report success incorrectly.

---

# Landscape map: seven layers, not one market

The phrase “multi-agent framework” hides several distinct products. Choosing one framework to supply every layer creates lock-in and bloat. The useful landscape is a stack.

## Layer 1 — Coding-agent workers

These are interactive or programmatic agents that inspect and change repositories:

- [Claude Code / Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python)
- [OpenAI Codex and OpenAI Agents SDK](https://github.com/openai/openai-agents-python)
- [OpenCode](https://github.com/anomalyco/opencode)
- [Cline](https://github.com/cline/cline)
- [Roo Code](https://github.com/RooCodeInc/Roo-Code)
- [Aider](https://github.com/Aider-AI/aider)
- [Continue](https://github.com/continuedev/continue)
- [SWE-agent](https://github.com/SWE-agent/SWE-agent) and [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent)

**Use them as replaceable executors.** Their job is to produce bounded artifacts and evidence, not to own the factory state machine.

## Layer 2 — Agent and workflow frameworks

These provide reusable agent, tool, handoff, graph, memory, and human-interrupt primitives:

- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python)
- [Google ADK 2.0](https://github.com/google/adk-python)
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework)
- [LangGraph](https://github.com/langchain-ai/langgraph)
- [CrewAI](https://github.com/crewAIInc/crewAI)
- [AG2](https://github.com/ag2ai/ag2)
- [AutoGen](https://github.com/microsoft/autogen) — now in maintenance mode; Microsoft directs new users to Agent Framework
- [Semantic Kernel](https://github.com/microsoft/semantic-kernel)
- [Agency Swarm](https://github.com/VRSEN/agency-swarm)
- [Swarms](https://github.com/kyegomez/swarms)

**Adopt only the lowest layer that saves real work.** A thin in-house state machine plus one agent SDK is often enough.

## Layer 3 — Coding orchestration and operator runtimes

These coordinate multiple coding sessions or add durable workflow around a coding agent:

- [Oh My Codex](https://github.com/Yeachan-Heo/oh-my-codex)
- [Oh My Claude Code](https://github.com/Yeachan-Heo/oh-my-claudecode)
- [Vibe Kanban](https://github.com/BloopAI/vibe-kanban)
- [OpenHands Agent Canvas](https://github.com/OpenHands/OpenHands)
- [Overstory](https://github.com/jayminwest/overstory)
- [agent-flow](https://github.com/patoles/agent-flow)
- [Shannon](https://github.com/Kocoro-lab/Shannon)
- [Edict](https://github.com/cft0808/edict)
- [RuFlo](https://github.com/ruvnet/ruflo)

These contain practical ideas—worktrees, durable ledgers, HUDs, team fan-out, resumable missions, state dashboards—but also the greatest risk of orchestration theater and feature accumulation.

## Layer 4 — Software-factory references and products

- [OpenAI Symphony](https://github.com/openai/symphony): normative spec plus experimental Elixir implementation; work board → isolated Codex runs → proof → accepted/landed PR.
- [StrongDM Attractor](https://github.com/strongdm/attractor): NLSpecs for a factory, coding loop, and unified model client.
- [Factory AI](https://github.com/Factory-AI/factory): commercial agent-native development platform across CLI, web, collaboration tools, issue trackers, mobile, SDKs, and GitHub Actions.
- [MetaGPT](https://github.com/FoundationAgents/MetaGPT) and [ChatDev](https://github.com/OpenBMB/ChatDev): influential “software company” simulations with staged roles and artifacts.

The modern design trend is away from simulated organizations and toward **work items, isolated executions, validation contracts, and evidence**.

## Layer 5 — Durable workflow infrastructure

- [Temporal](https://github.com/temporalio/sdk-python)
- [Prefect](https://github.com/PrefectHQ/prefect)
- [Dagster](https://github.com/dagster-io/dagster)
- Kubernetes Jobs/Argo-style execution where cloud-native infrastructure already exists

Temporal’s Python SDK describes distributed, durable, highly available execution for long-running business logic and now advertises an OpenAI Agents SDK integration. **Verified.** Use a durable engine when jobs survive process/node restarts, wait on humans or external systems, or make side effects across services. Do not introduce it merely to run a three-step local loop.

## Layer 6 — Sandbox and workspace infrastructure

- [E2B](https://github.com/e2b-dev/E2B): managed/open-source isolated cloud sandboxes with Python and JavaScript SDKs.
- [Daytona](https://github.com/daytonaio/daytona): rich sandbox concepts, snapshots, audit logs, egress/network controls, and OTel; however its public repository states that core development moved private and the repository became unmaintained in June 2026.
- [Firecracker](https://github.com/firecracker-microvm/firecracker): microVM primitive; excellent substrate, poor v1 DIY choice.
- Docker/Podman/Kubernetes Jobs: pragmatic defaults when tenant and threat model allow.
- Git worktrees: code-level concurrency boundary; not a security boundary.

A production factory usually needs both **worktree isolation** and **runtime isolation**.

## Layer 7 — Observability, evaluation, protocols, and policy

- [Arize Phoenix](https://github.com/Arize-ai/phoenix): OpenTelemetry/OpenInference tracing, datasets, experiments, prompt management, evals, and broad framework integrations.
- [Langfuse](https://github.com/langfuse/langfuse): traces, prompt versions, datasets, experiments, evaluations, and self-hosting.
- [Model Context Protocol](https://github.com/modelcontextprotocol/specification): tool/resource/prompt interoperability.
- [Agent2Agent](https://github.com/a2aproject/A2A): synchronous, streaming, and asynchronous inter-agent task exchange.
- OpenTelemetry: common trace/metric/log transport.
- OPA/Cedar or a smaller policy service: deterministic permissions and risk decisions.
- GitHub Actions/Checks: source-control-native gates and review evidence.

Protocols and observability products are adapters, not the business state machine.

# The strongest reference implementations and what to borrow

## 1. OpenAI Symphony — the closest public factory specification

**Borrow:** work-item monitoring, isolated autonomous runs, harness engineering, proof-of-work artifacts, safe PR landing, and management at the work level rather than token level.

**Do not copy blindly:** it is explicitly an engineering preview for trusted environments. The public README does not establish a complete tenant-security, disaster-recovery, or external-side-effect contract.

## 2. StrongDM Attractor — specification decomposition

**Borrow:** separate specifications for factory orchestration, coding-agent loop, and unified LLM client. This prevents the orchestration layer from inheriting one agent’s or provider’s assumptions.

**Do not copy blindly:** it is a buildable blueprint, not a running product.

## 3. mini-SWE-agent — the anti-bloat baseline

**Borrow:** bash-only worker interface, linear inspectable history, stateless command execution, swappable environment, and benchmark-first culture.

**Do not copy blindly:** a baseline worker does not provide durable workflow, policy, GitHub integration, approval, or production observability.

## 4. OpenHands Agent Canvas + SDK — control plane / agent server split

**Borrow:** a frontend that can switch among local, remote, Docker, VM, cloud, OpenHands, Claude Code, Codex, and ACP-compatible backends; an Agent Server API; automation triggered by schedules or webhooks; local and ephemeral workspaces.

**Do not copy blindly:** unsandboxed operation has full filesystem access, and the project architecture is moving across repositories.

## 5. OpenAI Agents SDK — small modern primitives

**Borrow:** agents, sandbox agents, agents-as-tools/handoffs, guardrails, HITL, sessions, and built-in tracing. The SDK explicitly supports container-oriented long-horizon workers.

**Do not copy blindly:** provider-agnostic SDK support does not supply durable work-item semantics, branch ownership, acceptance contracts, or deployment reconciliation.

## 6. Claude Agent SDK — deterministic hooks around a powerful worker

**Borrow:** explicit allowed/disallowed tools, permission callbacks, pre-tool hooks, custom in-process MCP tools, bidirectional event streams, and the ability to bundle the coding agent behind an SDK.

**Do not copy blindly:** a working-directory setting is not a security boundary. Put the SDK inside your sandbox and secrets broker.

## 7. Google ADK 2.0 — deterministic graphs plus Task API

**Borrow:** explicit Agent versus Workflow primitives; graph routing, fan-out/fan-in, loops, retry, dynamic nodes, nested workflows, state, HITL; and structured agent-to-agent task delegation.

**Do not copy blindly:** the feature surface is already broad. Use it if its runtime semantics match your needs; do not merely wrap your own state machine in a second one.

## 8. Microsoft Agent Framework — enterprise operations posture

**Borrow:** checkpointing, restartability, time travel, middleware, OTel, provider flexibility, declarative/versioned agents, Python/.NET support, hosting and end-to-end samples.

**Do not copy blindly:** Azure/Foundry integration is useful but creates gravity. Keep your internal work and event contracts cloud-neutral.

## 9. LangGraph — durable stateful agent workflows

**Borrow:** durable graph execution, interrupts, state inspection/modification, short/long memory, subgraphs, and production tracing/evaluation patterns.

**Do not copy blindly:** for a coding factory with a narrow lifecycle, an explicit domain state machine may be easier to audit than a generic graph.

## 10. CrewAI — autonomy inside deterministic flows

**Borrow:** the conceptual split between role-based autonomous “Crews” and event-driven “Flows” with structured state, routing, human input, checkpointing, and ordinary Python logic.

**Do not copy blindly:** verbose role/backstory prompts can become legacy scaffolding as models strengthen. Define capabilities, contracts, tools, and evidence—not fictional org charts.

## 11. Temporal — durable side-effect backbone

**Borrow:** replayable workflow decisions, retried activities, child workflows, signals, updates, cancellation, heartbeats, time-skipping tests, and OTel.

**Do not copy blindly:** it is infrastructure, not an agent framework. It adds a server, worker model, deterministic-code constraints, and operational expertise.

## 12. OMX — practical operator workflow and context discipline

**Borrow:** clarify → approve plan → durable goals; named worktrees; 2–5 relevant skills by default; run ledgers; real runtime smoke tests; resumable missions; preserved preflight context; over-orchestration warnings.

**Do not copy blindly:** bypassing approvals/sandbox is suitable only inside a trusted isolated environment. tmux team execution is an implementation detail, not a universal factory architecture.

## 13. Phoenix or Langfuse — the evidence improvement loop

**Borrow:** prompt/model/version traces, datasets from real failures, experiments, evaluations, and vendor-neutral instrumentation. Phoenix’s OTel/OpenInference posture is especially attractive when the factory already standardizes on OpenTelemetry; Langfuse provides a strong integrated prompt/dataset/eval product.

**Do not copy blindly:** neither replaces an immutable audit event ledger for leases, policies, approvals, Git commits, deployments, or external effects.

## 14. E2B / Firecracker / Daytona concepts — execution-plane boundaries

**Borrow:** narrow sandbox lifecycle APIs, templates/snapshots, filesystem/process operations, egress controls, log streaming, and strong isolation.

**Do not copy blindly:** do not build a microVM platform for v1. Prefer a managed sandbox or Kubernetes/Docker boundary and revisit when threat model, scale, or unit economics demand it. Treat Daytona’s public repository as unmaintained after June 2026.

## 15. MetaGPT and ChatDev — artifact phases, not role theater

**Borrow:** explicit phase artifacts, review steps, requirements-to-code traceability, and named handoff contracts.

**Do not copy blindly:** simulated departments and long inter-agent conversations are expensive and difficult to audit. Modern frontier models usually need fewer personas and stronger objective contracts.

---

# Recommended reference architecture

## Architecture thesis

Build a **modular monolith control plane** first, plus separately scalable workers and sandboxes. Use an append-only event ledger for audit, a relational projection for queries, object storage for large artifacts, OpenTelemetry for execution traces, and GitHub as the code-review surface. Split services only when load, security, or ownership boundaries justify it.

![Recommended software-factory reference architecture](assets/reference-architecture.png)

*Figure 1. Recommended v1 architecture. The control plane owns durable work, policy, leases, context, and evidence acceptance; coding agents and sandbox providers remain replaceable.*

## Logical layers

```text
┌──────────────────────────────────────────────────────────────────────────┐
│ Experience plane                                                        │
│ Web/mobile inbox • Slack/Teams • Linear/Jira • GitHub App • CLI         │
└────────────────────────────────┬─────────────────────────────────────────┘
                                 │ commands / approvals / webhooks
┌────────────────────────────────▼─────────────────────────────────────────┐
│ Factory control plane (source of truth)                                  │
│ Intake • triage • policy • state machine • scheduler • leases • budgets │
│ model router • context builder • evidence acceptance • reconciliation   │
└───────────────┬─────────────────────┬─────────────────────┬──────────────┘
                │ work leases          │ append events       │ artifacts
┌───────────────▼──────────────┐  ┌───▼────────────────┐  ┌─▼─────────────┐
│ Agent adapters              │  │ Postgres           │  │ Object store  │
│ Codex • Claude • OpenHands  │  │ event log + views  │  │ logs, videos, │
│ OpenCode • mini-SWE         │  │ approvals, costs   │  │ bundles, SBOM │
└───────────────┬──────────────┘  └────────────────────┘  └───────────────┘
                │ starts attempt with context manifest + acceptance contract
┌───────────────▼──────────────────────────────────────────────────────────┐
│ Execution plane                                                         │
│ one branch + one worktree + one sandbox per attempt                     │
│ secrets broker • egress policy • CPU/RAM/time quotas • cache proxy      │
│ terminal/files/browser/test runners • checkpoint emitter                │
└───────────────┬──────────────────────────────────────────────────────────┘
                │ diff + test + review + artifact evidence
┌───────────────▼──────────────────────────────────────────────────────────┐
│ Verification and delivery plane                                         │
│ unit/integration/e2e • type/lint/security/license • reviewer agents     │
│ GitHub Checks/PR • preview env • canary • rollout • rollback • monitor  │
└───────────────┬──────────────────────────────────────────────────────────┘
                │ traces / metrics / logs / outcomes
┌───────────────▼──────────────────────────────────────────────────────────┐
│ Evidence and improvement plane                                          │
│ OpenTelemetry • Phoenix/Langfuse • eval datasets • failure taxonomy     │
│ prompt/model/harness versions • cost/latency/quality analytics          │
└──────────────────────────────────────────────────────────────────────────┘
```

## Control-plane modules

### 1. Intake and normalization

Accept GitHub issues, Linear/Jira tickets, chat commands, incidents, dependency alerts, and scheduled maintenance. Normalize them into one `WorkItem` schema. Store the raw source payload as an artifact and a canonical hash to deduplicate webhooks.

### 2. Triage and risk policy

Classify work by type, repository, component, risk, reversibility, data sensitivity, expected verification, and human-approval requirements. Triage may use an LLM, but policy decisions are deterministic and versioned.

Examples:

- documentation-only → low risk, auto-PR allowed;
- dependency patch with green full CI → medium risk, human merge;
- authentication, authorization, billing, migration, data deletion, secrets, or infrastructure → high risk, frontier planner + security reviewer + mandatory human approval;
- production deployment → policy-controlled environment and change window.

### 3. Planner and decomposition service

The planner creates a versioned `Plan` containing:

- goal and non-goals;
- assumptions and open questions;
- architecture decisions;
- thin vertical work packages;
- dependency DAG;
- file/component ownership hints;
- acceptance contract for each package;
- integration/merge plan;
- expected cost/time range;
- escalation conditions.

The control plane validates plan schema and policy before execution. A model cannot create arbitrary hidden tasks.

### 4. Scheduler and lease manager

The scheduler starts only `READY` packages whose dependencies are satisfied and whose isolation resources are available. An attempt acquires a time-bounded lease with a fencing token. Every checkpoint and effect carries that token; stale workers cannot commit state after replacement.

### 5. Model router

The router combines role, complexity, risk, modality, context size, tool requirements, latency target, budget, provider health, residency policy, and evaluation history. It emits a route decision with rationale and policy version. The worker may request escalation, but cannot silently change route or cost class.

### 6. Context builder

The context builder creates a signed `ContextManifest`, not a monolithic prompt. It contains:

- objective and acceptance contract;
- repository instructions and relevant ADRs;
- exact file selections or repository-map references;
- prior plan/review/test artifacts;
- dependency outputs;
- constraints, permissions, and budgets;
- secrets handles, never raw secrets;
- tool capability list;
- context budget and compaction rules;
- hashes/versions for reproducibility.

### 7. Agent adapter interface

Every worker adapter implements the same lifecycle:

```text
prepare(attempt, sandbox, context_manifest)
start() -> stream of normalized events
intervene(message | policy_update)
checkpoint() -> checkpoint artifact
cancel(reason)
collect() -> result + evidence bundle
```

Adapter events normalize model messages, tool calls, commands, file changes, token/cost usage, progress, questions, and errors. Provider-native details remain attached but do not leak into domain state.

### 8. Evidence acceptance

A verifier evaluates the evidence bundle against the acceptance contract. It does not trust the implementer’s “done” statement. It checks:

- requested behavior;
- test commands and results;
- expected files/diffs;
- static/security/license gates;
- review findings resolved or waived;
- change scope and forbidden paths;
- artifact provenance;
- environment and commit hashes;
- deployment/preview evidence where required.

### 9. Reconciliation

A periodic reconciler repairs drift between the factory database, GitHub, task trackers, workflow engine, sandboxes, and deployment platform. It detects orphan attempts, stale leases, missing PRs, duplicate effects, jobs that finished without a terminal event, and “green” checks attached to the wrong commit.

## Storage design

### Postgres

Use Postgres for work items, attempts, state transitions, leases, budgets, approvals, policy decisions, routes, evidence metadata, and immutable events. A transactional outbox publishes events to workers and integrations. This mirrors the reliable event/outbox ideas visible in emerging projects such as [Edict](https://github.com/cft0808/edict), but the domain contract should be independently specified and tested.

### Object storage

Store large or immutable artifacts by content hash:

- context bundles;
- logs and command output;
- test reports;
- screenshots/videos;
- patches and source snapshots;
- SBOMs and security reports;
- deployment manifests;
- generated documentation.

Database records store hashes, media type, size, provenance, retention, and redaction status.

### Git

Git is the code lineage system, not the workflow database. Record repository, base commit, branch, worktree, produced commit, PR, and merge commit on every attempt.

### OpenTelemetry plus an AI observability backend

Emit a trace rooted at `work_item_id`, with attempt, step, model, tool, command, test, policy, and deployment spans. Store high-cardinality operational truth in the factory database and rich model/tool traces in Phoenix or Langfuse. Link them by stable IDs.

## Why a modular monolith first

A modular monolith can provide:

- one transaction for state change plus outbox;
- one migration path;
- one operator deployment;
- clear package boundaries;
- easy local debugging;
- fewer partial-failure combinations.

Scale workers and sandboxes separately. Extract the scheduler, artifact service, or policy service only when measured contention, blast radius, or organizational ownership makes the split valuable.

---

# Smart work breakdown, context engineering, and model routing

## Work breakdown: fewer agents, better contracts

The planner should optimize for **minimal complete decomposition**, not maximum fan-out. A good plan is the smallest set of work packages that creates clear ownership and independent verification.

### Decomposition algorithm

1. **Restate outcome and non-goals.** Identify what observable behavior changes.
2. **Map the change surface.** Repositories, services, schemas, APIs, UI, tests, infra, docs, migration, rollout.
3. **Find vertical slices.** Each slice should deliver or prove an observable increment, not merely “backend,” “frontend,” or “tests.”
4. **Extract hard dependencies.** Schema before dependent code; contract fixture before parallel client/server work; feature flag before rollout.
5. **Assign ownership boundaries.** Prefer disjoint components/files. If packages must edit the same core files, keep them serial or use one owner.
6. **Write validation contracts.** Specify commands, invariants, scenarios, screenshots, performance bounds, and forbidden regressions.
7. **Choose execution mode.** Single agent, sequential specialists, or parallel workers.
8. **Set stop/escalation rules.** Missing requirement, repeated test failure, security-sensitive discovery, cost threshold, merge conflict, unexpected production dependency.

### Parallelization decision

Parallelize only when all are true:

- package outputs can be represented as explicit artifacts or contracts;
- each package can be validated independently;
- mutable file/component ownership is mostly disjoint;
- dependency graph has no hidden information loop;
- merge order and integration test are known;
- parallel speedup exceeds coordination overhead.

Otherwise use serial execution. This aligns with Factory’s 2026 talk, which argues for serial execution over naive parallelism when shared context is the limiting resource.

### Recommended execution patterns

| Pattern | Use when | Avoid when |
|---|---|---|
| Single owner + self-check | Small, reversible, well-tested change | Independent review is policy-required |
| Planner → implementer → verifier | Default meaningful feature/bug | Task is trivial |
| Researcher → planner → implementer → verifier | Unknown library/API/architecture | Research can be resolved deterministically from local docs |
| Parallel implementers + serial integrator | Disjoint vertical slices with stable contracts | Shared core files or unsettled architecture |
| Competing proposals + judge | High-impact architecture with real alternatives | Routine implementation; creates unnecessary token cost |
| Repair loop | Clear failing tests and bounded patch scope | Acceptance contract is wrong or environment is broken |
| Human checkpoint | Irreversible, regulated, security-sensitive, or product-ambiguous decision | Low-risk reversible work with strong gates |

## Validation contracts

Every executable work package should have a machine-readable contract:

```yaml
objective: "Refresh tokens remain one-time-use during concurrent requests"
non_goals:
  - "No login UI redesign"
inputs:
  base_commit: "..."
  relevant_adrs: ["ADR-014"]
required_scenarios:
  - name: concurrent_refresh
    command: "pytest tests/auth/test_refresh_race.py -q"
    expected: pass
  - name: full_auth_suite
    command: "pytest tests/auth -q"
    expected: pass
invariants:
  - "A consumed refresh token cannot mint another access token"
  - "Existing sessions survive the deployment"
forbidden_changes:
  - "No plaintext token logging"
required_evidence:
  - test_report
  - diff_summary
  - security_review
approval: human_required
```

The verifier may add tests, but cannot silently weaken the contract. Contract changes are versioned decisions requiring the appropriate approval.

# Context engineering

## Context should be layered

### Layer A — durable repository guidance

- `AGENTS.md` or equivalent;
- coding conventions;
- test commands;
- architecture boundaries;
- security and data-handling rules;
- definition of done;
- common environment pitfalls.

OMX’s scoped `AGENTS.md` and OpenHands’ skills/plugins illustrate durable repository guidance. OMX explicitly warns that loading a large skill catalog is a context-budget and attention problem and recommends only 2–5 relevant skills by default. **Verified.**

### Layer B — task manifest

- objective/non-goals;
- acceptance contract;
- risk and approval policy;
- dependency artifacts;
- expected output schema;
- stop conditions.

### Layer C — retrieved code and documentation

Use a repository map, symbol graph, ownership data, recent related commits, and targeted search to select files. Do not stuff the whole repository into context simply because the window allows it.

### Layer D — working memory

Use files inside the attempt workspace:

- `plan.md`;
- `findings.md`;
- `decisions.jsonl`;
- `progress.json`;
- `test-results/`;
- `handoff.md`.

Fable 5’s official release reports increased benefit from persistent file-based memory in long-running tasks. This supports working files, but those files still need structure and lifecycle rules.

### Layer E — compacted trajectory

Keep recent interaction verbatim. Periodically compact older history into:

- decisions made;
- evidence gathered;
- commands and outcomes;
- unresolved questions;
- next actions;
- changed files;
- budget used.

Store both the raw trace and the compacted summary, with hashes and model/prompt version. Compaction is a view, not deletion of audit data.

## Handoff packet

Agent-to-agent communication should be a typed artifact rather than “read the whole chat”:

```json
{
  "from_role": "planner",
  "to_role": "implementer",
  "objective": "...",
  "acceptance_contract_id": "ac_...",
  "decisions": [{"id":"adr_...","summary":"..."}],
  "relevant_files": [{"path":"...","reason":"...","sha256":"..."}],
  "dependencies": [{"artifact_id":"...","status":"verified"}],
  "risks": ["..."],
  "open_questions": [],
  "forbidden_actions": ["..."],
  "budget": {"tokens": 180000, "wall_minutes": 45}
}
```

Factory’s talk emphasizes structured handoffs for long-term context; Google ADK 2.0 adds a structured Task API; OpenAI Agents SDK and Agency Swarm provide explicit handoffs/agents-as-tools. These converge on the same principle: pass a contract and artifacts, not personality prose.

## Prompt system

Version prompts as code and separate:

1. **Platform policy:** non-negotiable permissions, safety, audit, and effect rules.
2. **Role contract:** planner/implementer/verifier responsibilities and output schema.
3. **Repository guidance:** durable project rules.
4. **Task manifest:** current objective and acceptance.
5. **Dynamic context:** selected files and evidence.
6. **Runtime hints:** current budget, sandbox, tools, checkpoints.

Record prompt component versions and hashes on every model call. Use Phoenix or Langfuse for prompt experiments and datasets, but keep approved production prompt versions in the application/repository deployment process.

# Model routing

## Start with a policy table, not an autonomous router

A v1 router can be a pure function:

```text
route = f(role, risk, complexity, modality, context_size,
          required_tools, latency_slo, remaining_budget,
          provider_health, residency_policy, eval_version)
```

### Suggested policy

| Work | Default class | Escalate when |
|---|---|---|
| Intake classification / metadata | Small fast model, low effort | confidence below threshold or policy ambiguity |
| Targeted research / repository map | Fast tool-strong model | conflicting sources or large cross-repo scope |
| Routine implementation | Balanced coding model, medium effort | repeated failed verification or architectural ambiguity |
| Architecture / migration plan | Frontier reasoning model, high effort | competing high-risk options need independent critique |
| Independent code review | Different model family where practical | security/authorization/billing/data migration |
| UI visual QA | Vision-capable model | accessibility or product ambiguity |
| Security review | Frontier model + deterministic scanners | any critical finding or uncertain exploitability |
| Test repair loop | Balanced model, bounded attempts | same failure repeats or environment suspected |
| Final merge recommendation | Deterministic gates + strong judge summary | policy always requires human for high-risk changes |

## Router safeguards

- Route decisions are logged with rationale and policy version.
- A worker can request escalation with evidence; it cannot silently choose a more expensive model.
- Provider fallback cannot violate residency, retention, or model-approval policy.
- Context is rebuilt for the new model; do not blindly forward provider-specific hidden state.
- A cheaper model is not used as judge merely because it is cheap; judge calibration is measured per task class.
- Budget exhaustion produces `BLOCKED_BUDGET`, not a low-quality forced completion.

## Evaluation-driven routing later

After enough outcomes exist, maintain per-route statistics by task class:

- first-pass acceptance;
- verifier pass rate;
- human rework;
- escaped defects;
- latency;
- tokens and cost;
- retry count;
- incident severity;
- user satisfaction.

Use a constrained bandit or rules optimizer only inside policy-approved choices. Preserve a static fallback. Never let an opaque router trade security/compliance for benchmark score.

## Why role-specific model selection matters

Factory’s 2026 talk calls role-specific model selection a compounding advantage. The underlying reason is straightforward: planning, code generation, visual inspection, summarization, and adversarial review have different capability/latency/cost frontiers. The factory should route to the smallest sufficient intelligence while maintaining an explicit escalation path.

---

# Execution isolation and workspace engineering

## One attempt, one branch, one worktree, one sandbox

Use four nested boundaries:

1. **Work item:** product/business objective and lifecycle.
2. **Attempt:** one bounded execution with model, prompt, context, policy, budget, and lease.
3. **Git workspace:** one branch and worktree pinned to a base commit.
4. **Runtime sandbox:** one isolated filesystem/process/network environment.

A worktree prevents code collisions; it does not prevent data exfiltration, host modification, privilege abuse, or noisy-neighbor effects. A container improves process isolation; it is not always a sufficient tenant boundary. For untrusted multi-tenant execution, use a stronger managed sandbox or microVM-backed platform.

## Workspace lifecycle

```text
ALLOCATE → MATERIALIZE → PREPARE → RUN → CHECKPOINT* → FREEZE
        → VERIFY → PUBLISH_EVIDENCE → RETAIN/DESTROY
```

### Allocate

Create `attempt_id`, fencing token, branch name, worktree path, sandbox identity, quotas, egress profile, and expiration.

### Materialize

Checkout the exact base commit, initialize submodules/LFS if allowed, mount caches read-only where possible, and verify repository hash. Do not silently run from the latest default branch after planning.

### Prepare

Build or restore a pinned environment image. Run repository bootstrap and a baseline health check. If baseline tests already fail, record that before agent modification and either block or issue a scoped waiver.

### Run

Expose only approved tools. Stream normalized command/file/model events. Enforce wall time, CPU, memory, storage, process, output, and token limits.

### Checkpoint

Persist git state, working-memory artifacts, test status, compacted context, remaining budget, and next action. A checkpoint is valid only when the control plane acknowledges its fencing token.

### Freeze and verify

Stop mutating the implementation workspace before independent verification. Ideally run verification in a fresh environment against the produced commit so hidden process state and untracked dependencies cannot help the patch pass.

### Retain or destroy

Retain minimal evidence according to policy; destroy sandbox secrets and writable volumes. Long-lived debugging retention should be an explicit exception.

## Sandbox options

| Option | Best fit | Strengths | Limits |
|---|---|---|---|
| Local process + worktree | trusted single-user prototype | simplest and fastest | no security boundary |
| Docker/Podman | trusted team, controlled repos | reproducible, familiar, cheap | shared-kernel risk; daemon/socket hazards |
| Kubernetes Job | existing cluster and moderate scale | quotas, namespaces, scheduling, secrets integration | platform complexity; isolation depends on runtime/policy |
| Managed E2B-like sandbox | fast multi-tenant agent execution | narrow SDK, disposable environments, provider operation | cost, residency, egress and vendor dependence |
| MicroVM-backed platform | hostile/multi-tenant workloads | stronger kernel boundary | operational complexity |
| DIY Firecracker | sandbox infrastructure is core IP | maximum control | wrong v1 for most teams |

[OpenHands](https://github.com/OpenHands/OpenHands) supports local, Docker, VM, cloud, and remote agent backends. [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent) supports multiple environment mechanisms. [E2B](https://github.com/e2b-dev/E2B) exposes isolated cloud sandboxes by SDK. [Daytona](https://github.com/daytonaio/daytona) documents useful sandbox control-plane ideas but its public repository is no longer maintained as of June 2026. **Verified.**

## Minimum sandbox policy

- non-root user;
- read-only base image;
- writable workspace volume only;
- no host Docker socket;
- no broad cloud metadata access;
- default-deny egress with allowlisted package/API endpoints;
- short-lived scoped credentials delivered through a broker;
- repository-specific package mirror/cache;
- CPU, memory, disk, process, and wall-time quotas;
- stdout/stderr truncation with full output stored as an artifact if allowed;
- malware/security scanning for produced binaries;
- provenance for downloaded dependencies;
- explicit cleanup with reconciliation for leaked resources.

## Secrets

Do not inject a general-purpose long-lived GitHub token or cloud credential. A secrets broker should mint a short-lived capability for one attempt, repository, operation class, and expiry.

Examples:

- read source + open PR, but no direct push to protected branch;
- publish preview to one ephemeral environment, but no production deployment;
- query staging logs with redaction, but no customer-data export;
- retrieve a package from an approved registry, but no arbitrary outbound internet.

Log the secret handle, scope, policy, and issue/revoke events—not the secret value.

## Network and dependency policy

Agents frequently solve environment problems by downloading tools. Make that behavior controlled rather than impossible:

- allow approved registries through a caching proxy;
- pin lockfiles and verify hashes;
- record every new dependency and license;
- block arbitrary curl-pipe-shell patterns unless explicitly approved;
- provide preinstalled common tools in versioned images;
- let workers request a capability escalation with reason and expected command.

## Git and merge discipline

- branch name includes work item/attempt ID;
- base commit is immutable for the attempt;
- generated commits are signed or attested by the factory identity;
- force-push requires explicit policy;
- protected branches are never mounted as writable checkouts;
- integration happens through PR/merge queue;
- every check is bound to the exact commit SHA;
- stale checks are rejected after rebases;
- parallel package branches merge through a designated integration attempt.

OpenAI’s official [Codex multitasking video](https://www.youtube.com/watch?v=9ohXlkbXiM4) demonstrates worktrees for parallel delegation while the developer continues local work and then reviews/applies multiple PRs. OMX similarly recommends separate named worktrees for concurrent high-permission sessions and automatically gives team workers dedicated worktrees. **Verified official metadata and repository guidance.**

---

# Reliability and correctness engineering

## Reliability model

Assume:

- commands can run twice;
- workers can disappear after an external effect but before acknowledging it;
- models can report success when no artifact exists;
- a sandbox can finish while the control plane misses the callback;
- GitHub can accept a PR while the task tracker update fails;
- a verifier can be correlated with the implementer;
- CI can pass against the wrong commit;
- a retry can race the original attempt;
- an apparently deterministic tool can return environment-dependent output.

The factory is reliable when these failures are detected and reconciled without corrupting truth.

## Workflow semantics

### Idempotency

Every command that can create an external effect carries an idempotency key derived from work item, attempt, action type, and target. Integrations store provider IDs and reconcile before retrying.

### Leases and fencing

A worker receives a monotonically increasing fencing token. State updates, artifact publication, and privileged effects from stale tokens are rejected. Heartbeats extend leases but do not replace durable checkpoints.

### Transactional outbox

Commit domain-state change and an outbox row in one database transaction. A relay publishes the event at least once. Consumers deduplicate by event ID. Never update the work-item row and enqueue the worker in unrelated operations.

### Retries

Retry only classified transient failures. Use exponential backoff with jitter and a bounded attempt count. A model producing the same failing patch is not a transient infrastructure failure; route it to diagnosis or escalation.

### Reconciliation

Periodic reconciliation is mandatory because no webhook path is perfect. Compare desired and observed state across GitHub, sandbox provider, CI, task tracker, deployment platform, and workflow engine.

### Compensation and rollback

Do not pretend distributed side effects are one transaction. Define compensations:

- PR opened but ticket update failed → reconcile and attach existing PR;
- preview deployed but run cancelled → delete preview;
- production rollout failed → pause/rollback using deployment controller;
- comment posted twice → deduplicate if provider allows, otherwise record harmless duplicate;
- migration partially applied → execute migration-specific recovery, never generic “undo.”

## Quality gates

A high-quality factory uses a pyramid of increasingly expensive evidence.

### Gate 0 — Scope and policy

- task is authorized;
- repository and environment allowed;
- risk class assigned;
- acceptance contract valid;
- cost/time budget approved;
- required human checkpoints set.

### Gate 1 — Local deterministic checks

- formatting;
- lint;
- type checking;
- targeted unit tests;
- generated-file consistency;
- forbidden-file and secret scans.

### Gate 2 — Broader repository checks

- impacted integration tests;
- full test suite when feasible;
- dependency and license analysis;
- static security analysis;
- migration/schema checks;
- build/package reproducibility.

### Gate 3 — Independent review

A separate reviewer receives the task contract, diff, test evidence, and selected code context—but not the implementer’s persuasive narrative as the primary truth. Use a different model family for high-risk reviews when practical. The reviewer identifies requirement gaps, edge cases, security concerns, test weaknesses, and over-broad changes.

### Gate 4 — Preview and scenario validation

- deploy preview environment;
- run API/e2e/browser scenarios;
- visual/accessibility checks;
- performance smoke tests;
- telemetry/health checks;
- produce screenshots, videos, and machine-readable reports.

### Gate 5 — Human decision

Human review focuses on product intent, risk, architecture, unexplained evidence, and exceptions. The UI should summarize evidence but allow drill-down to raw commands, traces, and artifacts.

### Gate 6 — Post-merge and post-deploy

- verify merge commit;
- deploy via standard CI/CD;
- canary/feature flag;
- compare error, latency, saturation, business, and security signals;
- automatically halt or roll back within policy;
- attach production evidence to the work item.

## Validator design

Use validators with different failure modes:

1. **Deterministic validators:** tests, compilers, linters, scanners, schema checks.
2. **Structural validators:** expected files, API schemas, artifact hashes, dependency graph.
3. **Behavioral validators:** e2e scenarios, browser/computer tests, performance checks.
4. **LLM reviewers:** requirement interpretation, code reasoning, missing-case discovery.
5. **Human reviewers:** business intent, risk acceptance, ambiguous trade-offs.

An LLM judge never overrides a failing deterministic gate. A deterministic gate can be waived only through a recorded policy/approval decision.

## Verification independence

Independence is a gradient:

- same agent self-check: cheapest, most correlated;
- new context/new run of same model: somewhat better;
- different prompt/role: better, still model-correlated;
- different model family: stronger diversity;
- deterministic test/scanner: different mechanism;
- human/domain expert: strongest for ambiguous intent.

Choose the mix by risk. Do not use three nearly identical agents and call it independent consensus.

## Evaluation program

Maintain versioned datasets by task class:

- bug fixes;
- feature slices;
- refactors;
- migrations;
- dependency updates;
- security findings;
- UI changes;
- incident diagnosis;
- documentation.

Evaluate the entire trajectory, not only final text:

- acceptance pass;
- escaped regression;
- unnecessary diff size;
- test quality;
- security findings;
- tool errors;
- attempts/retries;
- time to first useful evidence;
- human rework;
- cost;
- rollback/incident outcome.

Phoenix and Langfuse both support versioned datasets, experiments, prompt/model comparison, tracing, and evaluations. Microsoft Agent Lightning offers a framework-neutral loop that can capture prompt/tool/reward spans and optimize agents. These are useful improvement components after a stable factory contract exists.

## Definition of done

A work item is `DONE` only when:

- requested outcome is accepted;
- required evidence is attached and verified;
- source change is merged to the intended branch;
- deployment state is known (deployed, intentionally deferred, or not applicable);
- post-deploy checks have passed when applicable;
- task tracker and GitHub agree;
- cost and lineage are recorded;
- sandbox and credentials are cleaned up;
- exceptions/waivers are explicit;
- no reconciler alert remains open.

---

# Observability, auditability, security, and governance

## Two ledgers, one correlation model

### Operational audit ledger

Append immutable domain events:

- work item created/updated;
- policy and route decision;
- plan/contract approved;
- attempt leased/started/heartbeated/checkpointed/ended;
- secret capability issued/revoked;
- sandbox created/destroyed;
- artifact published/verified/redacted;
- PR/check/review/merge event;
- deployment/rollback event;
- human approval/waiver;
- reconciliation finding and repair.

Each event includes actor, timestamp, tenant, correlation IDs, previous-state version, policy version, target, and content hash. Sensitive payloads live in governed artifact storage; the ledger records references and redaction state.

### Execution trace

Use OpenTelemetry spans for:

- model request/response metadata;
- prompt component hashes;
- context-manifest version and size;
- tool call;
- command;
- file operation summary;
- agent handoff;
- test/evaluator;
- queue/lease wait;
- sandbox provisioning;
- GitHub/API calls;
- deployment step.

Phoenix is built on OpenTelemetry/OpenInference and integrates with OpenAI Agents, Claude Agent SDK, LangGraph, Google ADK, CrewAI, AutoGen and others. Microsoft Agent Framework has built-in OTel. Temporal exposes metrics and OTel tracing. Langfuse provides integrated LLM traces, prompt management, datasets, experiments, and evaluations. **Verified.**

## Required trace attributes

```text
factory.tenant_id
factory.work_item_id
factory.plan_id
factory.work_package_id
factory.attempt_id
factory.fencing_token
factory.agent_adapter
factory.agent_version
factory.model_provider
factory.model
factory.reasoning_effort
factory.route_policy_version
factory.prompt_bundle_hash
factory.context_manifest_hash
factory.sandbox_id
factory.base_commit
factory.result_commit
factory.acceptance_contract_id
factory.cost_usd
factory.evidence_bundle_id
```

Avoid putting raw secrets, full source files, customer data, or unrestricted prompts into trace attributes. Use governed artifact references.

## Operator views

### Work inbox

Show objective, repository, risk, current state, owner/agent, elapsed time, cost, blockers, approvals, and next expected event.

### Attempt timeline

Correlate plan, model/tool activity, commands, file changes, checkpoints, tests, reviews, and interventions. Provide raw log access without forcing the operator to watch token streaming.

### Evidence view

Organize evidence by acceptance clause: what proves it, source, commit/environment, pass/fail, confidence, reviewer, and waiver.

### Fleet view

Show queue depth, active leases, sandbox utilization, route mix, cost, pass rate, retries, failure taxonomy, provider health, and reconciliation alerts.

### Audit view

Filter immutable events by work item, actor, policy, artifact, repository, environment, and date. Support export and retention policy.

## Metrics that matter

### Flow

- lead time from accepted to merged/deployed;
- queue and approval wait;
- attempt duration;
- work in progress;
- merge-conflict/rebase rate.

### Quality

- first-pass acceptance;
- verifier rejection rate;
- human-requested rework;
- escaped defect and rollback rate;
- flaky-test rate;
- acceptance-contract changes after implementation.

### Agent performance

- tool error rate;
- repeated-command rate;
- context-compaction count;
- escalation rate;
- stuck/timeout rate;
- evidence completeness;
- route success by task class.

### Economics

- cost per accepted work item;
- cost per task class/repository/model;
- cost of failed attempts;
- verification cost versus implementation cost;
- human minutes per accepted change;
- sandbox and CI resource cost.

A lower token bill with higher rework is not optimization.

## Threat model

Agents can:

- execute malicious repository instructions;
- exfiltrate secrets through tools or network;
- install compromised packages;
- modify CI or policy files;
- create persistence inside caches/artifacts;
- abuse cloud/GitHub privileges;
- follow prompt injection from issues, docs, logs, websites, or MCP servers;
- overwrite evidence;
- collude with or persuade a weak validator;
- cause denial of service through loops or resource use.

## Security architecture

### Identity

Use separate identities for control plane, worker, sandbox, GitHub App, CI, and deployment. Human approvals carry the human identity and authentication context.

### Authorization

Represent permissions as capabilities with repository, environment, tool, action, data-classification, and expiry constraints. Policy evaluation is deterministic and versioned.

### Prompt-injection boundary

Treat repository content, issues, webpages, tool output, MCP resources, logs, and generated files as untrusted data. Platform policy must state that only signed task/policy manifests authorize actions. Tool-output text cannot grant permissions.

### Tool governance

Maintain a registry with owner, version, schema, risk, required capabilities, data classes, egress, side effects, and audit behavior. MCP makes tools discoverable; it does not make them trusted. Docker’s MCP gateway and similar gateways are useful consolidation points, but the factory still needs allowlists and policy.

### Supply chain

- pinned images and dependencies;
- SBOM and provenance;
- signed worker/agent versions;
- protected prompt/policy repositories;
- review of skill/plugin/MCP changes;
- cache poisoning controls;
- secret scanning and artifact quarantine.

### Data governance

- classify repository/customer data;
- route only to approved providers/regions;
- define retention for prompts, traces, artifacts, and videos;
- redact before observability export;
- support legal hold and deletion policy;
- record model-provider data-handling configuration.

### Kill switches

Support per-attempt cancel, per-repository pause, provider disable, tool disable, environment freeze, tenant shutdown, and global merge/deploy stop. A kill switch must work even if the agent runtime is unresponsive.

## Human approval policy

Mandatory human approval should normally cover:

- authentication/authorization;
- secrets/cryptography;
- payment/billing;
- data migration/deletion;
- compliance or regulated logic;
- protected infrastructure/policy;
- public API breaking changes;
- production deployment above risk threshold;
- security finding waivers;
- expansion of permissions/egress;
- acceptance-contract weakening.

Approval UI must show exact commit, evidence, risk, unresolved findings, and effect—not merely “agent requests approval.”

---

# End-to-end agentic SDLC

The factory should support the whole lifecycle while preserving existing engineering systems. It should not replace GitHub, CI/CD, incident management, or product planning; it should connect them with durable evidence.

## 1. Demand and intake

Sources: product roadmap, customer feedback, incident, security alert, dependency update, support ticket, code-health scan, scheduled maintenance.

Factory outputs:

- normalized work item;
- source links and raw snapshot;
- deduplication/correlation;
- owner and repository candidates;
- initial risk/data classification;
- clarification questions.

Human gate: product intent when outcome is ambiguous.

## 2. Discovery and specification

Agents inspect repository, architecture docs, related issues/PRs, telemetry, and external documentation. They create:

- problem statement;
- current behavior and reproduction;
- desired behavior;
- constraints and non-goals;
- architecture options and ADRs;
- acceptance contract;
- rollout/rollback outline.

A “grill” or adversarial clarification step is valuable for ambiguous work. Matt Pocock’s 2026 workflow explicitly places a grill session before the PRD and issue slicing. **Verified official video chapters.**

## 3. Planning and work slicing

Create thin vertical packages, dependency DAG, ownership, estimates, route class, context plan, and verification plan. Reject plans that create parallel tasks without clear artifact contracts.

Human gate: architecture or scope approval above risk/size threshold.

## 4. Implementation

For each ready package:

- allocate branch/worktree/sandbox;
- provide signed context manifest and acceptance contract;
- run worker with bounded checkpoints;
- let agent create temporary local scripts/tools inside sandbox;
- capture commands, file changes, decisions, tests, and blockers;
- escalate only with evidence.

## 5. Independent verification

- clean-room checkout of produced commit;
- required deterministic checks;
- additional edge-case tests;
- security/dependency/license scans;
- reviewer agent;
- diff scope and architecture review;
- evidence completeness.

If verification fails, create a structured finding tied to acceptance clause and exact evidence. Do not send “please improve” as an unstructured chat turn.

## 6. Integration and pull request

Create/update PR with:

- objective and plan link;
- change summary;
- risk and rollout;
- test/evidence table;
- screenshots/video when relevant;
- unresolved findings or waivers;
- generated-by/agent/model/harness provenance;
- cost/time metadata where appropriate;
- exact base/result commits.

OpenAI Symphony’s demo description makes this proof-oriented PR flow explicit. Factory AI ships a GitHub Action for code reviews, security scans, and PR descriptions. **Verified.**

## 7. CI and merge queue

Standard CI remains authoritative. Agent-generated evidence supplements but does not bypass protected checks. Bind checks to commit SHA; invalidate after rebase. Use a merge queue for concurrency and rerun integration checks on the queue commit.

Human gate: code owner/risk policy.

## 8. Deployment

The factory requests deployment through existing pipelines. It does not directly improvise production commands.

- preview environment;
- staging scenario suite;
- canary/feature flag;
- progressive rollout;
- automated health gates;
- rollback action;
- change record.

External effects use idempotency and reconciliation.

## 9. Production verification

Attach deployment ID, release commit, metrics window, logs/traces, SLO comparison, security signals, business KPI, and rollback readiness. Mark done only after the required observation window.

## 10. Learning and maintenance

Turn outcomes into:

- eval dataset examples;
- failure taxonomy;
- improved repository harness;
- prompt/context change proposal;
- route-policy update;
- flaky-test or tooling issue;
- ADR/SOP update;
- cost and capacity model.

Do not let agents mutate production prompts, route policies, or evaluators automatically. Improvement proposals pass normal review and staged evaluation.

# Workflows by task type

## Bug fix

Reproduce → failing regression test → minimal fix → targeted/full checks → independent review → PR → deployment/monitoring.

## Feature

Clarify intent → PRD/contract → tracer slices → implement behind flag → e2e/visual/accessibility → human product review → staged rollout.

## Refactor

Define invariants → characterization tests → small migration slices → compatibility window → delete old path only after proof.

## Dependency update

Inventory/transitive impact → changelog/security research → lockfile update → build/test/license/SBOM → rollout. Low-risk updates may become highly automated after measured success.

## Data/schema migration

Backwards-compatible schema → dual-read/write if needed → backfill with checkpoints → validation/reconciliation → cutover → rollback/restore plan → cleanup. Mandatory human approval.

## Incident

Read-only diagnosis first → timeline and hypotheses → safe mitigations → human incident commander approval → execute through standard ops automation → validate → postmortem. Never let an unconstrained coding agent improvise in production.

## Security finding

Threat model → reproduce in isolated environment → patch → adversarial review → scanner/test evidence → disclosure/rollout policy. Use restricted context/providers as required.

# Repository harness engineering checklist

A factory-ready repository should provide:

- concise `AGENTS.md`/contribution instructions;
- one-command bootstrap;
- one-command targeted and full tests;
- deterministic fixtures and seeds;
- fast type/lint/unit feedback;
- architecture and ownership map;
- API/schema generation checks;
- migration test path;
- preview environment recipe;
- feature flags and rollback;
- security and dependency scans;
- machine-readable test reports;
- sample issues with acceptance contracts;
- forbidden paths and protected policy files;
- minimal, stable toolchain.

Repositories should be scored for harness readiness before the factory assigns large autonomous work. The right response to a weak repository is often to improve the harness first, not to add more agents.

---

# Core data model, state machine, APIs, and events

## Core entities

### WorkItem

The durable unit of requested value.

```text
id, tenant_id, source_type, source_id, repository_set,
title, objective, non_goals, task_type, risk_class,
data_classification, priority, state, version,
owner, created_at, updated_at
```

### Plan

Versioned decomposition and architecture.

```text
id, work_item_id, version, status, goal, assumptions,
open_questions, decisions, dependency_graph,
context_strategy, route_strategy, integration_strategy,
rollout_strategy, rollback_strategy, created_by, artifact_id
```

### WorkPackage

Smallest schedulable unit.

```text
id, plan_id, title, objective, acceptance_contract_id,
depends_on[], ownership_scope, preferred_execution_mode,
risk_class, status
```

### AcceptanceContract

Machine-readable definition of proof.

```text
id, version, required_scenarios[], invariants[],
forbidden_changes[], required_evidence[], thresholds[],
approval_policy, hash
```

### Attempt

One execution of one package.

```text
id, work_package_id, attempt_no, state, lease_owner,
fencing_token, lease_expires_at, route_decision_id,
context_manifest_id, agent_adapter, agent_version,
sandbox_id, base_commit, result_commit,
budget_id, started_at, ended_at, result
```

### ContextManifest

```text
id, version, objective_ref, contract_ref, instruction_refs[],
file_refs[], artifact_refs[], tool_capabilities[],
secret_handles[], token_budget, compaction_policy,
created_at, hash, signature
```

### Artifact

```text
id, type, media_type, uri, sha256, size, producer,
work_item_id, attempt_id, commit_sha, environment_id,
provenance, sensitivity, retention_policy, redaction_state
```

### Evidence

```text
id, acceptance_clause, artifact_id, evaluator,
evaluator_version, result, confidence, notes,
verified_at, waiver_id
```

### RouteDecision

```text
id, role, task_features, model_provider, model,
reasoning_effort, fallback_chain, rationale,
policy_version, eval_version, estimated_budget
```

### PolicyDecision / Approval / Waiver

Record subject, action, target, outcome, policy/version, actor, auth context, reason, expiry, and exact commit/evidence scope.

### SandboxLease / SecretCapability / ExternalEffect

These make execution and side effects auditable and reconcilable. `ExternalEffect` stores idempotency key, provider, target, request hash, provider operation ID, observed status, and compensation.

## Work-item state machine

```text
DRAFT
  → TRIAGE
  → NEEDS_CLARIFICATION ───────────────┐
  → SPECIFY                           │
  → PLAN                              │
  → PLAN_REVIEW ── rejected → PLAN    │
  → READY                             │
  → EXECUTING                         │
  → VERIFYING ── failed → REWORK ─────┤
  → PR_REVIEW ── changes → REWORK ────┤
  → MERGE_READY                       │
  → MERGED                            │
  → DEPLOYING                         │
  → OBSERVING                         │
  → DONE                              │
                                       │
Any active state → BLOCKED / CANCELLED │
DEPLOYING/OBSERVING → ROLLING_BACK → BLOCKED or DONE_WITH_ROLLBACK
```

Work-package and attempt state machines are separate. A work item can remain `EXECUTING` while several packages are ready/running/verified.

## Attempt state machine

```text
QUEUED → LEASED → PROVISIONING → BASELINE_CHECK → RUNNING
       → CHECKPOINTING ↔ RUNNING
       → FREEZING → VERIFYING → SUCCEEDED

Any active state → RETRY_WAIT → QUEUED (new attempt/fencing token)
Any active state → BLOCKED | FAILED | CANCELLED | EXPIRED
```

Never reuse an expired attempt identity for a retry. Create a new attempt number and fencing token while preserving lineage.

## Event envelope

```json
{
  "event_id": "evt_...",
  "event_type": "attempt.checkpointed.v1",
  "occurred_at": "...",
  "tenant_id": "...",
  "work_item_id": "...",
  "attempt_id": "...",
  "actor": {"type":"worker","id":"..."},
  "correlation_id": "...",
  "causation_id": "...",
  "entity_version": 12,
  "policy_version": "...",
  "payload": {},
  "payload_hash": "..."
}
```

## High-value events

```text
work_item.created / classified / blocked / completed
plan.proposed / approved / rejected
work_package.ready / blocked / verified
attempt.leased / started / heartbeated / checkpointed / completed / expired
route.decided / escalated / fallback_used
context.manifest_created / compacted
sandbox.created / quota_exceeded / destroyed
secret.capability_issued / revoked
tool.invoked / denied
artifact.published / verified / quarantined
evidence.accepted / rejected / waived
pr.opened / review_received / check_completed / merged
deployment.started / progressed / halted / rolled_back / completed
reconciliation.drift_detected / repaired
approval.requested / granted / denied / expired
```

## API surface

### Commands

```text
POST /work-items
POST /work-items/{id}/clarifications
POST /work-items/{id}/plans
POST /plans/{id}/approve
POST /work-packages/{id}/attempts
POST /attempts/{id}/interventions
POST /attempts/{id}/cancel
POST /evidence/{id}/waive
POST /work-items/{id}/merge-approval
POST /deployments/{id}/approval
```

### Queries

```text
GET /work-items?state=&repository=&risk=
GET /work-items/{id}
GET /work-items/{id}/timeline
GET /attempts/{id}
GET /attempts/{id}/trace
GET /work-items/{id}/evidence
GET /fleet/metrics
GET /audit/events
```

### Worker protocol

Workers claim leases from a queue or receive them by push, then use:

```text
POST /attempts/{id}/heartbeat
POST /attempts/{id}/events
POST /attempts/{id}/checkpoints
POST /attempts/{id}/artifacts:prepare
POST /attempts/{id}/artifacts:commit
POST /attempts/{id}/result
```

Artifact upload should be two-phase: request a scoped upload URL, upload content, then commit metadata/hash. The control plane verifies hash and fencing token.

## Versioning and migration

- schema-version every event and artifact contract;
- use optimistic concurrency on projections;
- preserve old event readers during migration;
- keep prompts/policies/contracts immutable by version;
- support replay into new projections;
- run migration validation against production-like event samples;
- never claim rollback for stateful migrations without a tested restore/forward-fix procedure.

## Invariants

1. One active lease per work package execution slot.
2. Stale fencing tokens cannot mutate state or publish accepted evidence.
3. Every terminal successful attempt has a result commit and evidence bundle.
4. Every merge/deploy approval is scoped to exact commit and evidence version.
5. Every external effect has an idempotency key and observed provider ID/status.
6. Every route decision names policy and evaluation version.
7. Every artifact accepted as evidence has a verified hash and provenance.
8. Work item cannot be `DONE` while required deployment/observation or reconciliation is incomplete.
9. A model/tool trace cannot authorize an action; only a policy/approval record can.
10. Cleanup of sandbox and secret capability is eventually reconciled even after crashes.

---

# Reference implementation matrix

**How to read this matrix.** Recommendations are architectural fit for the proposed factory, not universal quality rankings. GitHub counts and activity are a live snapshot collected on 15 July 2026; they are ecosystem context, not a score. “Borrow” means a pattern worth reimplementing behind our own contracts.

| Project | Category | Recommendation | Activity snapshot | Best pattern to borrow | Principal caution |
|---|---|---|---|---|---|
| [OpenAI Symphony](https://github.com/openai/symphony) | Software factory reference | **Study deeply** | 25,968★; pushed 2026-06-09 | Proof bundles, harness engineering, work-level control plane | Explicitly a trusted-environment preview; not a turnkey enterprise platform |
| [Attractor](https://github.com/strongdm/attractor) | Software factory specification | **Study deeply** | 1,242★; pushed 2026-03-17 | Separate factory spec, agent-loop spec, and model-client spec | A blueprint, not production software |
| [OpenHands / Agent Canvas](https://github.com/OpenHands/OpenHands) | Coding-agent control plane | **Adopt or study** | 80,858★; pushed 2026-07-15 | Backend abstraction, ACP compatibility, self-hosted control center | Unsandboxed mode has full filesystem access; project architecture is moving |
| [OpenHands Software Agent SDK](https://github.com/OpenHands/software-agent-sdk) | Coding-agent SDK | **Adopt or study** | 901★; pushed 2026-07-15 | Agent Server boundary and workspace abstraction | Some operational guarantees live outside the README and require deeper validation |
| [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent) | Minimal coding-agent loop | **Use as baseline** | 5,806★; pushed 2026-07-14 | Thin loop, bash-only interface, stateless command execution | Needs an external control plane, policy layer, and SDLC integrations |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | Agent SDK | **Adopt candidate** | 27,926★; pushed 2026-07-15 | Small primitives, sandbox agent, guardrails and tracing | Durable factory control plane and Git semantics remain your responsibility |
| [Claude Agent SDK](https://github.com/anthropics/claude-agent-sdk-python) | Coding-agent SDK | **Adopt candidate** | 7,636★; pushed 2026-07-15 | Application hooks, permission order, in-process MCP tools | Bundled CLI is powerful; sandbox and credential boundaries must be explicit |
| [Google ADK 2.0](https://github.com/google/adk-python) | Agent and workflow framework | **Adopt candidate** | 20,620★; pushed 2026-07-15 | Separate Agent and Workflow primitives; Task API | Framework breadth can become platform coupling if used below the necessary layer |
| [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) | Enterprise agent framework | **Adopt candidate** | 12,132★; pushed 2026-07-15 | OTel-first operations, workflow checkpoints, middleware | Azure/Foundry gravity and broad surface area may exceed a minimal v1 |
| [LangGraph](https://github.com/langchain-ai/langgraph) | Durable agent workflow framework | **Adopt candidate** | 37,349★; pushed 2026-07-15 | Durable graph semantics and inspectable state | Do not inherit the whole ecosystem when a thin state machine suffices |
| [CrewAI](https://github.com/crewAIInc/crewAI) | Multi-agent automation framework | **Study/selectively adopt** | 55,563★; pushed 2026-07-15 | Autonomy inside deterministic workflow steps | Role-play abstractions can add prompt bulk without improving strong models |
| [Temporal](https://github.com/temporalio/sdk-python) | Durable workflow engine | **Adopt when durability warrants** | 1,131★; pushed 2026-07-14 | Exactly-once workflow decisions with at-least-once activities and replay | Operational complexity is unjustified for a small local v1 |
| [Oh My Codex (OMX)](https://github.com/Yeachan-Heo/oh-my-codex) | Coding-agent workflow layer | **Study deeply** | 32,023★; pushed 2026-07-15 | 2–5 skill budget, durable goal ledger, preflight context, over-orchestration warning | Madmax bypasses safeguards; tmux/team complexity is not a default |
| [Oh My Claude Code](https://github.com/Yeachan-Heo/oh-my-claudecode) | Coding-agent orchestration layer | **Study** | 37,783★; pushed 2026-07-15 | Explicit model-agent compatibility matrix | Self-reported token savings and large role catalogs require independent evaluation |
| [Vibe Kanban](https://github.com/BloopAI/vibe-kanban) | Coding-agent work manager | **Study** | 27,389★; pushed 2026-04-24 | Agent-agnostic work board and worktree lifecycle | Control-plane convenience is not a substitute for acceptance contracts and proof |
| [OpenCode](https://github.com/anomalyco/opencode) | Coding agent | **Worker option** | 186,061★; pushed 2026-07-15 | Provider flexibility and ergonomic worker interface | Not a durable multi-agent factory by itself |
| [Cline](https://github.com/cline/cline) | Coding agent | **Worker option** | 64,683★; pushed 2026-07-15 | Explicit user approvals and provider breadth | IDE-centric sessions do not provide factory durability |
| [Roo Code](https://github.com/RooCodeInc/Roo-Code) | Coding agent | **Worker option** | 24,342★; pushed 2026-05-15 | Mode specialization and provider flexibility | Use as a worker, not the source of record |
| [Aider](https://github.com/Aider-AI/aider) | Coding agent | **Worker/baseline option** | 47,399★; pushed 2026-05-22 | Repository map and commit-first interaction | Not a multi-agent control plane |
| [AutoGen](https://github.com/microsoft/autogen) | Legacy multi-agent framework | **Migrate/learn history** | 59,748★; pushed 2026-04-15 | Layered core/AgentChat/extensions design | Official README directs new users to Microsoft Agent Framework |
| [AG2](https://github.com/ag2ai/ag2) | Multi-agent framework | **Study** | 4,774★; pushed 2026-07-14 | Protocol-driven composition and optional extras | Conversation-first design can become hard to audit at scale |
| [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | Software-company simulation | **Mine concepts, do not copy whole** | 69,382★; pushed 2026-01-21 | Artifacts and SOPs between stages | Role simulation and prompt bulk predate stronger minimal-agent patterns |
| [ChatDev](https://github.com/OpenBMB/ChatDev) | Software-company simulation | **Research reference** | 33,740★; pushed 2026-06-29 | Explicit phase contracts and review loops | Do not mistake theatrical role dialogue for production control semantics |
| [Langfuse](https://github.com/langfuse/langfuse) | LLM observability and evals | **Adopt candidate** | 31,195★; pushed 2026-07-15 | Versioned prompts plus datasets tied to traces | Keep source-code and CI evidence in the factory database, not only the LLM observability store |
| [Arize Phoenix](https://github.com/Arize-ai/phoenix) | AI observability and evals | **Adopt candidate** | 10,571★; pushed 2026-07-15 | OTel-native semantic layer and cross-framework instrumentation | Operational audit still needs immutable business events and policy decisions |
| [E2B](https://github.com/e2b-dev/E2B) | Sandbox infrastructure | **Adopt candidate** | 12,984★; pushed 2026-07-15 | Fast disposable execution environments through a narrow SDK | Evaluate tenancy, egress, snapshot, data residency and cost guarantees |
| [Daytona](https://github.com/daytonaio/daytona) | Sandbox infrastructure | **Caution / concepts only** | 72,256★; pushed 2026-07-09 | Control/interface/compute plane split and sandbox audit surface | Open-source core moved private and public repository is no longer maintained |
| [Firecracker](https://github.com/firecracker-microvm/firecracker) | Isolation primitive | **Adopt through a platform** | 35,485★; pushed 2026-07-15 | Stronger tenant boundary than plain containers | Do not build a sandbox platform directly on Firecracker for v1 unless infrastructure is the product |
| [Agent2Agent (A2A)](https://github.com/a2aproject/A2A) | Inter-agent protocol | **Support at boundary** | 24,801★; pushed 2026-07-15 | Protocol boundary; keep internal state model independent | A protocol is not a scheduler, lease system or correctness model |
| [Model Context Protocol (MCP)](https://github.com/modelcontextprotocol/specification) | Tool/context protocol | **Support at boundary** | 8,599★; pushed 2026-07-15 | Standard adapter boundary and capability discovery | MCP servers expand the trust boundary; use allowlists, provenance and egress policy |
| [Edict](https://github.com/cft0808/edict) | Emerging multi-agent control plane | **Study concepts** | 16,212★; pushed 2026-07-06 | Outbox, audited state machine and intervention-first dashboard | Claims require code-level and operational validation; terminology/UI are highly opinionated |
| [Shannon](https://github.com/Kocoro-lab/Shannon) | Emerging multi-agent coding system | **Watchlist** | 2,104★; pushed 2026-06-08 | Inspect evolving task specialization patterns | Early maturity and smaller operational evidence base |
| [RuFlo](https://github.com/ruvnet/ruflo) | Broad swarm platform | **Watch selectively** | 64,485★; pushed 2026-07-14 | Model-provider breadth and measurable readiness checks | Feature breadth is exactly the bloat risk; validate claims and isolate only useful components |

# Detailed project notes

## OpenAI Symphony

**Category:** Software factory reference  
**Recommendation:** Study deeply  
**Maturity:** Engineering preview  
**Repository:** [openai/symphony](https://github.com/openai/symphony)  
**Snapshot:** 25,968 GitHub stars; last push 2026-06-09; license metadata `Apache-2.0`; latest detected release `none detected`.

- **Orchestration:** Work-item polling to isolated autonomous implementation runs
- **Model routing:** Delegates to Codex; model policy is external
- **Context:** Repository harness plus task/work-item context
- **Isolation:** Isolated runs; reference implementation and normative spec
- **Reliability:** Proof-of-work bundle: CI, review feedback, complexity analysis, walkthroughs
- **Observability:** Run status and evidence artifacts
- **SDLC coverage:** Linear intake through PR acceptance and safe landing
- **Borrow:** Proof bundles, harness engineering, work-level control plane
- **Caution:** Explicitly a trusted-environment preview; not a turnkey enterprise platform

## Attractor

**Category:** Software factory specification  
**Recommendation:** Study deeply  
**Maturity:** Specification-first  
**Repository:** [strongdm/attractor](https://github.com/strongdm/attractor)  
**Snapshot:** 1,242 GitHub stars; last push 2026-03-17; license metadata `Apache-2.0`; latest detected release `none detected`.

- **Orchestration:** Natural-language specifications for factory, coding loop, and unified LLM client
- **Model routing:** Unified client intended to keep model layer replaceable
- **Context:** NLSpecs are executable design contracts for modern coding agents
- **Isolation:** Implementation-defined
- **Reliability:** Spec-driven validation is the core posture
- **Observability:** Implementation-defined
- **SDLC coverage:** Factory-oriented, but delivered as buildable specifications
- **Borrow:** Separate factory spec, agent-loop spec, and model-client spec
- **Caution:** A blueprint, not production software

## OpenHands / Agent Canvas

**Category:** Coding-agent control plane  
**Recommendation:** Adopt or study  
**Maturity:** Beta control center; mature ecosystem  
**Repository:** [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)  
**Snapshot:** 80,858 GitHub stars; last push 2026-07-15; license metadata `NOASSERTION`; latest detected release `cloud-1.46.1`.

- **Orchestration:** Always-on automations, schedules, webhooks, multi-backend agent control
- **Model routing:** Any model and ACP-compatible agents
- **Context:** Agent/server conversations plus skills and automation inputs
- **Isolation:** Local, Docker, VM, cloud, or enterprise backends
- **Reliability:** Persistent remote agents and automation server; security hardening required
- **Observability:** Control-center UI and backend status
- **SDLC coverage:** Slack, GitHub, Linear and scheduled maintenance workflows
- **Borrow:** Backend abstraction, ACP compatibility, self-hosted control center
- **Caution:** Unsandboxed mode has full filesystem access; project architecture is moving

## OpenHands Software Agent SDK

**Category:** Coding-agent SDK  
**Recommendation:** Adopt or study  
**Maturity:** Production-oriented SDK  
**Repository:** [OpenHands/software-agent-sdk](https://github.com/OpenHands/software-agent-sdk)  
**Snapshot:** 901 GitHub stars; last push 2026-07-15; license metadata `MIT`; latest detected release `v1.36.1`.

- **Orchestration:** Composable code agents and multi-agent tasks via Python/REST
- **Model routing:** Model abstraction; example uses configurable LLM
- **Context:** Conversation, tools, task tracker, skills/plugins
- **Isolation:** Local or ephemeral Docker/Kubernetes workspaces through Agent Server
- **Reliability:** Remote server, task tracking, benchmarked agent loop
- **Observability:** Server APIs and trajectory-oriented tooling
- **SDLC coverage:** GitHub workflow and CI/CD examples
- **Borrow:** Agent Server boundary and workspace abstraction
- **Caution:** Some operational guarantees live outside the README and require deeper validation

## mini-SWE-agent

**Category:** Minimal coding-agent loop  
**Recommendation:** Use as baseline  
**Maturity:** Research and production baseline  
**Repository:** [SWE-agent/mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent)  
**Snapshot:** 5,806 GitHub stars; last push 2026-07-14; license metadata `MIT`; latest detected release `v2.4.5`.

- **Orchestration:** Single linear agent loop around bash
- **Model routing:** LiteLLM/OpenRouter/Portkey compatibility
- **Context:** Completely linear message history
- **Isolation:** Local, Docker/Podman, Apptainer, bubblewrap and others
- **Reliability:** Stateless subprocess actions, trajectory browser, simple failure surface
- **Observability:** Trajectory equals message history; easy inspection
- **SDLC coverage:** Focused on implementation/evaluation rather than full lifecycle
- **Borrow:** Thin loop, bash-only interface, stateless command execution
- **Caution:** Needs an external control plane, policy layer, and SDLC integrations

## OpenAI Agents SDK

**Category:** Agent SDK  
**Recommendation:** Adopt candidate  
**Maturity:** Actively released  
**Repository:** [openai/openai-agents-python](https://github.com/openai/openai-agents-python)  
**Snapshot:** 27,926 GitHub stars; last push 2026-07-15; license metadata `MIT`; latest detected release `v0.18.2`.

- **Orchestration:** Agents-as-tools, handoffs, runner and sandbox agents
- **Model routing:** Provider-agnostic with OpenAI plus other providers
- **Context:** Sessions and result/state primitives
- **Isolation:** SandboxAgent with container-oriented workspaces
- **Reliability:** Guardrails, human-in-the-loop, typed tools
- **Observability:** Built-in tracing
- **SDLC coverage:** General agent foundation; software lifecycle must be composed
- **Borrow:** Small primitives, sandbox agent, guardrails and tracing
- **Caution:** Durable factory control plane and Git semantics remain your responsibility

## Claude Agent SDK

**Category:** Coding-agent SDK  
**Recommendation:** Adopt candidate  
**Maturity:** Actively released  
**Repository:** [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python)  
**Snapshot:** 7,636 GitHub stars; last push 2026-07-15; license metadata `MIT`; latest detected release `v0.2.119`.

- **Orchestration:** Programmatic Claude Code sessions with custom tools and hooks
- **Model routing:** Claude-focused; model policy supplied by caller
- **Context:** Claude Code project context and bidirectional session stream
- **Isolation:** Working-directory boundary; stronger isolation must be provided externally
- **Reliability:** Deterministic pre/post hooks and permission decisions
- **Observability:** Message/event stream; external OpenTelemetry integration available
- **SDLC coverage:** Strong implementation worker, not a complete factory
- **Borrow:** Application hooks, permission order, in-process MCP tools
- **Caution:** Bundled CLI is powerful; sandbox and credential boundaries must be explicit

## Google ADK 2.0

**Category:** Agent and workflow framework  
**Recommendation:** Adopt candidate  
**Maturity:** Active 2.x release  
**Repository:** [google/adk-python](https://github.com/google/adk-python)  
**Snapshot:** 20,620 GitHub stars; last push 2026-07-15; license metadata `Apache-2.0`; latest detected release `v2.4.0`.

- **Orchestration:** Graph runtime with routing, fan-out/in, loops, retries, dynamic nodes and nested workflows
- **Model routing:** Agent-level model configuration and provider integrations
- **Context:** Sessions, state and structured Task API
- **Isolation:** Deployment-specific
- **Reliability:** Retry, state management, human-in-the-loop, structured delegation
- **Observability:** Developer UI and ecosystem integrations
- **SDLC coverage:** General production agent workflows, not code-factory specific
- **Borrow:** Separate Agent and Workflow primitives; Task API
- **Caution:** Framework breadth can become platform coupling if used below the necessary layer

## Microsoft Agent Framework

**Category:** Enterprise agent framework  
**Recommendation:** Adopt candidate  
**Maturity:** Production-oriented 1.x  
**Repository:** [microsoft/agent-framework](https://github.com/microsoft/agent-framework)  
**Snapshot:** 12,132 GitHub stars; last push 2026-07-15; license metadata `MIT`; latest detected release `python-1.11.0`.

- **Orchestration:** Graph patterns for sequential, concurrent, handoff and group collaboration
- **Model routing:** Multiple providers across Python and .NET
- **Context:** Workflow state, checkpointing, declarative agents and skills
- **Isolation:** Hosting-specific; Foundry and durable hosting patterns
- **Reliability:** Checkpointing, restartability, time travel, middleware and human-in-loop
- **Observability:** Built-in OpenTelemetry
- **SDLC coverage:** End-to-end samples and hosting, but not a coding factory by itself
- **Borrow:** OTel-first operations, workflow checkpoints, middleware
- **Caution:** Azure/Foundry gravity and broad surface area may exceed a minimal v1

## LangGraph

**Category:** Durable agent workflow framework  
**Recommendation:** Adopt candidate  
**Maturity:** Mature active framework  
**Repository:** [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph)  
**Snapshot:** 37,349 GitHub stars; last push 2026-07-15; license metadata `MIT`; latest detected release `1.2.9`.

- **Orchestration:** Low-level state graphs and subgraphs
- **Model routing:** Caller-defined; broad provider ecosystem
- **Context:** Short- and long-term stateful memory
- **Isolation:** External
- **Reliability:** Durable execution and interrupts
- **Observability:** LangSmith integration for traces, state transitions and evals
- **SDLC coverage:** General long-running workflows
- **Borrow:** Durable graph semantics and inspectable state
- **Caution:** Do not inherit the whole ecosystem when a thin state machine suffices

## CrewAI

**Category:** Multi-agent automation framework  
**Recommendation:** Study/selectively adopt  
**Maturity:** Active production-oriented  
**Repository:** [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI)  
**Snapshot:** 55,563 GitHub stars; last push 2026-07-15; license metadata `MIT`; latest detected release `1.15.2`.

- **Orchestration:** Role-based Crews wrapped by deterministic event-driven Flows
- **Model routing:** Per-agent LLM configuration with multiple providers
- **Context:** Roles, tasks, memory, knowledge and structured state
- **Isolation:** External
- **Reliability:** Checkpointing, async execution, human input, structured outputs
- **Observability:** Commercial control plane adds traces, metrics and governance
- **SDLC coverage:** General automation; examples are not a full software factory
- **Borrow:** Autonomy inside deterministic workflow steps
- **Caution:** Role-play abstractions can add prompt bulk without improving strong models

## Temporal

**Category:** Durable workflow engine  
**Recommendation:** Adopt when durability warrants  
**Maturity:** Production infrastructure  
**Repository:** [temporalio/sdk-python](https://github.com/temporalio/sdk-python)  
**Snapshot:** 1,131 GitHub stars; last push 2026-07-14; license metadata `MIT`; latest detected release `1.30.0`.

- **Orchestration:** Deterministic workflows plus retried activities and child workflows
- **Model routing:** External to engine
- **Context:** Workflow event history, not LLM context
- **Isolation:** Worker/activity deployment boundary
- **Reliability:** Durable execution, replay, heartbeats, cancellation and retry semantics
- **Observability:** Metrics and OpenTelemetry tracing
- **SDLC coverage:** Backbone for long-running side-effectful processes
- **Borrow:** Exactly-once workflow decisions with at-least-once activities and replay
- **Caution:** Operational complexity is unjustified for a small local v1

## Oh My Codex (OMX)

**Category:** Coding-agent workflow layer  
**Recommendation:** Study deeply  
**Maturity:** Active community runtime  
**Repository:** [Yeachan-Heo/oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex)  
**Snapshot:** 32,023 GitHub stars; last push 2026-07-15; license metadata `not asserted by API`; latest detected release `v0.20.1`.

- **Orchestration:** Clarify, plan, durable goals, optional teams, missions and checkpoint ledgers
- **Model routing:** Model/environment routing plus effort profiles
- **Context:** Scoped AGENTS.md, selected skills, .omx plans/logs/memory/state
- **Isolation:** Named git worktrees; team workers get dedicated worktrees
- **Reliability:** Doctor plus real model smoke test, resumable missions, checkpoint artifacts
- **Observability:** HUD, logs, mission summaries and ledgers
- **SDLC coverage:** Strong planning-to-verified-change runtime; CI/CD remains external
- **Borrow:** 2–5 skill budget, durable goal ledger, preflight context, over-orchestration warning
- **Caution:** Madmax bypasses safeguards; tmux/team complexity is not a default

## Oh My Claude Code

**Category:** Coding-agent orchestration layer  
**Recommendation:** Study  
**Maturity:** Active community runtime  
**Repository:** [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode)  
**Snapshot:** 37,783 GitHub stars; last push 2026-07-15; license metadata `MIT`; latest detected release `v4.15.4`.

- **Orchestration:** Specialized agents, automatic parallelization and persistent execution
- **Model routing:** Role/tier model compatibility and cost-aware routing
- **Context:** Reusable patterns and workflow guidance
- **Isolation:** Claude Code environment; implementation-specific
- **Reliability:** Verification-oriented persistent loops
- **Observability:** HUD/statusline
- **SDLC coverage:** Coding workflow layer rather than full platform
- **Borrow:** Explicit model-agent compatibility matrix
- **Caution:** Self-reported token savings and large role catalogs require independent evaluation

## Vibe Kanban

**Category:** Coding-agent work manager  
**Recommendation:** Study  
**Maturity:** Active but fast-moving  
**Repository:** [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban)  
**Snapshot:** 27,389 GitHub stars; last push 2026-04-24; license metadata `Apache-2.0`; latest detected release `v0.1.44-20260424091429`.

- **Orchestration:** Task board across coding agents
- **Model routing:** Multiple agent backends
- **Context:** Task and repository workspace context
- **Isolation:** Git worktrees and remote/self-hosted deployment
- **Reliability:** Workspace lifecycle and cleanup controls
- **Observability:** Kanban/status UI
- **SDLC coverage:** Task-to-implementation management
- **Borrow:** Agent-agnostic work board and worktree lifecycle
- **Caution:** Control-plane convenience is not a substitute for acceptance contracts and proof

## OpenCode

**Category:** Coding agent  
**Recommendation:** Worker option  
**Maturity:** Very active  
**Repository:** [anomalyco/opencode](https://github.com/anomalyco/opencode)  
**Snapshot:** 186,061 GitHub stars; last push 2026-07-15; license metadata `MIT`; latest detected release `v1.18.1`.

- **Orchestration:** Interactive coding-agent sessions
- **Model routing:** Multi-provider ecosystem
- **Context:** Repository-aware agent context
- **Isolation:** Local environment by default
- **Reliability:** Tool and session features; factory guarantees external
- **Observability:** Session UI/logs
- **SDLC coverage:** Implementation worker
- **Borrow:** Provider flexibility and ergonomic worker interface
- **Caution:** Not a durable multi-agent factory by itself

## Cline

**Category:** Coding agent  
**Recommendation:** Worker option  
**Maturity:** Very active  
**Repository:** [cline/cline](https://github.com/cline/cline)  
**Snapshot:** 64,683 GitHub stars; last push 2026-07-15; license metadata `Apache-2.0`; latest detected release `cli-v3.0.40`.

- **Orchestration:** Human-supervised coding tasks in IDE/CLI
- **Model routing:** Many providers and gateways
- **Context:** Repository and IDE context
- **Isolation:** Local tools with approval controls
- **Reliability:** Human approval and task checkpoints
- **Observability:** Visible tool stream and session history
- **SDLC coverage:** Implementation/review worker
- **Borrow:** Explicit user approvals and provider breadth
- **Caution:** IDE-centric sessions do not provide factory durability

## Roo Code

**Category:** Coding agent  
**Recommendation:** Worker option  
**Maturity:** Active  
**Repository:** [RooCodeInc/Roo-Code](https://github.com/RooCodeInc/Roo-Code)  
**Snapshot:** 24,342 GitHub stars; last push 2026-05-15; license metadata `Apache-2.0`; latest detected release `v3.54.0`.

- **Orchestration:** Mode-based coding-agent workflows
- **Model routing:** Multiple model providers
- **Context:** Repository context and mode prompts
- **Isolation:** Local execution with permissions
- **Reliability:** Human-supervised tool use
- **Observability:** IDE-visible actions
- **SDLC coverage:** Implementation worker
- **Borrow:** Mode specialization and provider flexibility
- **Caution:** Use as a worker, not the source of record

## Aider

**Category:** Coding agent  
**Recommendation:** Worker/baseline option  
**Maturity:** Mature  
**Repository:** [Aider-AI/aider](https://github.com/Aider-AI/aider)  
**Snapshot:** 47,399 GitHub stars; last push 2026-05-22; license metadata `Apache-2.0`; latest detected release `v0.86.0`.

- **Orchestration:** Pair-programming loop with git integration
- **Model routing:** Broad model support
- **Context:** Repository map and selected files
- **Isolation:** Local git repository
- **Reliability:** Commit-centric changes and benchmark culture
- **Observability:** Chat and git history
- **SDLC coverage:** Implementation worker
- **Borrow:** Repository map and commit-first interaction
- **Caution:** Not a multi-agent control plane

## AutoGen

**Category:** Legacy multi-agent framework  
**Recommendation:** Migrate/learn history  
**Maturity:** Maintenance mode  
**Repository:** [microsoft/autogen](https://github.com/microsoft/autogen)  
**Snapshot:** 59,748 GitHub stars; last push 2026-04-15; license metadata `CC-BY-4.0`; latest detected release `python-v0.7.5`.

- **Orchestration:** Event-driven agents, group chats and distributed runtime
- **Model routing:** Provider extensions
- **Context:** Conversation-centric
- **Isolation:** Code-execution extensions
- **Reliability:** Benchmark tooling and human collaboration
- **Observability:** Studio/bench ecosystem
- **SDLC coverage:** General multi-agent applications
- **Borrow:** Layered core/AgentChat/extensions design
- **Caution:** Official README directs new users to Microsoft Agent Framework

## AG2

**Category:** Multi-agent framework  
**Recommendation:** Study  
**Maturity:** Approaching 1.0  
**Repository:** [ag2ai/ag2](https://github.com/ag2ai/ag2)  
**Snapshot:** 4,774 GitHub stars; last push 2026-07-14; license metadata `Apache-2.0`; latest detected release `v1.0.0b0`.

- **Orchestration:** Protocol-driven swarms, group, nested and sequential patterns
- **Model routing:** Multiple LLMs through configuration
- **Context:** Conversation patterns and structured outputs
- **Isolation:** Optional code execution; Docker configurable
- **Reliability:** Human-in-loop and explicit termination
- **Observability:** Application logging; external tracing recommended
- **SDLC coverage:** General collaboration framework
- **Borrow:** Protocol-driven composition and optional extras
- **Caution:** Conversation-first design can become hard to audit at scale

## MetaGPT

**Category:** Software-company simulation  
**Recommendation:** Mine concepts, do not copy whole  
**Maturity:** Established research project  
**Repository:** [geekan/MetaGPT](https://github.com/FoundationAgents/MetaGPT)  
**Snapshot:** 69,382 GitHub stars; last push 2026-01-21; license metadata `MIT`; latest detected release `v0.8.1`.

- **Orchestration:** Role-based software-company SOPs and artifacts
- **Model routing:** Configurable models
- **Context:** Role artifacts and shared project outputs
- **Isolation:** Limited factory-grade isolation
- **Reliability:** SOP/process constraints
- **Observability:** Artifact-oriented outputs
- **SDLC coverage:** Requirements through code/testing concepts
- **Borrow:** Artifacts and SOPs between stages
- **Caution:** Role simulation and prompt bulk predate stronger minimal-agent patterns

## ChatDev

**Category:** Software-company simulation  
**Recommendation:** Research reference  
**Maturity:** Research/education  
**Repository:** [OpenBMB/ChatDev](https://github.com/OpenBMB/ChatDev)  
**Snapshot:** 33,740 GitHub stars; last push 2026-06-29; license metadata `Apache-2.0`; latest detected release `v2.2.0`.

- **Orchestration:** Chat-chain roles across design, coding and testing
- **Model routing:** Configurable
- **Context:** Conversation and phase artifacts
- **Isolation:** Limited
- **Reliability:** Review/testing phases
- **Observability:** Chat chain and generated artifacts
- **SDLC coverage:** Simulated lifecycle
- **Borrow:** Explicit phase contracts and review loops
- **Caution:** Do not mistake theatrical role dialogue for production control semantics

## Langfuse

**Category:** LLM observability and evals  
**Recommendation:** Adopt candidate  
**Maturity:** Production platform  
**Repository:** [langfuse/langfuse](https://github.com/langfuse/langfuse)  
**Snapshot:** 31,195 GitHub stars; last push 2026-07-15; license metadata `NOASSERTION`; latest detected release `v3.213.0`.

- **Orchestration:** Not an orchestrator
- **Model routing:** Integrates with gateways and many providers
- **Context:** Prompt management, datasets and trace context
- **Isolation:** Self-host via Docker/Kubernetes
- **Reliability:** Evaluations, datasets and experiments
- **Observability:** Traces, sessions, costs and prompt versions
- **SDLC coverage:** Pre-deployment tests and production monitoring
- **Borrow:** Versioned prompts plus datasets tied to traces
- **Caution:** Keep source-code and CI evidence in the factory database, not only the LLM observability store

## Arize Phoenix

**Category:** AI observability and evals  
**Recommendation:** Adopt candidate  
**Maturity:** Production open source  
**Repository:** [Arize-ai/phoenix](https://github.com/Arize-ai/phoenix)  
**Snapshot:** 10,571 GitHub stars; last push 2026-07-15; license metadata `NOASSERTION`; latest detected release `arize-phoenix-v18.0.0`.

- **Orchestration:** Not an orchestrator
- **Model routing:** Vendor-neutral integrations
- **Context:** Versioned datasets, prompts and experiments
- **Isolation:** Local, container or cloud deployment
- **Reliability:** LLM evals and replayable experiments
- **Observability:** OpenTelemetry/OpenInference traces
- **SDLC coverage:** Debug/evaluate before and after deployment
- **Borrow:** OTel-native semantic layer and cross-framework instrumentation
- **Caution:** Operational audit still needs immutable business events and policy decisions

## E2B

**Category:** Sandbox infrastructure  
**Recommendation:** Adopt candidate  
**Maturity:** Active managed/open-source infra  
**Repository:** [e2b-dev/E2B](https://github.com/e2b-dev/E2B)  
**Snapshot:** 12,984 GitHub stars; last push 2026-07-15; license metadata `Apache-2.0`; latest detected release `@e2b/cli@2.13.3`.

- **Orchestration:** Sandbox lifecycle API
- **Model routing:** N/A
- **Context:** Filesystem and process state inside sandbox
- **Isolation:** Secure isolated cloud sandboxes
- **Reliability:** Programmable lifecycle and templates
- **Observability:** Command/process outputs; integrate external tracing
- **SDLC coverage:** Execution substrate
- **Borrow:** Fast disposable execution environments through a narrow SDK
- **Caution:** Evaluate tenancy, egress, snapshot, data residency and cost guarantees

## Daytona

**Category:** Sandbox infrastructure  
**Recommendation:** Caution / concepts only  
**Maturity:** Public repository unmaintained since June 2026  
**Repository:** [daytonaio/daytona](https://github.com/daytonaio/daytona)  
**Snapshot:** 72,256 GitHub stars; last push 2026-07-09; license metadata `not asserted by API`; latest detected release `v0.190.0`.

- **Orchestration:** Control plane for sandbox lifecycle
- **Model routing:** N/A
- **Context:** Stateful snapshots and filesystems
- **Isolation:** Dedicated kernel/filesystem/network/vCPU model claimed
- **Reliability:** Snapshots, webhooks, limits and persistent sandboxes
- **Observability:** Audit logs and experimental OpenTelemetry
- **SDLC coverage:** Execution substrate
- **Borrow:** Control/interface/compute plane split and sandbox audit surface
- **Caution:** Open-source core moved private and public repository is no longer maintained

## Firecracker

**Category:** Isolation primitive  
**Recommendation:** Adopt through a platform  
**Maturity:** Production infrastructure  
**Repository:** [firecracker-microvm/firecracker](https://github.com/firecracker-microvm/firecracker)  
**Snapshot:** 35,485 GitHub stars; last push 2026-07-15; license metadata `Apache-2.0`; latest detected release `v1.16.1`.

- **Orchestration:** N/A
- **Model routing:** N/A
- **Context:** N/A
- **Isolation:** MicroVM boundary
- **Reliability:** Mature low-level runtime primitive
- **Observability:** Host/runtime metrics must be integrated
- **SDLC coverage:** Sandbox foundation
- **Borrow:** Stronger tenant boundary than plain containers
- **Caution:** Do not build a sandbox platform directly on Firecracker for v1 unless infrastructure is the product

## Agent2Agent (A2A)

**Category:** Inter-agent protocol  
**Recommendation:** Support at boundary  
**Maturity:** Active standard  
**Repository:** [a2aproject/A2A](https://github.com/a2aproject/A2A)  
**Snapshot:** 24,801 GitHub stars; last push 2026-07-15; license metadata `Apache-2.0`; latest detected release `v1.0.1`.

- **Orchestration:** Cross-agent task exchange via sync, streaming and async push
- **Model routing:** Agent discovery/selection belongs above protocol
- **Context:** Structured text, files and JSON artifacts
- **Isolation:** Transport/security implementation-dependent
- **Reliability:** Protocol supports asynchronous interaction
- **Observability:** Designed with enterprise observability in mind
- **SDLC coverage:** Useful for external agent interoperability
- **Borrow:** Protocol boundary; keep internal state model independent
- **Caution:** A protocol is not a scheduler, lease system or correctness model

## Model Context Protocol (MCP)

**Category:** Tool/context protocol  
**Recommendation:** Support at boundary  
**Maturity:** Active standard  
**Repository:** [modelcontextprotocol/specification](https://github.com/modelcontextprotocol/specification)  
**Snapshot:** 8,599 GitHub stars; last push 2026-07-15; license metadata `NOASSERTION`; latest detected release `2025-11-25`.

- **Orchestration:** Tool/resource/prompt interoperability, not workflow orchestration
- **Model routing:** N/A
- **Context:** Discoverable resources and tools
- **Isolation:** Server trust and transport dependent
- **Reliability:** Protocol-level contracts only
- **Observability:** Instrument calls through host/gateway
- **SDLC coverage:** Tool integration layer
- **Borrow:** Standard adapter boundary and capability discovery
- **Caution:** MCP servers expand the trust boundary; use allowlists, provenance and egress policy

## Edict

**Category:** Emerging multi-agent control plane  
**Recommendation:** Study concepts  
**Maturity:** Fast-moving community project  
**Repository:** [cft0808/edict](https://github.com/cft0808/edict)  
**Snapshot:** 16,212 GitHub stars; last push 2026-07-06; license metadata `MIT`; latest detected release `none detected`.

- **Orchestration:** DAG decomposition, parallel dispatch, event bus and institutional review roles
- **Model routing:** Implementation-specific
- **Context:** Task state and review artifacts
- **Isolation:** Docker deployment
- **Reliability:** Redis Streams, transactional outbox, retries, locks and audited state machine claimed
- **Observability:** Dashboard and full audit trail claimed
- **SDLC coverage:** Includes coding, review, security and CI/CD departments
- **Borrow:** Outbox, audited state machine and intervention-first dashboard
- **Caution:** Claims require code-level and operational validation; terminology/UI are highly opinionated

## Shannon

**Category:** Emerging multi-agent coding system  
**Recommendation:** Watchlist  
**Maturity:** Early active  
**Repository:** [Kocoro-lab/Shannon](https://github.com/Kocoro-lab/Shannon)  
**Snapshot:** 2,104 GitHub stars; last push 2026-06-08; license metadata `MIT`; latest detected release `v0.5.1`.

- **Orchestration:** Multi-agent coding workflow
- **Model routing:** Implementation-specific
- **Context:** Repository/task artifacts
- **Isolation:** Implementation-specific
- **Reliability:** Requires deeper production validation
- **Observability:** Implementation-specific
- **SDLC coverage:** Coding-task focused
- **Borrow:** Inspect evolving task specialization patterns
- **Caution:** Early maturity and smaller operational evidence base

## RuFlo

**Category:** Broad swarm platform  
**Recommendation:** Watch selectively  
**Maturity:** Very active and broad  
**Repository:** [ruvnet/ruflo](https://github.com/ruvnet/ruflo)  
**Snapshot:** 64,485 GitHub stars; last push 2026-07-14; license metadata `MIT`; latest detected release `v3.30.2`.

- **Orchestration:** Swarm topologies, tools, memory and planning
- **Model routing:** Multi-model plus claimed adapter routing
- **Context:** Persistent memory and large tool catalog
- **Isolation:** Deployment-dependent
- **Reliability:** Large feature surface with security/audit claims
- **Observability:** Dashboard and audit tooling
- **SDLC coverage:** GitHub ops and development tools
- **Borrow:** Model-provider breadth and measurable readiness checks
- **Caution:** Feature breadth is exactly the bloat risk; validate claims and isolate only useful components

---

# Feature taxonomy: must-have, good-to-have, later, and avoid

## Tier 0 — invariants before a pilot

These are not optional even in a prototype that can write code:

- exact repository/base-commit tracking;
- separate branch/worktree per attempt;
- bounded local/container execution;
- explicit tool allowlist;
- model/prompt/context version recording;
- command, diff, test, and final-result capture;
- wall-time/token/cost limits;
- manual cancel;
- no direct protected-branch write;
- human merge approval;
- cleanup of sandboxes and credentials.

## Tier 1 — minimal production pilot

### Work and workflow

- normalized work item;
- explicit state machine;
- append-only domain events;
- plan and acceptance contract;
- sequential planner → implementer → verifier;
- durable attempt/checkpoint records;
- lease, heartbeat, fencing, retry classification;
- transactional outbox and webhook deduplication;
- reconciliation jobs.

### Context and agents

- provider-neutral agent adapter;
- signed context manifest;
- repository instructions plus targeted file retrieval;
- working-memory files;
- typed handoff/evidence schemas;
- deterministic policy-based model/effort router;
- escalation path.

### Execution

- pinned image;
- one branch/worktree/sandbox per attempt;
- resource/time/output quotas;
- short-lived GitHub credential;
- egress allowlist;
- fresh-environment verification.

### Quality and delivery

- targeted and required full tests;
- lint/type/security/secret gates;
- independent reviewer;
- GitHub Checks and PR evidence summary;
- approval policy;
- exact-commit merge binding.

### Operations

- OpenTelemetry traces;
- immutable audit events;
- operator work inbox and attempt timeline;
- cost/latency/pass/retry metrics;
- per-attempt and global kill switch;
- artifact retention/redaction.

## Tier 2 — strong “good to have” after the pilot proves value

- GitHub/Linear/Jira/Slack two-way synchronization;
- asynchronous clarification and phone approval inbox;
- multiple worker adapters (Codex, Claude, OpenHands/OpenCode);
- risk-aware route matrix and fallback health checks;
- context compaction with raw-trace preservation;
- dependency DAG and safe parallel fan-out;
- worktree-aware integration agent;
- preview environments;
- browser/visual/accessibility verification;
- SBOM, provenance, dependency/license analysis;
- Phoenix or Langfuse evaluation datasets;
- prompt/model/harness experiments;
- capability-based secrets broker;
- policy-as-code for high-risk effects;
- rollout/canary/production observation evidence;
- fleet capacity and budget controls;
- stuck-run detection and operator intervention;
- repository harness-readiness score;
- disaster-recovery runbook and event replay tests.

## Tier 3 — advanced capabilities earned by evidence

Add only when a concrete bottleneck and evaluation plan exist:

- constrained learned router or contextual bandit;
- cross-repository coordinated plans;
- specialized security/performance/migration validators;
- multi-region sandbox fleets;
- microVM-backed multi-tenant isolation;
- speculative competing implementations;
- dynamic task-graph revision under policy;
- formal invariant/model checking for critical workflows;
- automatic failure clustering and eval-set proposal;
- organization-wide architecture/ownership graph;
- A2A interoperability with external agents;
- marketplace for reviewed tools/skills;
- reusable environment snapshots;
- workload-aware cache and model capacity scheduling.

## Features to avoid until proven necessary

1. **Twenty agent personas.** Replace with a few objective roles and typed contracts.
2. **Agents talking to agents as the primary state store.** Persist artifacts/events.
3. **Shared mutable checkout.** Parallelism without worktrees is corruption waiting to happen.
4. **LLM-only workflow routing.** State, retry, permission, and effect decisions must be deterministic.
5. **Vector memory for everything.** Start with relational metadata, repository search, files, and content-addressed artifacts.
6. **A custom agent communication protocol.** Use internal typed events; support MCP/A2A at boundaries if needed.
7. **A visual DAG builder.** Most workflows should be code/config with tests and version control.
8. **DIY microVM orchestration.** Buy/adopt the sandbox layer until economics or threat model justify ownership.
9. **Autonomous production access.** Route through audited deployment automation and policy gates.
10. **Self-modifying prompts/policies.** Agents can propose changes; normal review and evals approve them.
11. **Universal shared context.** Context isolation reduces confusion and cross-task leakage.
12. **A framework within a framework within a workflow engine.** Pick one owner for each semantic layer.
13. **Composite “agent score” dashboards.** Report task-class quality, cost, failures, and uncertainty separately.
14. **Parallelism as a KPI.** Optimize accepted lead time, not number of active agents.
15. **Token streaming as supervision.** Give operators decisions, evidence, exceptions, and timelines.

# Build / adopt / avoid decisions

## Build

Build these because they encode company-specific correctness and governance:

- work-item/plan/package/attempt/evidence data model;
- state machines and domain events;
- acceptance-contract schema;
- policy/risk/approval rules;
- context-manifest builder;
- provider-neutral agent-adapter protocol;
- route policy and evaluation linkage;
- evidence acceptance and proof bundles;
- GitHub/task-tracker/deployment reconciliation;
- operator experience;
- repository harness-readiness rules.

## Adopt

Adopt proven components behind ports:

- **agent worker:** OpenAI Agents/Codex, Claude Agent SDK, OpenHands SDK/Agent Server, OpenCode, or mini-SWE-agent;
- **sandbox:** Docker/Kubernetes for trusted pilot, E2B-like provider for fast isolation, stronger microVM platform when required;
- **workflow durability:** in-app outbox/state machine first; Temporal when long-running cross-service side effects justify it;
- **observability:** OpenTelemetry plus Phoenix or Langfuse;
- **source control:** GitHub App, Checks, Actions, merge queue;
- **policy:** small versioned rule service first; OPA/Cedar when policy complexity warrants;
- **protocols:** MCP tool adapters and A2A external interoperability;
- **artifact store:** S3-compatible object storage;
- **database:** Postgres.

## Avoid coupling

- provider-native conversation ID as the only checkpoint;
- one framework’s graph object as the persistent business state;
- one vendor’s trace schema as the audit log;
- one sandbox’s filesystem snapshot as the artifact store;
- one task board’s labels as the state machine;
- one model’s self-reported success as acceptance.

# Minimal reference implementation

## Suggested technology choices

| Concern | Minimal choice | Upgrade trigger |
|---|---|---|
| API/control plane | Python FastAPI or TypeScript service as modular monolith | independent team/scale/security boundary |
| Database | Postgres | almost never replace; add replicas/partitioning |
| Queue/outbox | Postgres outbox + worker poll/notify | queue throughput or isolation needs |
| Workflow | explicit domain state machine | multi-day cross-service/human workflows → Temporal |
| Workers | one Claude/Codex/OpenHands adapter | evaluation proves second route useful |
| Workspace | git worktree | remains even with remote sandboxes |
| Sandbox | Docker/Podman for trusted pilot | untrusted tenancy → E2B/microVM platform |
| Artifacts | S3-compatible object store | retention/residency needs |
| Tracing | OpenTelemetry + Phoenix | choose Langfuse if integrated prompt/eval workflow fits better |
| UI | server-rendered web app/HTMX or small React app | complex realtime collaboration |
| Policy | versioned Python/TypeScript rules | multi-team policy authoring → OPA/Cedar |
| CI/CD | GitHub Checks/Actions + existing deploy system | none; integrate rather than replace |

## Pilot topology

One control-plane deployment, one Postgres, one object store, one worker pool, one sandbox provider/runtime, one GitHub App, one OTel collector, one Phoenix instance. Run in one region and one tenant boundary. Keep the schema tenant-aware from day one even if only one tenant exists.

# Phased roadmap

## Phase 0 — two weeks: harness and evidence baseline

- select 20–50 representative historical tasks across 2–3 repositories;
- make bootstrap/tests deterministic;
- define task/acceptance/evidence schemas;
- build a single-agent worktree runner;
- record full trajectories, cost, diff, tests, and human outcome;
- establish baseline against current human/agent workflow.

**Exit:** reproducible offline evaluation and no untracked code changes.

## Phase 1 — four to six weeks: production pilot

- modular monolith control plane;
- work items/events/attempts/leases/outbox;
- GitHub App and PR/check integration;
- planner/implementer/verifier;
- Docker or managed sandbox;
- policy router with two capability tiers;
- OTel plus operator timeline;
- manual approvals and kill switches;
- reconciler.

**Exit:** low/medium-risk tasks reliably produce reviewable PRs with complete proof bundles; no autonomous merge/deploy.

## Phase 2 — six to ten weeks: SDLC closure

- Linear/Jira/Slack intake and clarification;
- preview environments and e2e/browser evidence;
- independent model-family review for selected risks;
- prompt/model/harness datasets and experiments;
- secrets broker and egress policy;
- deployment integration, canary evidence, post-deploy observation;
- repository readiness scoring.

**Exit:** selected work flows from intake through monitored deployment with deterministic gates and human approvals.

## Phase 3 — after measured demand: safe scale

- DAG fan-out/in and integration attempts;
- durable workflow engine if required;
- capacity-aware scheduler;
- learned routing within constraints;
- stronger isolation/multi-tenancy;
- cross-repository plans;
- A2A external interoperability;
- advanced failure analytics and continuous eval maintenance.

**Exit:** scale improvements beat the Phase 2 system on accepted lead time and quality, not merely concurrency.

# Acceptance metrics for our own factory

Define target bands after measuring the baseline. Track at minimum:

- accepted PRs per attempted work item;
- first-pass verifier acceptance;
- human rework minutes;
- escaped defects/rollbacks;
- lead time and queue time;
- cost per accepted work item;
- evidence completeness;
- stale/orphan resource count;
- reconciliation repairs;
- unauthorized effect count (target: zero);
- route performance by task class;
- change failure rate and mean time to recover.

A feature is retained only if it improves one of these without materially degrading security, auditability, or operator comprehension.

---

# YouTube and talk evidence: what to watch and why

The following are the highest-value videos in the inspected set. Dates, channels, descriptions, and chapter metadata were retrieved directly from YouTube on 15 July 2026. Transcript retrieval was blocked from the research environment, so this section summarizes only official descriptions and chapters rather than quoting unavailable transcript text.

## Model-era capability

### [Meet GPT-5.6](https://www.youtube.com/watch?v=-MPGU2a67Ls) — OpenAI, 9 July 2026

**Why it matters:** first-party demonstration of a frontier model using programmatic tool calling, Max Reasoning, subagents, sandbox processing, parallel work, and reintegration to build and polish a complete game. Watch as evidence that complex multi-agent/tool use is becoming model-native rather than purely framework-imposed.

### [Meet Claude Fable 5](https://www.youtube.com/watch?v=Y9Wz2PV404E) — Anthropic, 9 June 2026

**Why it matters:** official launch framing for days-long focus on complex tasks. Pair with Anthropic’s written release for the claims about millions of tokens, persistent file memory, and reduced helper scaffolding.

### [Introducing the Codex app](https://www.youtube.com/watch?v=HFM3se4lNiw) — OpenAI, 2 February 2026

**Why it matters:** official view of an agentic command center: parallel agents, projects, worktrees, reusable skills, automations, review, deployment, and tracking what shipped.

### [Multitasking with Codex](https://www.youtube.com/watch?v=9ohXlkbXiM4) — OpenAI, 2 February 2026

**Why it matters:** concrete worktree pattern for delegating independent implementation tasks while preserving the developer’s primary workspace, then reviewing and applying PRs.

### [Claude Code best practices](https://www.youtube.com/watch?v=gv0WHhKelSE) — Anthropic, 21 February 2026

**Why it matters:** first-party guidance on parallel work, review with Claude, combining specialized subagents, and delegation in large-scale codebases.

### [Mastering Claude Code in 30 minutes](https://www.youtube.com/watch?v=6eBSHbLKuN0) — Anthropic, 26 May 2026

**Why it matters:** practical first-party guide to tool/repository usage. Useful for worker-harness design and operator training, not as a factory architecture by itself.

## Software factories and multi-agent architecture

### [Software Factories](https://www.youtube.com/watch?v=htM02KMNZnk) — AI Engineer, World’s Fair 2026, 3 July 2026

**Why it matters:** direct treatment of software factories as a new engineering category. Use to understand the shift from individual agent supervision to a production system around autonomous work.

### [The Multi-Agent Architecture That Actually Ships](https://www.youtube.com/watch?v=ow1we5PzK-o) — AI Engineer / Factory, 7 July 2026

**Why it matters:** the strongest architecture talk in the set. Official chapters cover multi-agent roles, validator contracts, structured handoffs, model selection by role, autonomy versus human control, the orchestrator, serial execution over naive parallelism, and mission control.

### [What will software development look like in 2026?](https://www.youtube.com/watch?v=UoxjPQ2dvK4) — OpenHands, 30 June 2025

**Why it matters:** OpenHands’ forward-looking view of agentic software development, useful for comparing interaction patterns with the project’s later control-center direction.

### [Stop Shipping Slop: Test Driven AI Development](https://www.youtube.com/watch?v=y60vYnBAvBI) — OpenHands, 26 May 2026

**Why it matters:** reinforces that agent quality depends on a feedback system and explicit test method. The official description states the key lesson: tell the agent how to test.

### [From Agentic Coding to Agentic Software Development](https://www.youtube.com/watch?v=onVn-lnHZ9s) — GitHub, 15 April 2026

**Why it matters:** first-party GitHub view of end-to-end agentic development across planning, coding, review, and repository workflows.

### [Multi-Agent Workflows in VS Code](https://www.youtube.com/watch?v=J5KTpq7hVn4) — Visual Studio Code, 5 February 2026

**Why it matters:** official demonstration of agent HQ, custom agents, handoffs, parallel background agents, and cloud agents inside the developer environment.

### [Microsoft Agent Framework](https://www.youtube.com/watch?v=ob-TOPfQmbk) — GitHub, 3 March 2026

**Why it matters:** concise first-party overview of Microsoft’s unified successor direction for AutoGen/Semantic Kernel users, including multi-agent workflows.

### [How the GitHub Copilot coding agent works](https://www.youtube.com/watch?v=1GVBRhDI5No) — GitHub, 20 November 2025

**Why it matters:** useful product reference for issue assignment, ephemeral development environment, PR creation, GitHub Actions, branch protections, security validation, and audit logs.

## Workflow and evaluation

### [The 9-Month AI Developer Workflow](https://www.youtube.com/watch?v=-QFHIoCo-Ko) — AI Engineer / Matt Pocock, 3 July 2026

**Why it matters:** unusually complete lifecycle: research, grill, PRD, tracer-bullet issues, TDD, human review, deployment, monitoring, and codebase design for agent effectiveness. This is a practical bridge between model demos and factory SDLC.

### [Terminal-Bench: Testing Agents in Real Environments](https://www.youtube.com/watch?v=rTuU8FUlIvY) — AI Engineer, World’s Fair 2026, 3 July 2026

**Why it matters:** evaluation in realistic terminal environments. A factory needs trajectory and environment benchmarks, not only text benchmarks.

### [The New Skill of Agentic Engineering](https://www.youtube.com/watch?v=96jN2OCOfLs) — Y Combinator / Andrej Karpathy, 25 March 2026

**Why it matters:** explains the emerging human skill of orchestrating agents and managing autonomy. Useful for operator UX and team operating-model decisions.

### [Spec-Driven Development with AI Coding Agents](https://www.youtube.com/watch?v=mViFYTwWvcM) — Augment Code, 6 November 2025

**Why it matters:** spec-first development and task decomposition are central to dependable autonomous work. Compare with StrongDM Attractor’s natural-language specifications and our acceptance-contract approach.

## Framework architecture foundations

### [Architecting Multi-Agent Systems](https://www.youtube.com/watch?v=j_l-9uNX2SA) — Google Cloud Tech, 6 January 2026

**Why it matters:** first-party Google architecture discussion for multi-agent systems; pair with Google ADK 2.0’s current graph and Task API documentation.

### [From Prompts to Production: Startup Multi-Agent Workflows](https://www.youtube.com/watch?v=7FjVoGD3K-Y) — Google Cloud Tech, 25 June 2026

**Why it matters:** production-oriented Google Cloud framing of startup multi-agent workflows, useful for operationalizing agent/workflow separation rather than remaining at demo level.

### [How Multi-Agent Systems Actually Work](https://www.youtube.com/watch?v=sWH0T4Zez6I) — IBM Technology, 25 June 2025

**Why it matters:** accessible conceptual grounding in supervisor, handoff, routing, teams, and autonomy patterns. Use for onboarding, not as evidence of production guarantees.

## Recommended viewing order

For a focused two-hour architecture review:

1. OpenAI GPT-5.6 demo — capability shift.
2. Anthropic Fable 5 launch plus written release — long-horizon shift.
3. Factory multi-agent architecture — orchestration and validation.
4. OpenAI Symphony README/demo — factory control-plane reference.
5. Matt Pocock workflow — end-to-end SDLC.
6. mini-SWE-agent README — anti-bloat reset.
7. Terminal-Bench — evaluation realism.
8. GitHub coding-agent internals — repository security/integration reference.

# Research limitations and confidence

## High-confidence conclusions

- Work-item state, isolation, proof, deterministic policy, and audit should live outside the model.
- Minimal workers have become more competitive as models improve.
- Worktrees plus sandboxes are complementary boundaries.
- Validation contracts and independent evidence are more important than increasing agent count.
- Model routing should be role/risk/budget-aware and evaluation-driven.
- OpenTelemetry plus a domain event ledger provides better observability than either alone.
- Existing GitHub/CI/CD/deployment systems should remain authoritative surfaces.

These conclusions appear across multiple independent first-party repositories and videos.

## Medium-confidence conclusions

- Serial execution is the best default for most complex feature work.
- A modular monolith control plane will outperform a microservice start for most teams.
- OpenAI Agents SDK, Claude Agent SDK, OpenHands SDK, Google ADK, Microsoft Agent Framework, and LangGraph are the strongest modern component candidates.

These are recommendations dependent on team stack, threat model, and scale.

## Claims requiring direct pilot validation

- project-reported benchmark superiority or token savings;
- days-long autonomous reliability on the user’s repositories;
- vendor sandbox isolation, residency, and cost properties;
- learned routing gains;
- self-improving swarm claims;
- enterprise security/governance breadth described by rapidly evolving projects.

The right next step is not another framework comparison. It is a controlled pilot using representative tasks and the evidence schema in this report.

---

# Source register

All sources below were directly enumerated or inspected on 15 July 2026. Repository metrics are time-sensitive. “Latest release” means the latest release returned by the GitHub API; absence does not prove a project has no package release.

## GitHub repositories (50)

| Repository | Stars | Forks | Language | License | Latest release | Last push |
|---|---:|---:|---|---|---|---|
| [anomalyco/opencode](https://github.com/anomalyco/opencode) | 186,061 | 23,288 | TypeScript | MIT | v1.18.1 | 2026-07-15 |
| [anthropics/claude-code](https://github.com/anthropics/claude-code) | 137,941 | 22,246 | Python | — | v2.1.210 | 2026-07-14 |
| [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands) | 80,858 | 10,324 | Python | NOASSERTION | cloud-1.46.1 | 2026-07-15 |
| [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | 77,101 | 10,479 | Python | MIT | v2.0.0 | 2026-07-15 |
| [daytonaio/daytona](https://github.com/daytonaio/daytona) | 72,256 | 5,661 | — | — | v0.190.0 | 2026-07-09 |
| [geekan/MetaGPT](https://github.com/FoundationAgents/MetaGPT) | 69,382 | 8,844 | Python | MIT | v0.8.1 | 2026-01-21 |
| [cline/cline](https://github.com/cline/cline) | 64,683 | 6,918 | TypeScript | Apache-2.0 | cli-v3.0.40 | 2026-07-15 |
| [ruvnet/ruflo](https://github.com/ruvnet/ruflo) | 64,485 | 7,666 | TypeScript | MIT | v3.30.2 | 2026-07-14 |
| [microsoft/autogen](https://github.com/microsoft/autogen) | 59,748 | 8,995 | Python | CC-BY-4.0 | python-v0.7.5 | 2026-04-15 |
| [crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) | 55,563 | 7,837 | Python | MIT | 1.15.2 | 2026-07-15 |
| [Aider-AI/aider](https://github.com/Aider-AI/aider) | 47,399 | 4,733 | Python | Apache-2.0 | v0.86.0 | 2026-05-22 |
| [wshobson/agents](https://github.com/wshobson/agents) | 37,929 | 4,077 | Python | MIT | — | 2026-07-14 |
| [Yeachan-Heo/oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 37,783 | 3,409 | TypeScript | MIT | v4.15.4 | 2026-07-15 |
| [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) | 37,349 | 6,257 | Python | MIT | 1.2.9 | 2026-07-15 |
| [firecracker-microvm/firecracker](https://github.com/firecracker-microvm/firecracker) | 35,485 | 2,506 | Rust | Apache-2.0 | v1.16.1 | 2026-07-15 |
| [continuedev/continue](https://github.com/continuedev/continue) | 34,889 | 5,050 | TypeScript | Apache-2.0 | v2.0.0-vscode | 2026-07-15 |
| [OpenBMB/ChatDev](https://github.com/OpenBMB/ChatDev) | 33,740 | 4,199 | Python | Apache-2.0 | v2.2.0 | 2026-06-29 |
| [Yeachan-Heo/oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex) | 32,023 | 2,482 | TypeScript | — | v0.20.1 | 2026-07-15 |
| [langfuse/langfuse](https://github.com/langfuse/langfuse) | 31,195 | 3,289 | TypeScript | NOASSERTION | v3.213.0 | 2026-07-15 |
| [getzep/graphiti](https://github.com/getzep/graphiti) | 28,750 | 2,903 | Python | Apache-2.0 | v0.29.2 | 2026-07-15 |
| [microsoft/semantic-kernel](https://github.com/microsoft/semantic-kernel) | 28,314 | 4,680 | C# | MIT | dotnet-1.78.0 | 2026-07-10 |
| [openai/openai-agents-python](https://github.com/openai/openai-agents-python) | 27,926 | 4,329 | Python | MIT | v0.18.2 | 2026-07-15 |
| [BloopAI/vibe-kanban](https://github.com/BloopAI/vibe-kanban) | 27,389 | 2,907 | Rust | Apache-2.0 | v0.1.44-20260424091429 | 2026-04-24 |
| [openai/symphony](https://github.com/openai/symphony) | 25,968 | 2,629 | Elixir | Apache-2.0 | — | 2026-06-09 |
| [a2aproject/A2A](https://github.com/a2aproject/A2A) | 24,801 | 2,506 | Shell | Apache-2.0 | v1.0.1 | 2026-07-15 |
| [RooCodeInc/Roo-Code](https://github.com/RooCodeInc/Roo-Code) | 24,342 | 3,371 | TypeScript | Apache-2.0 | v3.54.0 | 2026-05-15 |
| [PrefectHQ/prefect](https://github.com/PrefectHQ/prefect) | 23,390 | 2,410 | Python | Apache-2.0 | 3.7.8 | 2026-07-15 |
| [google/adk-python](https://github.com/google/adk-python) | 20,620 | 3,694 | Python | Apache-2.0 | v2.4.0 | 2026-07-15 |
| [SWE-agent/SWE-agent](https://github.com/SWE-agent/SWE-agent) | 19,818 | 2,167 | Python | MIT | v1.1.0 | 2026-07-13 |
| [microsoft/agent-lightning](https://github.com/microsoft/agent-lightning) | 17,391 | 1,523 | Python | MIT | v0.3.0 | 2026-04-29 |
| [cft0808/edict](https://github.com/cft0808/edict) | 16,212 | 1,704 | Python | MIT | — | 2026-07-06 |
| [dagster-io/dagster](https://github.com/dagster-io/dagster) | 15,840 | 2,195 | Python | Apache-2.0 | 1.13.13 | 2026-07-15 |
| [e2b-dev/E2B](https://github.com/e2b-dev/E2B) | 12,984 | 965 | Python | Apache-2.0 | @e2b/cli@2.13.3 | 2026-07-15 |
| [microsoft/agent-framework](https://github.com/microsoft/agent-framework) | 12,132 | 2,036 | Python | MIT | python-1.11.0 | 2026-07-15 |
| [Arize-ai/phoenix](https://github.com/Arize-ai/phoenix) | 10,571 | 986 | Python | NOASSERTION | arize-phoenix-v18.0.0 | 2026-07-15 |
| [modelcontextprotocol/specification](https://github.com/modelcontextprotocol/modelcontextprotocol) | 8,599 | 1,650 | TypeScript | NOASSERTION | 2025-11-25 | 2026-07-15 |
| [anthropics/claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python) | 7,636 | 1,177 | Python | MIT | v0.2.119 | 2026-07-15 |
| [kyegomez/swarms](https://github.com/kyegomez/swarms) | 6,943 | 959 | Python | Apache-2.0 | 6.8.1 | 2026-07-13 |
| [microsoft/TaskWeaver](https://github.com/microsoft/TaskWeaver) | 6,173 | 781 | Python | MIT | v0.0.1 | 2026-03-23 |
| [SWE-agent/mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) | 5,806 | 805 | Python | MIT | v2.4.5 | 2026-07-14 |
| [ag2ai/ag2](https://github.com/ag2ai/ag2) | 4,774 | 673 | Python | Apache-2.0 | v1.0.0b0 | 2026-07-14 |
| [VRSEN/agency-swarm](https://github.com/VRSEN/agency-swarm) | 4,481 | 1,056 | Python | MIT | v1.10.3 | 2026-07-14 |
| [Kocoro-lab/Shannon](https://github.com/Kocoro-lab/Shannon) | 2,104 | 335 | Go | MIT | v0.5.1 | 2026-06-08 |
| [docker/mcp-gateway](https://github.com/docker/mcp-gateway) | 1,486 | 248 | Go | MIT | — | 2026-07-09 |
| [jayminwest/overstory](https://github.com/jayminwest/overstory) | 1,332 | 211 | TypeScript | MIT | v0.11.0 | 2026-05-28 |
| [strongdm/attractor](https://github.com/strongdm/attractor) | 1,242 | 193 | — | Apache-2.0 | — | 2026-03-17 |
| [temporalio/sdk-python](https://github.com/temporalio/sdk-python) | 1,131 | 205 | Python | MIT | 1.30.0 | 2026-07-14 |
| [patoles/agent-flow](https://github.com/patoles/agent-flow) | 1,058 | 116 | TypeScript | Apache-2.0 | v0.9.1 | 2026-07-11 |
| [Factory-AI/factory](https://github.com/Factory-AI/factory) | 1,027 | 82 | — | — | — | 2026-07-15 |
| [OpenHands/software-agent-sdk](https://github.com/OpenHands/software-agent-sdk) | 901 | 351 | Python | MIT | v1.36.1 | 2026-07-15 |

## YouTube videos (23)

Official metadata, descriptions, and chapter lists were inspected. Transcript retrieval failed because YouTube blocked the transcript API from the cloud IP; the report therefore does not quote unavailable transcript text.

| Video | Channel | Upload date | Duration | Views at research date |
|---|---|---|---:|---:|
| [Introducing ChatGPT Work, powered by Codex and GPT-5.6](https://www.youtube.com/watch?v=Wq45rvPGNHs) | OpenAI | 2026-07-09 | 35m | 367890 |
| [Meet GPT-5.6](https://www.youtube.com/watch?v=-MPGU2a67Ls) | OpenAI | 2026-07-09 | 1m | 120620 |
| [WF2026: Software Factories & Keynotes ft. Microsoft, OpenAI, OpenClaw, Z.ai (GLM), MiniMax, HF](https://www.youtube.com/watch?v=htM02KMNZnk) | AI Engineer | 2026-07-01 | 8h 36m | 58518 |
| [From prompts to production: Startup multi-agent workflows](https://www.youtube.com/watch?v=7FjVoGD3K-Y) | Google Cloud Tech | 2026-06-25 | 35m | 288 |
| [Introducing Claude Fable 5](https://www.youtube.com/watch?v=Y9Wz2PV404E) | Anthropic | 2026-06-09 | 1m | 763602 |
| [Intro to multi-agent systems with ADK](https://www.youtube.com/watch?v=0Z0GUDakR_A) | Google Cloud Tech | 2026-06-08 | 11m | 13724 |
| [The Multi-Agent Architecture That Actually Ships — Luke Alvoeiro, Factory](https://www.youtube.com/watch?v=ow1we5PzK-o) | AI Engineer | 2026-05-06 | 18m | 187992 |
| [Andrej Karpathy: From Vibe Coding to Agentic Engineering w/ Stephanie Zhan](https://www.youtube.com/watch?v=96jN2OCOfLs) | Sequoia Capital | 2026-04-29 | 29m | 1406647 |
| [Full Walkthrough: Workflow for AI Coding — Matt Pocock](https://www.youtube.com/watch?v=-QFHIoCo-Ko) | AI Engineer | 2026-04-24 | 1h 36m | 1187452 |
| [Stop Shipping Slop: The Future of AI Code Is Quality](https://www.youtube.com/watch?v=y60vYnBAvBI) | OpenHands | 2026-03-31 | 57m | 935 |
| [Multi-agent workflows in VS Code](https://www.youtube.com/watch?v=J5KTpq7hVn4) | Visual Studio Code | 2026-03-18 | 5m | 95904 |
| [Spec-Driven Development: AI Assisted Coding Explained](https://www.youtube.com/watch?v=mViFYTwWvcM) | IBM Technology | 2026-02-28 | 8m | 364752 |
| [Multitasking with the Codex app](https://www.youtube.com/watch?v=9ohXlkbXiM4) | OpenAI | 2026-02-06 | 3m | 53600 |
| [Introducing the Codex app](https://www.youtube.com/watch?v=HFM3se4lNiw) | OpenAI | 2026-02-02 | 4m | 457217 |
| [Architecting multi-agent systems](https://www.youtube.com/watch?v=j_l-9uNX2SA) | Google Cloud Tech | 2026-01-06 | 3m | 51486 |
| [Multi Agent Systems Explained: How AI Agents & LLMs Work Together](https://www.youtube.com/watch?v=sWH0T4Zez6I) | IBM Technology | 2025-12-15 | 7m | 73268 |
| [Build apps & agents that scale with VS Code, GitHub Copilot, and Agent Framework](https://www.youtube.com/watch?v=ob-TOPfQmbk) | GitHub | 2025-11-05 | 31m | 23805 |
| [Terminal-Bench: Pushing Claude Code, OpenAI Codex, Factory Droid, et al to the limits](https://www.youtube.com/watch?v=rTuU8FUlIvY) | Latent Space | 2025-10-18 | 35m | 3796 |
| [Demo: end-to-end agentic development with GitHub Copilot](https://www.youtube.com/watch?v=onVn-lnHZ9s) | GitHub | 2025-08-26 | 5m | 73330 |
| [Claude Code best practices \| Code w/ Claude](https://www.youtube.com/watch?v=gv0WHhKelSE) | Anthropic | 2025-07-31 | 25m | 528381 |
| [What will software development look like in 2026?](https://www.youtube.com/watch?v=UoxjPQ2dvK4) | OpenHands | 2025-06-30 | 42m | 2945 |
| [How the GitHub Copilot coding agent works \| GitHub Checkout](https://www.youtube.com/watch?v=1GVBRhDI5No) | GitHub | 2025-05-30 | 6m | 64992 |
| [Mastering Claude Code in 30 minutes](https://www.youtube.com/watch?v=6eBSHbLKuN0) | Anthropic | 2025-05-22 | 28m | 1487782 |

## Machine-readable evidence

- `sources/source_inventory.csv` — normalized register of all 73 GitHub/YouTube source records.
- `sources/github-canonical-metadata.json` — live GitHub API snapshot.
- `sources/readmes/` — downloaded README evidence for the 50 repositories.
- `sources/youtube-canonical-metadata.json` — video metadata, descriptions, and chapters.
- `sources/project_assessments_enriched.json` — qualitative assessment records used by the interactive matrix.

---

*Research package generated from live source inspection on 15 July 2026. See `sources/source_inventory.csv` for the normalized evidence register.*
