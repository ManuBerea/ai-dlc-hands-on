# SDD Hands-On - Training Curriculum

5 hours of hands-on training. Participants learn to direct AI tools through the full development lifecycle — architecture decisions, specs, implementation, and testing. Infrastructure and deployment are covered as optional bonus exercises for teams that want to go further.

## Audience

- Developers from any background — monoliths, microservices, or anything in between — who want to adopt a more structured AI-native workflow
- Little to no experience with specs-driven development
- Each participant has: a GitHub account with Copilot license

## Philosophy

Every exercise is done WITH AI tools (GitHub Copilot, Claude Code, Cursor), not by hand. The goal is to learn how to direct AI through a disciplined development process — architecture decisions, specs, code generation, testing — not to memorize syntax or framework APIs. The AI is the force multiplier; your judgment is what makes the output good.

The core curriculum focuses on the workflow that matters most: **ADR → Spec → Implement → Test**. Infrastructure, deployment, and CI/CD are important in practice but are available as bonus exercises — the development workflow skills transfer regardless of where you deploy.

Throughout the training, concepts are framed as: "In a traditional development workflow, you'd typically do X. In this architecture, we do Y instead — here's why."

## Prerequisites

Before the training day, participants must have:

**Required:**

- GitHub account with Copilot enabled
- GitHub Copilot enabled in VS Code with agent mode (Claude Code or Cursor as alternatives)
- Docker Desktop, Rancher Desktop or Podman Desktop installed and running
- Node.js 20+ installed
- Git configured (`git config user.name` and `user.email` set)

**For bonus exercises (optional):**

- Azure CLI installed and configured (`az account show` works)
- kubectl installed
- Terraform installed
- An Azure subscription (Ask Alex Grigoruta or Bogdan Robu for access to EVO - Azure subscription)

# Core Curriculum (Hours 1–4)

# Hour 1 — Architecture Foundations

Goal: Understand why we build this way, what each piece does, and make your first architecture decisions — all with AI assistance.

## Concepts (15 min)

### Old Legacy vs. Modern Workflow

| In a legacy architecture…                          | In this architecture…                               | Why                                                              |
| -------------------------------------------------- | --------------------------------------------------- | ---------------------------------------------------------------- |
| One big application, one database                  | Separate services, each with a purpose              | Independent deployment, independent scaling, independent failure |
| Application handles its own login                  | Keycloak handles all authentication                 | One login system for everything, standards-based (OAuth/OIDC)    |
| Business logic mixed with retry/error handling     | Temporal orchestrates multi-step workflows          | Workflows survive crashes, automatic retry, no lost state        |
| Direct service-to-service calls, hope for the best | Istio service mesh encrypts and manages all traffic | Automatic encryption, retries, circuit breaking, observability   |
| if/else permission checks scattered in code        | OPA/Cedar evaluates authorization as policy         | Auditable, testable, consistent across every service             |
| Manual deployments to servers                      | GitHub Actions → AKS                                | Automated build, test, deploy on every merge                     |

### Architecture Overview

Walk through the architecture templates (or have your agent explain them to you):

- templates/architecture/core-technologies.md — What Temporal, Keycloak, Istio, and OPA do and why
- templates/architecture/azure.md — The full Azure stack

Key points:

- Kubernetes is the operating system for modern applications — it runs containers, restarts them when they crash, scales them up and down
- You don't need to understand every component today — the AI tools know these technologies and will help you use them
- The architecture templates are reference designs, not rigid rules

## Exercise 1: Architecture Decision Records (45 min)

An Architecture Decision Record (ADR) is a short document that captures a technical decision — what was decided, why, and what alternatives were considered. They're how teams avoid re-debating the same decisions.

### Steps

**Open in your agentic coding tool**

Generate your first ADR. Prompt:

> "Ask me questions and create an Architecture Decision Record for choosing PostgreSQL as our database. We're building a new enterprise application. Consider PostgreSQL vs MySQL vs SQL Server vs MongoDB. The team has SQL Server experience from our monolith. Format it as a markdown file in docs/adrs/001-database-choice.md"

**This should be a dialogue! This helps you reinforce your decision and flesh out the ADR.**

Review what the AI generated. Does it capture real trade-offs? Did it consider your team's SQL Server background? Edit it to reflect your actual opinion.

Generate two more ADRs covering the key decisions you'll make today:

- > "ADR for choosing Express with TypeScript for our REST API over alternatives like NestJS, Fastify, or C#/.NET — docs/adrs/002-api-architecture.md"
- > "ADR for choosing React with Vite and TypeScript for our frontend over Next.js, Angular, or server-rendered templates — docs/adrs/003-frontend-stack.md"

