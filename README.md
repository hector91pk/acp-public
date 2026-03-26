# ACP

ACP is a GitHub-native control plane for AI work: policy, verification and merge-gated settlement.

## What ACP is
ACP is not another coding agent.

ACP is the layer that governs work executed by agents:
- what work can enter
- under which policies
- how it is validated
- when it can be published
- when it gets paid

## Core flow
issue -> execution -> validation -> PR -> merge -> settlement

Final payout only happens after merge.

## Why this matters
Generating code with AI is becoming commodity.
Trusted execution is not.

What remains scarce is:
- policy
- verification
- auditability
- settlement against real outcomes

## What ACP already validates
- issue webhook ingest
- merge webhook settlement
- reconcile fallback
- allowlists and economic caps
- dual-label gating
- multi-worker routing by profile
- operator cancel / void
- live consistency checks

## Current product direction
Near-term:
- GitHub control plane for AI work
- verified outcomes
- merge-gated payout

Mid-term:
- routing and arbitration across multiple workers
- one final PR
- one final payout

## What ACP is not
- not another coding agent
- not a generic multi-agent chat
- not an autonomous production autopilot
- not a public marketplace (yet)

## Repo guide
- `docs/e42_positioning.md`
- `docs/e45_case_study.md`
- `docs/e45_pilot_playbook.md`
- `docs/e46b_public_overview.md`
- `scripts/e46b_public_snapshot.py` (generates `artifacts/e46b/public_snapshot.md`)