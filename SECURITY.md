# Security Policy

## Supported Versions

`ulhaqvr` is currently in its foundational architecture & specification phase (pre-1.0).

| Version | Supported | Notes |
| :--- | :---: | :--- |
| `v0.2.x` (`main`) | Yes | Active specification & upcoming MVP |
| `v0.1.x` (archived) | No | Initial draft archived for historical reference |

## Reporting a Vulnerability

If you discover a security vulnerability, safety bypass, or privacy risk in `ulhaqvr`:

**Please do NOT open a public GitHub Issue for active vulnerabilities.**

Instead, report it privately using **GitHub Private Vulnerability Reporting** (`Security` tab → `Report a vulnerability` on `ulhaqdhifulloh/ulhaqvr`).

Please include:
- A concise summary of the vulnerability and its potential impact.
- Minimal steps to reproduce (or a proof of concept).
- Affected component (if known).
- Suggested remediation (optional).

## Scope Highlights

Reports concerning any of the following are especially valuable:
- **Guardrail bypass / prompt injection** affecting the Tier 1 Al-Quran guardrail on the Cognitive Path (`Need AI`).
- **Hallucinated or tampered citations** originating from local knowledge base retrieval.
- **Tool sandboxing escapes** or unintended destructive actions in the Deterministic (`No Need AI`) or Agent Execution layers.
- **Access control / authentication bypass** in web or app interfaces.
- **Accidental secret leakage** (API keys, credentials, private tokens, or personal data).

## Response Expectations

As `ulhaqvr` is currently maintained by a solo maintainer (`@ulhaqdhifulloh`), reports are reviewed on a best-effort basis. We aim to acknowledge receipt within **7 days** and coordinate fixes transparently once confirmed.