### Checkpoint

- You have `docs/adrs/` with 3 ADRs: database, API architecture, and frontend stack
- You've experienced using AI to generate technical documentation
- You can articulate why this stack uses PostgreSQL, Express, and React

# Hour 2 — Build Your First Feature

Goal: Build a complete feature — database, API, and local testing — spec first, then implement — entirely with AI code generation. Running locally on your laptop.

## Concepts (10 min)

### What We're Building

A simple "Company Directory" feature:

- A PostgreSQL table for companies (name, industry, website, notes)
- A REST API (Node.js/Express) with CRUD endpoints and JWT-based authentication
- A React UI to list, create, and edit companies

This is intentionally focused. The point is to experience AI-generated code across the full stack, not to build something complex.

### Spec-Driven Development

When you're building something with more than one moving part, don't jump straight to code. Ask the agent to write a spec first — a short document that describes what it's going to build, what decisions it's making, and why. You review the spec, give feedback, and then it builds.

This matters because:

- You catch design mistakes before they're buried in code. Renaming an API endpoint in a spec is a one-line change. Renaming it after the UI is wired up means changing five files.
- You stay in control. The agent makes dozens of decisions when generating code — library choices, folder structure, error handling patterns, naming conventions. A spec makes those decisions visible so you can agree or redirect.
- It's faster overall. It feels slower upfront, but you spend far less time reworking code that went in the wrong direction.

Not everything needs a spec. A single database table? Just ask for it. A bug fix? Just describe the bug. But any task with meaningful design decisions — even a "standard" pattern like auth — benefits from speccing first.

### The Modern Stack vs Your Legacy Stack

| Legacy Stack                           | What we're building                     | Why                                                      |
| -------------------------------------- | --------------------------------------- | -------------------------------------------------------- |
| One project, one language              | Separate API and UI projects            | Deploy and scale independently                           |
| Server-rendered HTML (JSP, Razor, PHP) | React SPA calling a REST API            | Rich interactive UI, API reusable by mobile/integrations |
| Session cookies                        | JWT tokens                              | Stateless, works across services                         |
| Database queries in page handlers      | Database migrations + ORM/query builder | Schema versioned in Git, safe rollbacks                  |

## Exercise 2: Project Setup + Local Database (15 min)

Get your local development environment running with AI help.

> "I need PostgreSQL running locally in Docker for development. Set it up with a database called 'training' and give me the connection details."

> "I'm building a company directory app. I need a database table to store companies — things like their name, industry, website, and any notes. Can you set up a migration for this? I'm using Node.js and PostgreSQL. Put the migration files in api/migrations/."

> "Apply the migration to the local database and verify the table was created."

### Checkpoint

- PostgreSQL running locally in Docker
- The `companies` table is created via a versioned migration
- You understand the difference between clicking around in a database GUI and running migrations

## Exercise 3: REST API (35 min)

This has multiple endpoints, error handling, validation, and database connectivity. Worth speccing first.

Ask for a spec:

> "I need a REST API for the companies table we just created. Users should be able to list, create, update, and delete companies — the usual CRUD. I also want a health check endpoint. Build it in api/ using Express with TypeScript with the PostgreSQL database we set up. Read docs/adrs/001-database-choice.md and docs/adrs/002-api-architecture.md. Before you write any code, write me a short spec for this — what endpoints you'll create, what the request/response shapes look like, how you'll handle validation and errors, and how you'll structure the project. Save the spec to docs/specs/."

Review the spec. Some things to look for:

- Do the endpoint paths and HTTP methods make sense?
- Are the request/response shapes what you'd expect?
- How is it handling errors — what happens if you try to get a company that doesn't exist?
- Does the project structure look reasonable?

Give feedback and approve:

> "This looks good. Go ahead and implement it."

Run and test:

> "Can you give me some curl commands to test this? I want to create a company, list them, grab one by ID, update it, and then delete it."

Understand the code:

> "Walk me through this code. I'm not familiar with this stack yet. How does the middleware work? How is it connecting to the database?"

### Checkpoint

- API running locally with all CRUD endpoints working
- You reviewed a spec before code was written
- All code was generated by AI — you directed it, reviewed it, and tested it

# Hour 3 — Auth and UI

Goal: Add authentication to the API and build a React frontend — completing the full feature stack.

## Exercise 4: Authentication (25 min)

Authentication is a well-known pattern, but it has enough moving parts and design variation that it's worth speccing. How do you store passwords? What hashing algorithm? How long do tokens live? Do you use refresh tokens? Where does the token get validated — middleware, per-route, or both? A short spec surfaces these decisions before they're buried in code.

Ask for a spec:

