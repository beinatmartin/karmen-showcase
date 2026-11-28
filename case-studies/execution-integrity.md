# Execution integrity

A timeout tells the caller that its wait has ended. To decide what to do next, the Core needs to know how far the attempt got.

## Before admission

The Core checks whether an action may proceed. While those checks are pending, the deadline can expire. In the recorded software test, the wait was released after expiry. The attempt stayed closed and sent no command.

## After dispatch

A second test allowed the command to go out and withheld the reply past the deadline. The Core reported an unknown outcome. A late reply and a subsequent resume did not dispatch the command again. Repeating a request at this point could repeat an effect that already happened.

## What the evidence covers

These observations come from a targeted software verification recorded for the stable Core. They concern coordination of a particular attempt within a running Core. A transport acknowledgement, a physical effect and recovery across independent processes each need their own evidence. Distributed exactly-once execution and physical device behaviour are outside the scope of these tests.

[Back to Karmen](../README.md)
