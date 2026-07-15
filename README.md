# Building the 2026 Agentic Software Factory

Evidence-backed research on multi-agent orchestration, coding-agent harnesses, software-factory control planes, durable execution, model routing, context engineering, isolation, quality gates, observability, security, and the end-to-end agentic SDLC.

**Research date:** 15 July 2026<br>
**Coverage:** 57 GitHub repositories, 23 YouTube videos, 40 deep project profiles, 80 normalized source records<br>
**Prepared for:** Michail Varouchakis

## Read the report

- **Interactive report:** https://htmlpreview.github.io/?https://github.com/ros3sareblack007/software-factory-landscape-2026/blob/review/agentic-software-factory-report/index.html
- **Google Doc — final executive reader edition:** https://docs.google.com/document/d/1GAaKUg1EWYZ5mgIKEqkFyraEbwTFvsaTlVBqS9HIG6w/edit?usp=drivesdk
- **Markdown:** [downloads/software-factory-landscape-2026.md](downloads/software-factory-landscape-2026.md)
- **DOCX:** [downloads/software-factory-landscape-2026.docx](downloads/software-factory-landscape-2026.docx)
- **Source inventory:** [data/source_inventory.csv](data/source_inventory.csv)
- **Structured project assessments:** [data/project_assessments.json](data/project_assessments.json)
- **GitHub metadata snapshot:** [data/github-canonical-metadata.json](data/github-canonical-metadata.json)
- **YouTube metadata snapshot:** [data/youtube-canonical-metadata.json](data/youtube-canonical-metadata.json)

## Executive recommendation

Build a thin transactional control plane around replaceable coding-agent workers. Start with normalized current-state tables, an immutable transition journal, transactional outbox/inbox, a minimal credential/effect gateway, separately scalable workers and sandboxes, isolated Git metadata for untrusted runs, trusted verification, and stable logical-effect identities across retries. Add multi-agent fan-out only when decomposition, isolation, specialization, or independent verification justify it.

Do **not** begin with a giant agent framework, a universal ontology, a workflow DSL, a custom model gateway, or dozens of cooperating personas.

## Verification

The interactive artifact was tested at 1440px and 390px viewports. Browser checks exercised search, category/recommendation filtering, reset, keyboard/click table sorting, all 40 profile expand/collapse controls, internal anchors, console errors, and horizontal page overflow. All 84 external report links passed, were access-controlled but valid, or were independently verified through collected YouTube metadata. Machine-readable results are under [`verification/`](verification/).

## Review

This repository intentionally keeps the research package reviewable: the report, source data, and verified static artifact are proposed through a review branch/PR. The current phone-friendly URL uses HTMLPreview over that public review branch; GitHub Pages activation remains a separate repository-setting step.
