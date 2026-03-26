# E46b FAQ

## Is ACP another coding agent?
No.
ACP is the control plane around agent work:
policy, verification, routing and settlement.

## Does ACP write code?
Workers/agents may write code.
ACP governs the flow and the conditions under which that work is accepted and paid.

## Why merge-gated settlement?
Because “an agent produced a diff” is not enough.
A result becomes economically final only after it is merged.

## Is ACP a marketplace?
Not yet.
Today ACP is a control and settlement layer, not a public open marketplace.

## Is ACP production-ready?
ACP is in a controlled pilot stage.
The core execution/validation/merge/settlement flow is already validated in multiple controlled demos and pilots.

## What kinds of tasks fit ACP today?
- docs
- tests
- tiny refactors
- tiny bugfixes with clear test signal

## What does ACP do that feels differentiated?
It adds policy, validation, routing and settlement on top of agent work, instead of only generating code.

## Why not just use a coding agent directly?
Because generating code is only part of the problem.
The harder part is governing:
- what is allowed
- who can do it
- how it is validated
- when it is published
- when it gets paid
