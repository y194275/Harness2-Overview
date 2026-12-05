# Harness² — Multi-agent development orchestration

**One workflow. Multiple AI systems. Human-controlled execution.**

Harness² is an independently developed orchestration project designed to coordinate AI-assisted research, software development, and verification across a multi-computer environment. It focuses on making agent handoffs traceable and reducing repetitive manual coordination.

> Project status: actively developed. This repository is a public technical overview, not a distribution of the private implementation.

[日本語の概要](README.ja.md) · [Architecture and safeguards](docs/architecture.md)

## The problem

AI coding assistants are effective individually, but multi-agent work introduces coordination problems: duplicated tasks, missing responses, uncertain delivery, inconsistent context, and repeated verification. Harness² is designed to make those handoffs explicit and auditable.

## Architecture

```mermaid
flowchart TD
    H["Human owner / task intake"] --> O["Harness² orchestration"]
    O --> Q["Task routing and state"]
    Q --> A["Research agents"]
    Q --> B["Coding agents"]
    Q --> C["Review agents"]
    Q --> D["Personal AI assistants"]
    A --> E["Evidence and result collection"]
    B --> E
    C --> E
    D --> E
    E --> V["Validation / review"]
    V --> G{"Release decision"}
    G -->|Approved| P["Authorized project action"]
    G -->|Needs work| Q
    V --> H
```

The diagram describes the intended logical architecture, not a guarantee that every integration or execution route is production-ready.

## Development focus

| Area | Objective |
| --- | --- |
| Multi-agent routing | Delegate research, implementation and review to suitable AI systems |
| Distributed work | Coordinate work across a multi-computer setup |
| Traceable handoffs | Preserve task identity, context and returned evidence |
| Reliable execution | Detect uncertain delivery and reduce duplicate submissions |
| Human control | Keep sensitive operations and release decisions within authorized boundaries |

## Practical use cases

The project is being developed around real website workflows, including consumer product research, multilingual travel content, software maintenance and quality checks. Examples include gathering source material, preparing structured content, reviewing code changes and validating internal links before publication.

## Why Grok

I would like to explore Grok as an additional reasoning and coding participant in Harness²:

- Use Grok Build for scoped implementation and code review.
- Evaluate the Grok API for structured task handoffs and independent verification.
- Compare output quality, latency and cost across bounded, reproducible tasks.
- Explore Grok's research capabilities where suitable for public-source discovery, with independent source verification.

These are proposed evaluation goals, not claims of an official partnership or completed Grok integration.

## Evaluation approach

The project prioritizes measurable outcomes: successful task completion, duplicate submission rate, recovery from interrupted handoffs, response latency, and agreement between independent reviewers. Public benchmark results will be added only after reproducible verification.

## Public repository scope

This repository contains documentation only. Private application code, credentials, device identifiers, network details, personal data, internal logs and deployment settings are intentionally excluded. No software license or runnable distribution is offered here.

Harness² is an independent project and is not affiliated with xAI or any other AI provider.