> "I need to add authentication to this API. Users should be able to register with an email and password, log in and get a token, and then all the company endpoints should require that token. Keep it simple — this is just for local development. Before you write any code, write me a short spec covering: what endpoints you'll add, how you'll store passwords (hashing algorithm, salting), how tokens will work (format, expiration, refresh strategy), and how token validation will be structured (middleware vs per-route). Save the spec to docs/specs/."

Review the spec. Things to look for:

- Is it using bcrypt/argon2 for password hashing, not something weaker?
- Do tokens have a reasonable expiration? Is there a refresh strategy, or is it deliberately simple?
- How does the middleware attach to routes — does every endpoint get protected, or just the ones that should be?
- What happens when a token is expired or malformed?

Give feedback and approve:

> "This looks good. Go ahead and implement it."

Test the auth flow:

> "Walk me through testing the full auth flow — registering a user, logging in, and then using the token to hit the companies API."

Follow the steps the agent gives you. If you hit a 401 or something unexpected, paste the error back and ask the agent to help you debug it.

### Checkpoint

- API has `/register` and `/login` endpoints
- All company endpoints require a valid JWT
- You can register a user, log in, and use the token to call the protected API

## Exercise 5: React UI (35 min)

This is the biggest feature so far — multiple pages, forms, state management, API integration, and styling. Definitely spec first.

Ask for a spec:

> "Now I need a frontend for this. I want a React app in ui/ with Vite and TypeScript, styled with Tailwind. It needs a login page, a page that lists all the companies in a table with search, and forms to create and edit companies. The API is running on port 3000. Read docs/adrs/003-frontend-stack.md. Before you write any code, write me a spec — what pages and components you'll create, how you'll handle routing, how you'll manage the auth token, and how the API calls will work. Save the spec to docs/specs/."

Review the spec. Things to look for:

- Does the component structure make sense? Are things broken up in a logical way?
- How is it handling the auth token? (Storing it, attaching it to requests, handling expiration)
- What library is it using for API calls, and does that seem reasonable?
- How does routing work — what happens if someone goes to a page without being logged in?

Give feedback if anything looks off:

> "I like the component breakdown, but I also want a delete confirmation — I don't want users accidentally deleting companies. And make sure there's a nav bar that shows the logged-in user's name."

Or if it looks good:

> "This spec looks good. Go ahead and build it."

Run it:

> "How do I start this app locally?"

Open the browser, log in, create a few companies, edit one, delete one.

Iterate on what you see:

> "The table is hard to read when there are a lot of companies. Can you add zebra striping and make the rows more compact?"

> "The login form doesn't show any error message when I enter the wrong password. Can you fix that?"

Learn from the code:

> "I see you used [library/pattern] for the API calls. How does that work? Why did you choose it over just using fetch() directly?"

Adapt this prompt to what the agent actually generated. The goal is to understand the code you're accepting, not to follow a script.

Spec → Review → Build → Iterate. This is the complete cycle. The spec caught structural decisions upfront (component breakdown, auth handling, routing). Then after seeing it running, you iterated on the details (styling, error messages). You don't need to get everything into the spec — the spec handles architecture, iteration handles polish.

### Checkpoint (End of Hour 3)

- React UI running locally, connected to the API
- Can log in and manage companies — create, edit, delete
- Full spec-driven workflow applied: spec → review → build → iterate
- All code was generated by AI — you directed it, reviewed it, and tested it

### When to spec and when to just build

| Situation                                                                   | Approach                       |
| --------------------------------------------------------------------------- | ------------------------------ |
| Single, straightforward task (bug fix, one table, small tweak)              | Just ask for it                |
| Feature with design decisions or security implications (auth, API, full UI) | Spec first, review, then build |

### Three habits to take with you

- **Spec before you build (when it matters).** Catching a design mistake in a spec costs you one sentence of feedback. Catching it in code costs you a rewrite.
- **Review actively, not passively.** When you read a spec, ask yourself: what's missing? What would break? What would annoy a user? The agent won't catch everything — that's your job.
- **Iterate on what you see.** The spec handles the big decisions. Once the code is running, use your eyes and your judgment to polish the details.

# Hour 4 — Testing

Goal: Add comprehensive tests to your feature — plan what to test, write the tests, see them catch real bugs.

## Concepts (10 min)

### Why Testing Matters in AI-Generated Code

When AI writes your code, testing becomes more important, not less. You didn't write every line — so tests are how you verify the code actually does what you think it does. Tests are also your safety net for iteration: when you ask the AI to add a feature or refactor something, tests tell you whether it broke what was already working.

