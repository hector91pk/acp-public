# E46b Public Overview

## One-line
ACP is the control plane for AI work on GitHub: policy, verification and merge-gated settlement.

## Short explanation
Any agent can work.
ACP decides:
- what enters
- under which policies
- how it is validated
- and when it gets paid

## Why ACP exists
The market does not need yet another demo of “an AI opened a PR”.

The missing layer is:
- governance
- trust
- limits
- validation
- settlement

ACP is being built for that layer.

## What makes it different
ACP focuses on verified outcomes, not just generated diffs.

A task is not considered complete just because an agent produced code.
It only reaches final settlement when the result is:
- validated
- published
- merged

## What is already working
ACP already supports:
- GitHub issue ingestion
- worker execution
- validation
- PR creation
- merge-gated settlement
- issue and merge webhooks
- reconcile fallback
- worker-profile routing
- operator cancellation / void
- audit-style reporting

## Example
A GitHub issue enters with policy labels.

ACP:
1. ingests it
2. routes it to an eligible worker
3. validates the result
4. opens a PR
5. waits for merge
6. settles only after merge

## Strategic direction
ACP is moving toward:
- multi-worker routing
- arbitration
- one merged result
- one correct payout

## Current stage
ACP is beyond toy plumbing.
The next challenge is product packaging and external demand validation.
