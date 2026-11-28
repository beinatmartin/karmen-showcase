# Local intelligence

A well-formed tool request can still ask for an inappropriate action. Karmen separates three decisions that would otherwise be easy to confuse.

1. **Inference.** A replaceable provider interprets the request. The stable implementation includes a deterministic provider for controlled inputs and an adapter for local inference with llama.cpp.
2. **Validation.** The Core checks the response structure and semantic constraints. A proposal can be rejected before any tool runs.
3. **Authorisation.** A valid proposal is evaluated against the applicable tool policy. Some actions require a person’s confirmation before dispatch.

## What a person can change

Personal memory is separate from conversational context and retrieved knowledge. Tests exercise the requirement for explicit consent to save a memory, as well as reviewing, correcting and deleting it. The model’s ability to suggest a memory does not grant permission to retain it.

## What the tests establish

A controlled provider can return a known proposal so a test can check how the Core handles it. This isolates the software contract from variations in the model’s output. Assessing whether a real model understood a speaker or responded well in Spanish or Basque requires separate evaluation. Those language-quality questions remain open.

[Back to Karmen](../README.md)