| Without tests                                    | With tests                                     |
| ------------------------------------------------ | ---------------------------------------------- |
| "I think the AI's code is correct"               | "The tests prove it handles these cases"       |
| Refactoring means manually re-testing everything | Refactoring means running the test suite       |
| Bugs surface in production                       | Bugs surface in seconds on your laptop         |
| Hard to describe expected behavior               | Tests ARE the description of expected behavior |

### What to Test and What Not To

- **Test:** Validation rules, error handling, auth middleware, business logic, edge cases
- **Don't test:** Trivial getters, framework internals, things that can't actually fail
- **Unit tests** are fast and isolated — mock external dependencies like databases
- **Integration tests** verify components work together — we'll focus on unit tests today

## Exercise 6: API Unit Tests (25 min)

Ask for a test plan first:

> "I want to add unit tests to the company API. Look at the code and tell me what you'd test — what functions and behaviors are worth covering with unit tests? Don't write any code yet, just give me an outline of the test cases you'd write and why."

Review the test plan:

- Is it testing the right things? You want tests on logic that could actually break — validation rules, middleware, error handling — not trivial getters.
- Is it planning to mock the database? Unit tests should be fast and isolated. If it's proposing to connect to a real database, that's an integration test, not a unit test.
- Are there obvious gaps (expired tokens, missing required fields)?

Give feedback and run:

> "Good, now write the tests. Put them in api/tests/unit/ using Vitest. Then run them."

Break a test on purpose — change a validation rule in the API (e.g. make a required field optional). Watch the test fail. Fix it and confirm it passes again.

### Checkpoint

- API unit tests pass locally
- You've seen a test catch a real regression
- You understand the difference between unit tests and integration tests

## Exercise 7: UI Tests (25 min)

Ask for a test plan:

> "Now I want to add tests to the React UI. Look at the components and tell me what you'd test — what user interactions and behaviors are worth covering? Focus on component tests with Vitest and React Testing Library. Don't write code yet, just outline the test cases."

Review the test plan:

- Is it testing user-visible behavior (form submission, error display, navigation) or implementation details (internal state)?
- Does it cover the auth flow (login form, protected routes)?
- Is it testing what happens when the API returns errors?

Give feedback and run:

> "Good, now write the tests. Put them in ui/src/**tests**/ using Vitest and React Testing Library. Then run them."

### Checkpoint (End of Hour 4)

- API and UI both have unit tests that pass
- You can explain what each test verifies and why it matters
- You've experienced the full AI-assisted workflow: ADR → Spec → Implement → Test

# Hour 5 — Wrap-Up + Bonus Exercises

The first 10 minutes are wrap-up. The remaining time is for bonus exercises — pick whichever interests you most.

## Wrap-Up (10 min)

### What You Built Today

```
GitHub Repository
├── api/                    # REST API (Express + TypeScript) with JWT auth
│   ├── migrations/         # Database schema (versioned)
│   └── tests/unit/         # Unit tests
├── ui/                     # React SPA (Vite + Tailwind)
│   └── src/__tests__/      # UI component tests
├── docs/
│   ├── adrs/               # Architecture Decision Records
│   └── specs/              # Feature specifications
└── docker-compose.yml      # Local dev environment (API + UI + PostgreSQL)
```

### The Complete Cycle

```
ADR → Spec → Implement → Test → Iterate
```

1. **ADR** — Capture the decision and why (Exercise 1)
2. **Spec** — Describe what you're building before you build it (Exercises 3, 5)
3. **Implement** — AI generates the code, you direct and review (Exercises 2–5)
4. **Test** — Verify the code does what you think it does (Exercises 6–7)
5. **Iterate** — Polish based on what you see running (throughout)

### What Comes Next

This training covered the core development workflow. In a full production setup, you'd add:

- **Infrastructure as Code** — Terraform for Azure networking, AKS, PostgreSQL (see bonus exercises below)
- **CI/CD pipelines** — GitHub Actions for automated build, test, and deploy (see bonus exercises below)
- **Containerization** — Docker for consistent environments across dev and production (see bonus exercises below)
- Keycloak for authentication and SSO (see architecture/core-technologies.md)
- Temporal for multi-step business workflows (see architecture/core-technologies.md)
- OPA/Cedar for authorization policies (see architecture/core-technologies.md)
- Observability — Prometheus, Grafana, distributed tracing
- Multiple environments — dev → test → prod promotion (see ci-cd/environment-strategy.md)
- ArgoCD for GitOps-based deployment (see ci-cd/pipeline-patterns.md)
- Integration + E2E tests — testcontainers + Playwright

The architecture template (templates/architecture/azure.md) describes the full production stack. Today you built the foundation.

## Tips & Tricks: Troubleshooting with AI

