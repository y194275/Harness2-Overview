# Architecture and safeguards

This document describes the design intent of Harness² at a high level.

## Task lifecycle

1. Accept a scoped task from an authorized owner.
2. Record task identity, constraints and expected deliverables.
3. Route work to an appropriate research, coding or review agent.
4. Collect returned artifacts and record the outcome.
5. Validate evidence and distinguish completion from acknowledgement.
6. Escalate ambiguous or sensitive actions to an authorized decision.

## Reliability principles

- Preserve task identity across handoffs.
- Avoid blindly retrying an uncertain external action.
- Keep execution outcomes distinguishable from queue acknowledgements.
- Require evidence before describing a task as completed.
- Use independent review for high-impact changes.

## Security boundaries

- Do not include secrets in task artifacts or public documentation.
- Separate public documentation from private implementations.
- Keep device access and publishing actions within authorized scope.
- Treat external agent output as untrusted until validated.

## Proposed Grok evaluation

A small, fixed set of research and coding tasks would be used to compare completion quality, latency, cost and independent review findings. No numerical results are claimed in this repository.
