# Contributing to Ulhaq Virtual (`ulhaqvr`)

Thank you for your interest in **Ulhaq Virtual (`ulhaqvr`)**!

## Governance Model: Solo Maintainer (BDFL)

`ulhaqvr` is currently developed and stewarded under a **Solo Maintainer / BDFL (Benevolent Dictator For Life)** governance model by **Ulhaq D. (`@ulhaqdhifulloh`)**.

To keep the project's vision, architectural integrity, and safety principles coherent during its foundational phase:

- Direct push access to this repository is restricted exclusively to `@ulhaqdhifulloh`.
- External collaborators do **not** push branches directly to the upstream repository.
- **Every merge into `main` requires explicit review and approval from `@ulhaqdhifulloh`.**

## How to Contribute

Even during the solo-maintainer phase, thoughtful feedback and proposals are welcome through these channels:

1. **Discussions** — Share architectural ideas, philosophical feedback on the white paper, or ask questions without creating noise in the issue tracker.
2. **Issues** — Report bugs, documentation typos, or propose scoped improvements using the provided issue templates.
3. **Fork & Pull Request** — If you would like to propose a concrete change:
   1. **Fork** `ulhaqdhifulloh/ulhaqvr` to your own GitHub account.
   2. Create a feature branch inside **your fork** (e.g., `docs/fix-typo` or `feat/tool-name`).
   3. Keep your Pull Request small, focused, and clearly described.
   4. Open a **Pull Request** targeting `main` and wait for maintainer review.

## Core Principles for All Contributions

Any accepted contribution must respect the foundations defined in the [White Paper v0.2.0](docs/white-paper/v0.2.0.md) and [Blueprint v0.2.0](docs/blueprint/v0.2.0.md):

1. **Dual-Path Discipline**
   - Changes to the **Cognitive Path (`Need AI`)** must uphold Tier 1 (Al-Quran Guardrail via verified local sources + citations) and Tier 2 (Human-in-the-Loop approval/review).
   - Changes to the **Deterministic Automation Path (`No Need AI`)** must remain lightweight, zero-token, and strictly bounded as safe curated tools.
2. **Offline-First & Efficiency** — Core capabilities should run locally without mandatory internet access or heavy hardware assumptions; online features must degrade gracefully.
3. **Model-Agnostic Design** — Avoid hard-coding vendor lock-in to any single commercial AI provider.
4. **Clean Repository Hygiene** — Never commit secrets (`.env`, API keys), large model weights (`*.gguf`, `*.bin`, `*.safetensors`), or private raw notes (`raw/`).
5. **Bilingual Documentation** — Major documentation updates should keep **English (`*.md`)** as primary and update the corresponding **Bahasa Indonesia (`*.id.md`)** version whenever practical.

## License

By contributing to `ulhaqvr`, you agree that your contributions will be licensed under the **Apache License 2.0** (see [LICENSE](LICENSE)).
