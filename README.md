# ai-augmented-sdlc-playbook

Practical notes on running an AI-augmented software development lifecycle: prompt patterns, governance guidelines, and tool evaluation criteria.

<!-- CI badge: add after setting up GitHub Actions -->

## Table of Contents

- [Overview](#overview)
- [Prompt Patterns](#prompt-patterns)
- [Governance](#governance)
- [Tool Evaluation](#tool-evaluation)
- [Repository Layout](#repository-layout)
- [Getting Started](#getting-started)
- [License](#license)

## Overview

This playbook captures how I approach AI assistance in engineering teams. The stance is simple: AI tools speed up work, and people stay accountable for what ships. Every pattern here keeps a human reviewer in the loop and treats model output as a draft.

The content is short on purpose. Each document is meant to be read in a few minutes and adapted to your own team.

## Prompt Patterns

- [Code review](docs/prompt-patterns/code-review.md): prompts that turn a diff into focused, checkable review feedback.
- [Architecture decision](docs/prompt-patterns/architecture-decision.md): prompts that help explore options and draft a decision record.

## Governance

- [Adoption guidelines](docs/governance/adoption-guidelines.md): how to roll out AI tools in a team step by step.
- [Risk assessment](docs/governance/risk-assessment.md): the main risks, their likelihood, and the controls I use.

## Tool Evaluation

- [Evaluation criteria](docs/tool-evaluation/evaluation-criteria.md): a weighted checklist for comparing AI development tools.

## Repository Layout

```
.
└── docs/
    ├── prompt-patterns/     Reusable prompts for common SDLC tasks
    ├── governance/          Adoption and risk guidance
    └── tool-evaluation/     Criteria for comparing tools
```

## Getting Started

Placeholder. Start with the [adoption guidelines](docs/governance/adoption-guidelines.md), then pick the prompt patterns that fit your workflow.

## License

Released under the [MIT License](LICENSE).
