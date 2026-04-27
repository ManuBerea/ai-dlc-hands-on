# AI-DLC Hands-On Workshop

A hands-on workshop for adopting an AI-native way of working through specs-driven development. Participants learn to design with specs first, then use GitHub Copilot agents to implement, review, and audit — replacing ad-hoc prompting with a structured, repeatable methodology.

> **Workshop scope:** The core curriculum runs entirely on your laptop — no cloud subscription required. Azure infrastructure, CI/CD pipelines, and AKS deployment are covered as optional bonus exercises for teams that want to go further.

## What's included

### `.github/` — DevOps automation

| Category      | Contents                                                                                                                                                                          |
| ------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Agents**    | 6 custom Copilot agents — audit-orchestrator, audit-reviewer, hosting-auditor (AWS + Azure), infrastructure-auditor, security-auditor, team-auditor                               |
| **Workflows** | 2 GitHub Actions workflows — `run-audit.yml` (on-demand) and `scheduled-audit.yml` (monthly)                                                                                      |
| **Audits**    | 55 audit templates across security (17), infrastructure (17), team health (3), and hosting — AWS (9) + Azure (9). Produces a scored executive summary with remediation priorities |

### `templates/` — Architecture & CI/CD references

| Template                            | Description                                                      |
| ----------------------------------- | ---------------------------------------------------------------- |
| `architecture/aws.md`               | AWS cloud-native architecture patterns                           |
| `architecture/azure.md`             | Azure cloud-native architecture patterns                         |
| `architecture/hybrid.md`            | Hybrid / multi-cloud patterns (reference)                        |
| `architecture/react.md`             | React frontend architecture                                      |
| `architecture/core-technologies.md` | Core technology stack reference                                  |
| `ci-cd/pipeline-patterns.md`        | Universal two-phase CI/CD (push-based CI + ArgoCD pull-based CD) |
| `ci-cd/environment-strategy.md`     | Three-environment promotion strategy                             |
| `ci-cd/git-platforms.md`            | Git platform configuration guides                                |

### `docs/` — Project documentation starters

| Path          | Description                    |
| ------------- | ------------------------------ |
| `docs/adrs/`  | Architecture Decision Records  |
| `docs/specs/` | Feature specification template |

## Getting started

1. **Use this repo as a template** when creating a new project repo
2. _(Optional — for bonus exercises only)_ Configure the two secrets in your repository settings — see [`.github/AUDITS.md`](.github/AUDITS.md) for detailed setup instructions:
   - `COPILOT_TOKEN` — fine-grained PAT with **Copilot Requests** user permission (not a classic PAT)
   - `AUDIT_PAT` — classic or fine-grained PAT with `repo`, `workflow`, `read:user`, and `project` scopes
3. Review [`.github/copilot-instructions.md`](.github/copilot-instructions.md) for the coding standards enforced by the agents
4. Start the 5-hour training curriculum at [`training.md`](training.md)

## Training curriculum overview

The 5-hour workshop (`training.md`) takes participants through the complete AI-native development workflow — architecture decisions, specs, implementation, and testing — all running locally on their laptop:

| Hour | Topic                     | Exercises                                                                               |
| ---- | ------------------------- | --------------------------------------------------------------------------------------- |
| 1    | Architecture Foundations  | Architecture Decision Records (database, API architecture, frontend stack)              |
| 2    | Build Your First Feature  | Local PostgreSQL + schema migration, REST API (spec-driven)                             |
| 3    | Auth and UI               | JWT authentication (spec-driven), React SPA with Vite + Tailwind (spec-driven)          |
| 4    | Testing                   | API unit tests with Vitest, UI component tests with React Testing Library               |
| 5    | Wrap-Up + Bonus Exercises | Optional: Azure infrastructure, containers, GitHub Actions CI/CD, AKS deployment, audit |

By the end of the core curriculum, participants have a full-stack application running locally: a PostgreSQL database, a JWT-authenticated REST API, a React SPA, and a passing unit test suite — all built spec-first with AI. The bonus exercises extend this with real Azure infrastructure, containerisation, and a GitHub Actions pipeline deploying to AKS.

## Key design principles

- **AI-first workflow** — every agent and exercise is designed to be run with AI, not memorised by rote
- **Spec-driven development** — participants learn when to spec vs. just build, and practice the full spec → review → build → iterate cycle
- **Progressive deployment gating** — dev on push, test on schedule, prod on manual approval
- **CI never touches the cluster** — push-based CI builds artefacts; ArgoCD handles deployment
- **Audit-driven quality** — automated monthly audits surface security, infrastructure, and team health issues before they compound
