# E45 Case Study

## What ACP does
ACP is a GitHub-native control plane for AI work:
- issue ingress
- policy checks
- execution
- validation
- PR publication
- merge-gated settlement

## Core thesis
ACP is not “another coding agent”.
ACP is the layer that makes agent work governable:
- what enters
- under which policies
- how it is verified
- when it is published
- when it gets paid

## Validated so far
ACP has already validated:
- issue webhook ingest
- merge webhook settlement
- fallback reconcile if issue webhook is missed
- guardrails:
  - allowlisted repos
  - allowlisted requesters
  - bounty caps
  - exposure caps
  - dual label gate
- multi-worker routing by profile
- operator cancel / void for live work
- no incorrect payouts in validated pilot flows

## Proven flow
issue
-> task
-> run
-> validation
-> PR
-> merge
-> settlement

And final payout only happens after merge.

## Why this matters
Generating code is becoming commodity.
What remains scarce is trusted execution:
- policy
- verification
- auditability
- settlement against real outcomes

## Product direction
Near-term:
- GitHub control plane for AI work
- verified outcomes
- merge-gated payout

Mid-term:
- routing and arbitration across multiple workers
- one final PR
- one final payout

## Current position
ACP is already strong enough for controlled pilots.
The next challenge is distribution and external validation, not basic plumbing.