Things will break during this training. That's expected — and it's the best way to learn. When something goes wrong, don't try to debug it yourself. Tell the AI what you expected to happen and what happened instead. Let it investigate.

Every troubleshooting prompt follows the same structure: **"I tried to [goal]. Instead, [what happened]. Diagnose and fix it."**

### During Feature Development

> "The API starts but crashes immediately. Check the logs, figure out what's wrong, and fix it."

> "I'm getting a 404 on an endpoint that should exist. Check the route definitions and middleware. Diagnose and fix it."

> "I'm getting a 401 Unauthorized even though I'm sending the token. Check the auth middleware, the token format, and the Authorization header. Diagnose and fix it."

> "The React UI loads but the companies list is empty even though the API has data. Check the API call, the auth token being sent, and any CORS errors in the browser console. Diagnose and fix it."

### During Testing

> "The tests are failing but I don't understand the error output. Explain what's going wrong and fix the test (or the code, if the test found a real bug)."

> "The tests pass but I'm not confident they're testing the right things. Review my test suite and tell me what's missing."

---

# Bonus Exercises — Frameworks, Infrastructure, Deployment & CI/CD

**Bonus A is highly recommended.** Experiencing an AI-DLC framework directly is the fastest way to understand how structured agent workflows differ from a plain coding assistant — context that makes the rest of the training click. It only requires your standard development setup, so there are no extra prerequisites.

Bonus B onwards provision real Azure infrastructure and require an Azure subscription with the optional prerequisites listed above. You can do those in any order, though they build on each other sequentially.

## Bonus A: AI-DLC Frameworks Comparison (120 min)

Four structured AI frameworks extend generic coding agents with opinionated workflows covering the full development lifecycle — from research and planning through construction and operations. This exercise lets you experience one hands-on and compare notes with other groups at the end.

### Overview: Four Frameworks

| Framework        | Approach                                                                                | GitHub                                         |
| ---------------- | --------------------------------------------------------------------------------------- | ---------------------------------------------- |
| HVE-CORE         | Research → Plan → Implement via a dedicated `rpi-agent`                                 | <https://github.com/microsoft/hve-core>        |
| AI-DLC Workflows | Full lifecycle (Inception → Construction → Operations) triggered by `"Using AI-DLC..."` | <https://github.com/awslabs/aidlc-workflows>   |
| Specs.md         | FIRE workflow (Fast Intent Rapid Execution) with three agents                           | <https://github.com/fabriqaai/specs.md>        |
| BMAD             | Persona-based agents (PM → Architect → Developer) with Party Mode                       | <https://github.com/bmad-code-org/BMAD-METHOD> |

All four frameworks map to the same lifecycle stages — they just differ in how they structure agents, checkpoints, and handoffs.

### The Exercise

Split into four groups. Each group implements the same Company Directory API using their assigned framework. At the end, groups present their results and compare trade-offs.

**The target prompt (identical for all groups):**

> We're building a company directory. It needs: a PostgreSQL table (name, industry, website, notes), a REST API in Node.js/Express with TypeScript with full CRUD endpoints, JWT-based authentication (register + login), and a health check endpoint. The API goes in `api/`. Local PostgreSQL runs in Docker.

---

#### Group 1 — HVE-CORE

