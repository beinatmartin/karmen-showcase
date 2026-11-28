# Karmen

**Intelligence without surrendering control.**

Karmen is a personal AI project built around a locally operated Core. I want to be able to ask for help, see which actions I’ve authorised and change my mind about what the system remembers.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="720" alt="Intelligence under your control.">
</picture>

## 01 — Why Karmen exists

Telling an assistant something once and asking it to remember it are two different decisions. In Karmen, saving a personal memory requires consent. You can review it later, correct it or delete it. That small distinction shapes the rest of the system. A suggestion from a model still needs permission before it can become an action.

## 02 — Architecture of control

**The model proposes. The Core decides.**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg">
  <img src="assets/architecture-light.svg" width="600" alt="Inference sends a proposal to the Core. The Core checks permission before dispatching a tool and manages personal memory under consent.">
</picture>

The inference provider interprets a request and proposes a response or an action. The Core checks the proposal against the request and the applicable policy. Where confirmation is required, the decision comes back to the person. An authorised tool handles execution.

The provider is replaceable. Personal memory belongs to a separate store, and action history records what the Core knows about execution. Changing the model doesn’t give the new provider authority over either.

## 03 — When a timeout is not a failure

Imagine asking a device to start. The reply never arrives. Should Karmen send the command again?

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/execution-dark.svg">
  <img src="assets/execution-light.svg" width="600" alt="A timeout before admission prevents dispatch. After dispatch, a missing reply leaves the outcome unknown.">
</picture>

**Admission** is the point at which the Core lets an attempt proceed to dispatch. If the deadline expires before admission, the Core can still prevent the send. If the command has already gone out, the device may have acted. A missing reply leaves that outcome unknown. Retrying automatically could repeat the action.

[Follow the two attempts through recovery](case-studies/execution-integrity.md).

## 04 — Engineering evidence

- **Execution.** A recorded software test let the deadline expire while admission was pending. Releasing the wait still produced no send. In a second test the command went out once, the reply was late, and resuming the task produced no second send. The [execution case study](case-studies/execution-integrity.md) explains the scope of those observations.
- **Inference and memory.** The implementation checks the structure and meaning of model proposals before tool policy is applied. Targeted tests cover consent, correction and deletion of personal memories. The [local intelligence case study](case-studies/local-intelligence.md) explains what a simulated provider can establish and why Spanish and Basque conversation quality needs separate evaluation.

## 05 — What exists, what is next

**v0.3.0** is the documented stable foundation for local inference, supervised tools, consent-based memory and action history.

**v0.4** is in development. Device identity and short-lived conversation continuity are active work. There are software tests for a conversation moving between desktop and mobile clients. End-to-end continuity on physical devices remains to be validated.

**Physical integration and robotics** are future work. The device in the timeout example is illustrative. Karmen VR is a separate project with its own local gameplay logic.

## 06 — Philosophy

I’d like asking for help to leave you with room to decide what happens next. That matters most when something goes wrong. If the system can’t tell whether an action happened, you deserve to know that before it acts again.

[Beñat Martín Ulanga](https://github.com/beinatmartin)

Independent by Design. Human by Purpose.
