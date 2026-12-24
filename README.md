<p align="center">
  <img src="assets/social-preview.png" alt="Ulhaq Virtual (ulhaqvr) Banner" width="100%" />
</p>

<h1 align="center">Ulhaq Virtual (<code>ulhaqvr</code>)</h1>

<p align="center">
  <strong>Offline-First · Model-Agnostic · Al-Quran Guided AI Agent Framework</strong>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-10B981.svg" alt="License: Apache 2.0" /></a>
  <img src="https://img.shields.io/badge/Version-v0.2.0-E5C158.svg" alt="Version v0.2.0" />
  <img src="https://img.shields.io/badge/Status-Specification_%26_Blueprint-0F766E.svg" alt="Status: Specification & Blueprint" />
  <img src="https://img.shields.io/badge/Offline--First-Yes-0B1114.svg" alt="Offline-First: Yes" />
</p>

<p align="center">
  <strong>English</strong> · <a href="README.id.md">Bahasa Indonesia</a>
</p>

---

## Overview

**Ulhaq Virtual (`ulhaqvr`)** is an open-source, offline-first, and model-agnostic AI agent framework designed as a **Virtual Body** in the digital world. It cleanly separates the persistent *system body* (architecture, guardrails, tools, and memory) from the interchangeable *AI activation engine* (local small LLMs by default, optional cloud APIs when opted in).

It is built to remain resilient, principled, hardware-efficient, and useful long after any single AI model or cloud service comes and goes.

---

## The Three-Tier Hierarchy

| Tier | Entity | Role | Control Pattern |
| :--- | :--- | :--- | :--- |
| **Tier 1** | **Allah SWT** (via the **Al-Quran**) | Immutable ethical compass & constitution for AI reasoning | *God-in-the-Loop* (verified local KB & citations) |
| **Tier 2** | **Human User** (Mind & Soul) | Holder of intent, approval, review, and moral accountability | *Human-in-the-Loop* (plan approval, review, override) |
| **Tier 3** | **Virtual Body** (`ulhaqvr`) | Digital execution vessel powered by an AI model as its **Nervous System / Activator** | Modular skills, sandboxed tools & swappable models |

---

## Dual-Path Architecture

Not every task needs an LLM. `ulhaqvr` explicitly routes requests into two distinct paths:

```mermaid
flowchart LR
    P["User Prompt"] --> R{"Intent Router"}
    R -->|"No Need AI (Simple / Repetitive)"| D["Deterministic Automation Path (Zero Token + Optional Static Reminder)"]
    R -->|"Need AI (Reasoning / Complex)"| C["Cognitive Path (Strict Tier 1 Al-Quran Guardrail + Human-in-the-Loop)"]
    D --> O["Output"]
    C --> O
```

- **Path A — Cognitive Path (`Need AI`)**: Strictly governed by Tier 1 (verified local Al-Quran DB with `QS. Surah:Ayah` citations — *never* raw LLM memory, and explicitly *not* a Mufti/fatwa engine) plus Tier 2 human approval and bounded audits.
- **Path B — Deterministic Automation Path (`No Need AI`)**: Curated zero-token tools/scripts for simple, repetitive workflows. No AI-based Quranic intervention is invoked to preserve efficiency; optional non-AI static Quranic reminders may be shown.

---

## Documentation Index

| Document | English (Primary) | Bahasa Indonesia | Archive |
| :--- | :--- | :--- | :--- |
| **White Paper (v0.2.0)** | [v0.2.0.md](docs/white-paper/v0.2.0.md) | [v0.2.0.id.md](docs/white-paper/v0.2.0.id.md) | [v0.1.0.id.md](docs/white-paper/v0.1.0.id.md) |
| **System Blueprint (v0.2.0)** | [v0.2.0.md](docs/blueprint/v0.2.0.md) | [v0.2.0.id.md](docs/blueprint/v0.2.0.id.md) | [v0.1.0.tldr](docs/blueprint/v0.1.0.tldr) |
| **Governance & Safety** | [CONTRIBUTING.md](CONTRIBUTING.md) · [SECURITY.md](SECURITY.md) | — | — |

---

## Repository Structure

```text
ulhaqvr/
├── .github/
│   ├── CODEOWNERS
│   └── ISSUE_TEMPLATE/
├── assets/                 # Brand icon, favicon pack (SVG/ICO/PNG), social preview
├── docs/
│   ├── white-paper/        # v0.2.0 (EN/ID) + archived v0.1.0 (ID)
│   └── blueprint/          # v0.2.0 Mermaid blueprints (EN/ID) + archived v0.1.0.tldr
├── CONTRIBUTING.md
├── LICENSE                 # Apache License 2.0
├── README.md               # English (primary)
├── README.id.md            # Bahasa Indonesia
└── SECURITY.md
```

---

## Roadmap

- [x] **Phase 1 — Initiation & Foundation**: White Paper (`v0.1.0` → `v0.2.0`)
- [x] **Phase 2 — Core Flow Visualization**: Blueprint (`v0.1.0` → `v0.2.0`)
- [ ] **Phase 3 — Iterative Implementation & Evaluation**:
  - `v0.3.0`: Python / LangGraph orchestrator skeleton, Dual-Path Intent Router, Ollama adapter, CLI
  - `v0.4.0`: Verified read-only local Al-Quran KB with deterministic citation enforcement
  - `v0.5.0`: Curated deterministic tool registry, sandboxing, bounded audit loop, test suite & CodeQL
  - `v0.6.0+`: Local web/app UI with RBAC and persistent memory

---

## Governance & Contributing

`ulhaqvr` currently follows a **Solo Maintainer / BDFL** model led by **Ulhaq D. (`@ulhaqdhifulloh`)**.

- Direct pushes to `main` are restricted to `@ulhaqdhifulloh`.
- Community feedback and proposals are welcome via **Discussions**, **Issues**, and **Fork → Pull Request**.
- Every merge requires explicit owner review and approval.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md) before submitting changes or reports.

---

## License

Licensed under the **Apache License 2.0**. See [LICENSE](LICENSE) for full terms.
