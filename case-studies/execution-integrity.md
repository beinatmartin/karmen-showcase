# Execution integrity

## The problem

A request can time out before dispatch or after an external action has been admitted. The same visible timeout can therefore represent different underlying outcomes.

## The decision

The stable core distinguishes execution admission from completion. Before admission, dispatch can be prevented. After admission, the outcome may remain unknown. Recovery respects that distinction rather than assuming a failed response means a failed action.

## Illustrative scenario

Imagine a request to start a fictional device. If the request is prevented before dispatch, no command is sent. If the acknowledgement is lost after admission, the device may already have started. An automatic retry is not necessarily safe.

## Validation and boundaries

The project records targeted tests of execution admission and recovery. These properties are scoped to coordination within a running core; they do not establish distributed exactly-once execution.

[Back to Karmen](../README.md)
