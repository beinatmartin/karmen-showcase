<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Karmen — Intelligence under your control" src="assets/header-light.svg" width="100%">
</picture>

# Intelligence under your control.

Karmen is an independently developed personal AI system built around a locally operated core. It explores how a language model can assist a person without becoming the authority over their data or actions.

The project separates inference, authorization and execution, with an emphasis on ownership, modularity and predictable behavior when things go wrong.

> This repository is a public engineering case study. The original implementation remains private.

## 01 — Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <img alt="Conceptual architecture: clients connect to a core that coordinates inference, authorized tools, memory and history" src="assets/architecture-light.svg" width="100%">
</picture>

**The model proposes. The Core decides.**

The core coordinates requests, validates model output and applies execution policies. Inference is replaceable; memory and action history remain separate from the model runtime.

## 02 — Engineering decisions

| Principle | Implementation approach |
| --- | --- |
| Local intelligence | Replaceable inference provider with local model support |
| Human authority | Tool validation and confirmation according to policy |
| Data ownership | Consent-based personal memory with editing and deletion |
| Reliability | Explicit execution states and conservative recovery |

## 03 — Engineering challenge

### When a timeout is not a failure

A missing response does not necessarily mean an action failed. Retrying an action that may already have taken effect can duplicate its consequences.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/execution-dark.svg">
  <img alt="Timeout before admission: not sent. Timeout after admission: potentially unknown outcome." src="assets/execution-light.svg" width="100%">
</picture>

Karmen distinguishes an action prevented before dispatch from one whose outcome may be unknown. Recovery preserves that uncertainty instead of automatically repeating a potentially completed operation.

[Execution integrity](case-studies/execution-integrity.md) · [Local intelligence](case-studies/local-intelligence.md)

## 04 — Development status

| Stage | Scope |
| --- | --- |
| **v0.3.0 — Stable foundation** | Local inference, consent-based memory, supervised tools and action history |
| **v0.4 — In development** | Device identity and ephemeral conversation continuity across desktop and mobile |
| **Future work** | Cross-device routing, recovery and physical integration |

Software contract tests and real-model evaluations are treated separately. Conversational quality in Spanish and Basque remains an open evaluation goal. The complete physical deployment has not yet been validated.

## 05 — Technology

Python · Pydantic · FastAPI · SQLite · WebSocket · llama.cpp · GGUF · Qt · JavaScript · PWA

---

Designed and developed by [Beñat Martín Ulanga](https://github.com/beinatmartin).

*Independent by Design.*
