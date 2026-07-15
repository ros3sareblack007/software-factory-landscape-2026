# Building the 2026 Agentic Software Factory

Evidence-backed research on multi-agent orchestration, coding-agent harnesses, software-factory control planes, durable execution, model routing, context engineering, isolation, quality gates, observability, security, and the end-to-end agentic SDLC.

**Research date:** 15 July 2026<br>
**Coverage:** 50 GitHub repositories, 23 YouTube videos, 33 deep project profiles<br>
**Prepared for:** Michail Varouchakis

## Read the report

- **Interactive report:** https://ros3sareblack007.github.io/software-factory-landscape-2026/
- **Markdown:** [downloads/software-factory-landscape-2026.md](downloads/software-factory-landscape-2026.md)
- **DOCX:** [downloads/software-factory-landscape-2026.docx](downloads/software-factory-landscape-2026.docx)
- **Source inventory:** [data/source_inventory.csv](data/source_inventory.csv)
- **Structured project assessments:** [data/project_assessments.json](data/project_assessments.json)

## Executive recommendation

Build a thin, event-ledgered control plane around replaceable coding-agent workers. Start with a modular monolith, separately scalable workers and sandboxes, explicit work/attempt/lease state, one branch/worktree/sandbox per attempt, evidence-backed quality gates, and policy-controlled external effects. Add multi-agent fan-out only when decomposition, isolation, specialization, or independent verification justify it.

Do **not** begin with a giant agent framework, a universal ontology, a workflow DSL, a custom model gateway, or dozens of cooperating personas.

## Verification

The interactive artifact was tested at 1440px and 390px viewports. Browser checks exercised search, matrix filtering, profile expand/collapse, internal anchors, console errors, and horizontal page overflow. External report links were checked or verified through collected YouTube metadata. Machine-readable results are under [`verification/`](verification/).

## Review

This repository intentionally keeps the research package reviewable: the report and source data are proposed through a review branch/PR, while the static site is deployed from `gh-pages`.
