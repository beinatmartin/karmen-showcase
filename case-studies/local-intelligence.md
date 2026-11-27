# Local intelligence

## The problem

A model can produce a structurally valid response that is still semantically inappropriate. A valid tool proposal is not necessarily an authorized action.

## The decision

Karmen separates the inference provider, runtime validation and execution policy. The stable implementation supports a deterministic provider and a local llama.cpp adapter. Model outputs are checked for structure and semantic consistency before applicable execution policies are evaluated.

Personal memory requires consent and remains distinct from conversation context and retrieved knowledge.

## Evaluation

Simulated providers test software contracts independently of real-model evaluations. Passing a contract test does not establish conversational quality. Model selection and Spanish/Basque language quality remain open evaluation goals.

[Back to Karmen](../README.md)