Install and configure [HVE-CORE](https://github.com/microsoft/hve-core). It implements a structured **Research → Plan → Implement** workflow through a dedicated `rpi-agent`.

**Research** — ask `rpi-agent` to research the design space:

> "Research what we need to build a company directory API with Copilot. Identify requirements and decision points."

**Plan** — generate a plan artifact:

> "Generate an ADR for the database choice and an API structure spec based on the research."

**Implement** — execute the plan:

> "Execute the plan: database migrations, Express + TypeScript scaffold, CRUD endpoints, JWT auth."

---

#### Group 2 — AI-DLC Workflows

Install and configure [AI-DLC Workflows](https://github.com/awslabs/aidlc-workflows). The full lifecycle starts the moment you prefix your prompt with `"Using AI-DLC..."`.

**Invoke the workflow:**

> "Using AI-DLC build a company directory. It needs: a PostgreSQL table (name, industry, website, notes), a REST API in Node.js/Express with TypeScript with full CRUD endpoints, JWT-based authentication (register + login), and a health check endpoint. The API goes in `api/`. Local PostgreSQL runs in Docker."

- Review and approve the execution plan before construction begins
- Let it run Construction; review each artifact produced in `aidlc-docs/` before approving the next stage

---

#### Group 3 — Specs.md (FIRE Workflow)

Install and configure [Specs.md](https://github.com/fabriqaai/specs.md). It exposes a **FIRE** (Fast Intent Rapid Execution) workflow with three agents. The framework auto-sizes checkpoints (Autopilot / Confirm / Validate) based on the complexity it detects.

1. **Invoke Fire-Orchestrator** with the company directory prompt to capture the intent
2. **Invoke Fire-Planner** to decompose the work into sized items with appropriate checkpoints
3. **Invoke Fire-Builder** to execute the plan

---

#### Group 4 — BMAD

Install and configure [BMAD](https://github.com/bmad-code-org/BMAD-METHOD). When setting up, select **BMAD Core Module** and **BMad Method Agile-AI Driven-Development**. BMAD exposes multiple persona-based agents through SKILLS and scripts that it invokes automatically.

1. **PM agent** — capture requirements, acceptance criteria, and user stories
2. **Architect agent** — tech decisions, project structure, API design
   - Use **Party Mode** at this stage: bring in the Developer agent and ask them to challenge the design before moving forward
3. **Developer agent** — implement

---

### Discussion

After each group runs their framework, come together and compare:

1. How was the installation experience?
2. How does the research and plan workflow feel?
3. How long did it take until you started to write the first lines of code?
4. How satisfied are you with the quality of the artefacts (plan/documentation/code)?
5. How many times did it stop to ask for confirmation or other clarifications?
6. Where did the framework enforce structure you found useful? Where did it feel like overhead?
7. Which approach felt closest to how you naturally think about a development task?
8. Would you use this on your project?

### Checkpoint

- You ran a complete AI-DLC framework workflow end-to-end
- The Company Directory API is in `api/` with all required endpoints working locally
- You can describe what differentiates your framework from the other three in the group

---

**Prerequisites for Bonus B–J:**

- Azure CLI installed and configured (`az account show` works)
- kubectl installed
- Terraform installed
- An Azure subscription

## Bonus B: Azure CLI Orientation (15 min)

Get familiar with your Azure subscription with AI help.

- > "List all Azure regions available to my subscription using the Azure CLI"
- > "What resource groups exist in my Azure subscription? Run the CLI command and explain the output"
- > "Check my current Azure spending for this month"
- > "What's the difference between the Azure CLI (`az`) and `kubectl`? When would I use one vs the other?"

### Checkpoint

- You can run CLI commands against your Azure subscription
- You've used agentic coding tool to generate and explain CLI commands
- You understand the difference between the Azure CLI (`az`) and `kubectl`

## Bonus C: Terraform — Networking (25 min)

First, create ADRs for the infrastructure decisions:

> "ADR for choosing Kubernetes on AKS over traditional Azure VM deployment — docs/adrs/004-kubernetes.md"
> "ADR for choosing GitHub Actions with Azure Container Registry and AKS for CI/CD over Jenkins or manual deployment — docs/adrs/005-github-actions-cicd.md"

Then prompt:

> "Read the Architecture Decision Records in docs/adrs/. Based on those decisions, create a Terraform configuration in infra/terraform/ that provisions:
>
> - A resource group and a virtual network with 2 subnets in eastus
> - Network security groups for the services we'll deploy later (Kubernetes, PostgreSQL)
>
> Use the AzureRM provider. Reference which ADR each resource implements in code comments. Include a README explaining what each resource does. Do NOT apply the Terraform yet — just generate the code."

Review the generated code. Ask the AI:

> "Explain this Terraform file line by line. Map each resource back to the ADR. I'm new to Terraform and haven't worked with infrastructure-as-code before."

> "Please review this Terraform. Let me know if there are any problems before we apply it."

> "Let's make the plan for this Terraform."

Review the plan output. Ask:

> "Explain this terraform plan output. What will it create? Will it cost money?"

Apply it:

> "Apply the terraform you created"

Verify:

> "Verify the resource group and VNet were created using the Azure CLI"

### Checkpoint

- Terraform code references the ADRs that drove each resource
- Resource group and VNet are running in your Azure subscription
- You understand the init → plan → apply workflow

## Bonus D: AKS Kubernetes Cluster (30 min)

This is the longest bonus exercise. The AI will generate the Terraform, but provisioning takes 10–15 minutes. Use the wait time to explore kubectl.

Prompt coding tool:

> "Read docs/adrs/004-kubernetes.md. Add to my existing Terraform configuration: an AKS cluster with a default node pool (2 x Standard_B2s nodes) in the resource group and VNet we created earlier. Enable the Istio add-on. Include the necessary role assignments. Reference the ADR in code comments."

Review, plan, and apply.

**While the cluster provisions (~10 min), explore kubectl:**

> "Explain the output of 'kubectl get namespaces' — what are kube-system, kube-public, and default for?"

> "What's the difference between 'kubectl get pods' and 'kubectl get pods -A'?"

Once the cluster is ready:

> "Show me how to get AKS credentials and connect kubectl to my new cluster"

Verify:

> "Show me the nodes in this cluster"

> "Create a namespace called 'training-**yourname**' and explain what namespaces are for"

**Note:** Each participant must use a unique namespace name — if everyone creates `training`, they will conflict with each other on the shared cluster. Add your own suffix, e.g. `training-cristi` or `training-42`.

### Checkpoint

- AKS cluster is running (`kubectl get nodes` shows Ready)
- Istio add-on is enabled
- You have a `training-**yourname**` namespace
- Terraform code in `infra/terraform/` is committed to Git

## Bonus E: Azure PostgreSQL (15 min)

Prompt Coding Tool:

> "Read docs/adrs/001-database-choice.md. Add to my Terraform: an Azure Database for PostgreSQL Flexible Server (Burstable B1ms) in my subnet. Create a database called 'training'. Store the connection string as a Kubernetes secret. Reference the ADR in code comments."

Review, plan, and apply.

Verify from inside the cluster:

> "Run a temporary PostgreSQL client pod in my Kubernetes cluster and connect to my Azure database to verify it's working. Run 'SELECT version()'"

Apply the migration from Exercise 2 against the Azure database:

> "Apply the companies migration to the Azure PostgreSQL instance."

### Checkpoint

- PostgreSQL Flexible Server is running in Azure
- The `companies` migration is applied on the Azure database
- The connection string is stored as a Kubernetes secret

## Bonus F: Containerize (10 min)

Dockerfiles are a standard pattern. No spec needed — just tell the agent what you need.

Prompt agentic coding tool:

> "I need to containerize both the API and the UI so I can deploy them. Can you create Dockerfiles for each? The API is Node.js and the UI is a Vite React app. Also update docker-compose.yml to run both containers plus PostgreSQL so I can test everything locally."

Test locally:

> "How do I build and run everything with docker compose?"

Run the command the agent gives you, then open your browser and verify the app works.

### Checkpoint

- Dockerfiles exist for both the API and UI
- `docker compose up` starts the full stack locally and the app is accessible in the browser

## Bonus G: GitHub Actions Pipeline (20 min)

This is the most complex bonus exercise. Spec it first.

Ask for a spec:

> "I need a CI/CD pipeline for this project. When I push to main, it should build Docker images for the API and UI, push them to Azure Container Registry, and apply Kubernetes manifests to deploy to my AKS cluster in the 'training-yourname' namespace (replace yourname with the suffix you used when creating your namespace). Authentication uses AZURE_CREDENTIALS stored as a GitHub secret. Use GitHub-hosted runners (ubuntu-latest). I also need the ACR created and Kubernetes manifests in k8s/ using Kustomize. Before you write any code, give me a spec — how you'd structure the GitHub Actions workflow, how the K8s manifests will be organized, and how the image tags will flow from build to deployment."

Review the spec. Things to look for:

- How many jobs are in the workflow? Does it build API and UI in parallel or sequentially?
- How are image tags generated? (Commit SHA is a good default.)
- How do the K8s manifests get updated — is it patching files using Kustomize?
- Will the ACR be created?

Give feedback or approve:

> "This spec looks good. Go ahead and build it."

Understand what was generated:

> "Walk me through this GitHub Actions workflow step by step. What triggers it, what does each job do, and how does the built image end up running in AKS?"

### Checkpoint

- GitHub Actions workflow file exists in `.github/workflows/`
- Kubernetes manifests are in `k8s/` using Kustomize
- You can explain how an image tag travels from `docker build` to a running pod

## Bonus H: Push and Deploy (10 min)

Prompt agentic coding tool:

> "Commit all changes with the message 'Add company directory with CI/CD', push to main, and tell me when the GitHub Actions pipeline starts."

Watch the pipeline run in GitHub Actions (Actions tab in your repo).

Once the pipeline completes:

> "Check the status of my pods, services, and ingress in the training-yourname namespace (use your actual namespace name). Then set up port-forwarding so I can access the app in my browser."

### Checkpoint

- GitHub Actions pipeline ran successfully on a GitHub-hosted runner
- Docker images are in ACR
- Pods are running in AKS (`kubectl get pods -n training` shows Running)
- You can access the app through the cluster

## Bonus I: Pipeline Test Gate (10 min)

Add tests to the pipeline:

> "Update the GitHub Actions workflow so unit tests run on every pull request and block the merge if they fail."

Create a PR to see it in action:

> "Create a branch called 'add-unit-tests', commit the test changes, push it, and open a Pull Request so I can see the tests run in the pipeline."

Break a test on purpose — change a validation rule in the API (e.g. make a required field optional). Watch the test fail in the pipeline. Fix it and confirm it passes again.

### Checkpoint

- GitHub Actions runs unit tests on PR and blocks merge on failure
- You've seen a test fail in the pipeline and fixed it
- You understand why unit tests run on PR but full deployment runs on merge to main

## Bonus J: Codebase Audit (15 min)

This repository ships with a set of audit agents that can analyze the entire codebase and produce a structured report covering security, infrastructure maturity, team health, and hosting configuration. You don't write any prompts — you just invoke the orchestrator agent and wait for it to finish.

### Run the audit orchestrator

In VS Code agent mode, switch to the **audit-orchestrator** agent and send:

> "Run a full audit of this codebase."

The orchestrator will coordinate four specialized sub-agents:

- **security-auditor** — scans for vulnerabilities, authentication gaps, insecure crypto, and dependency risks
- **infrastructure-auditor** — scores architecture patterns, build tooling, and engineering practices on a 1–5 maturity scale
- **team-auditor** — analyzes git history for commit velocity, churn, and collaboration patterns
- **hosting-auditor** — reviews Terraform and other IaC files for cloud security misconfigurations

This will take a few minutes. While it runs, read through `.github/AUDITS.md` to understand what each genre covers.

### Review the output

When the agents finish, they produce a set of filled templates in `audits/YYYY-MM-DD/` and an executive overview with:

- An overall health score (0–100)
- Per-genre findings with severity ratings and file-level evidence
- A prioritized action plan

Open the executive overview and read through the findings. Ask the agent to explain anything that isn't clear:

> "Explain the finding about [finding name]. What's the risk and how would I fix it?"

> "The infrastructure score is X/5. What would I need to change to move it to the next level?"

### Run a single-genre audit

You can also run individual auditors if you only want one perspective. Switch to the **security-auditor** agent and send:

> "Audit this codebase for security issues."

Or switch to **infrastructure-auditor** and send:

> "Audit this codebase for infrastructure maturity."

### Checkpoint

- The audit orchestrator completed and produced output in `audits/`
- You've read the executive overview and understand the health score
- You can explain at least two findings — what the risk is and how to address it
- You understand the difference between what each genre covers

---

### Troubleshooting During Infrastructure & Deployment

> "I asked you to apply the Terraform but it failed. Investigate the error, explain what went wrong, and fix it."

> "The AKS cluster was created but kubectl can't connect to it. Figure out why and fix my connection."

> "You deployed PostgreSQL but the verification query failed. Check if the database is running, whether the Kubernetes secret has the right credentials, and fix whatever is broken."

> "The GitHub Actions pipeline failed. Check the workflow run, find the failing step, explain what went wrong, and fix it."

> "The pipeline passed but my pods are in CrashLoopBackOff. Investigate the pod logs, check the container image, and fix it."

> "The app is deployed but I get 502 Bad Gateway in the browser. Trace the request path — ingress, service, pod — and find where it's breaking."

---

# What You Built Today (with bonus exercises)

```
GitHub Repository
├── api/                    # REST API (Express + TypeScript) with JWT auth
│   ├── migrations/         # Database schema (versioned)
│   └── tests/unit/         # Unit tests (run on PR)
├── ui/                     # React SPA (Vite)
│   └── src/__tests__/      # UI component tests
├── k8s/                    # Kubernetes manifests (Kustomize)
│   ├── base/
│   └── overlays/dev/
├── infra/terraform/        # Infrastructure as code (Azure)
├── docs/
│   ├── adrs/               # Architecture Decision Records
│   └── specs/              # Feature specifications
├── Dockerfile.api
├── Dockerfile.ui
├── docker-compose.yml
├── audits/                 # Audit reports (generated by audit agents)
│   └── YYYY-MM-DD/         # Health score, per-genre findings, action plan
└── .github/workflows/
    └── deploy.yml          # CI/CD pipeline (GitHub Actions → ACR → AKS)
```

Running in your Azure subscription:

```
Azure Subscription
├── Resource Group
├── Virtual Network (VNet + subnets + NSGs)
├── AKS Cluster
│   ├── Istio add-on (service mesh)
│   ├── training-yourname namespace
│   │   ├── API pods (your code)
│   │   ├── UI pods (nginx + React)
│   │   └── Ingress
├── Azure Database for PostgreSQL Flexible Server
└── Azure Container Registry (ACR)
```

Pipeline:

```
PR opened → Unit Tests → pass? → merge allowed
```

```
Merge to main → Unit Tests + Build + Push to ACR → Deploy to AKS
```
