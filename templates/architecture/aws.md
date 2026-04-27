# Architecture Template: AWS

## When to Use

The company runs on AWS or is willing to go all-in on AWS. Best fit when the team wants managed services to reduce operational burden and can accept AWS vendor lock-in in exchange for tighter integration, lower ops overhead, and access to the broadest serverless and managed service catalog.

## Architecture Overview

```
                         ┌─────────────┐
                         │  CloudFront  │  ← CDN / static React assets
                         └──────┬───────┘
                                │
                         ┌──────▼───────┐
                         │   AWS WAF    │  ← OWASP rules, rate limiting, bot control
                         └──────┬───────┘
                                │
                         ┌──────▼───────┐
                         │  ALB / NLB   │  ← L7/L4 load balancing, TLS termination
                         └──────┬───────┘
                                │
                    ┌───────────▼────────────┐
                    │      Amazon EKS        │
                    │  ┌──────────────────┐  │
                    │  │   Istio Mesh     │  │
                    │  │  ┌────────────┐  │  │
                    │  │  │ React UIs  │  │  │  ← nginx containers serving built React apps
                    │  │  │ (nginx)    │  │  │
                    │  │  ├────────────┤  │  │
                    │  │  │ API Svcs   │  │  │  ← backend microservices
                    │  │  ├────────────┤  │  │
                    │  │  │ Temporal   │  │  │  ← workflow workers
                    │  │  │ Workers    │  │  │
                    │  │  └────────────┘  │  │
                    │  └──────────────────┘  │
                    └───────────┬────────────┘
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                  │
     ┌────────▼──────┐  ┌──────▼───────┐  ┌──────▼───────┐
     │ Aurora         │  │ Temporal     │  │     S3       │
     │ PostgreSQL     │  │ Server       │  │              │
     │                │  │ (on EKS)     │  │              │
     └───────────────┘  └──────────────┘  └──────────────┘
```

## Core Platform

### Kubernetes — Amazon EKS

EKS with managed node groups or EKS Auto Mode. Istio deployed via Helm. Namespaces per application domain. Karpenter for node autoscaling.

### Database — Aurora PostgreSQL

Aurora PostgreSQL Flexible for the primary data tier. Multi-AZ by default. Connection pooling via PgBouncer sidecar or RDS Proxy. Automated backups, point-in-time recovery, read replicas for reporting workloads.

For workloads that need to stay portable, CloudNativePG operator can run PostgreSQL inside EKS as an alternative — but Aurora is the recommended default on AWS for reduced ops burden.

### Service Mesh — Istio

Istio installed via Helm on EKS. Provides mTLS between all services, traffic management (canary, blue-green), circuit breaking, retry policies, and distributed tracing. Istio Gateway handles internal routing. External traffic enters through ALB → Istio Ingress Gateway.

## Environment-Specific Services

### Ingress & Egress

| Concern | AWS Service |
|---|---|
| CDN | CloudFront — caches React static assets at edge, reduces origin load |
| WAF | AWS WAF on CloudFront and/or ALB — OWASP managed rules, rate limiting, geo-blocking |
| Load Balancer | ALB (L7) for HTTP/gRPC, NLB (L4) for TCP/TLS passthrough to Istio Gateway |
| TLS Certificates | ACM (AWS Certificate Manager) — auto-renewing, free, integrated with ALB/CloudFront |
| DNS | Route 53 — health-checked routing, alias records to ALB/CloudFront |

### Object Storage

S3 for file uploads, document storage, backups, Temporal archival, and React build artifact hosting (via CloudFront origin).

### Business Logic & Compute — Where Code Runs

Business logic lives in three tiers, chosen by complexity and durability requirements:

**1. Temporal Workers (Durable Workflows)**
For multi-step, long-running, or failure-sensitive business logic. Temporal handles retries, state persistence, timeouts, and compensation (saga patterns). Use for: order processing, onboarding flows, data pipelines, approval chains, multi-service orchestration, anything that needs to survive restarts or run for hours/days.

**2. Kubernetes Deployments & Services (Stateless APIs)**
Standard containers behind Istio for request/response business logic that doesn't need Temporal's durability. Use for: REST/gRPC APIs, CRUD operations, authentication endpoints, real-time queries, synchronous business rules. These are always-on pods scaled via HPA. This is where most simple business logic lives — a container running your API framework of choice.

**3. AWS Lambda (Event-Driven / Serverless)**
For short-lived, event-triggered logic that doesn't justify a persistent pod. Lambda scales to zero and handles burst traffic without capacity planning. Use for: webhook receivers, image/PDF processing, S3 event triggers, scheduled ETL jobs, lightweight data transformations, SNS/SQS consumers.

SQS/SNS provide async messaging between all three tiers. Step Functions should be avoided — Temporal covers the same ground with more power and portability.

**Decision guide:**

| Question | → Use |
|---|---|
| Does it need retries, state, or run longer than a few seconds? | Temporal |
| Is it a synchronous API serving user requests? | Kubernetes service |
| Is it triggered by an event and stateless? | Lambda |
| Is it a scheduled job? | Temporal (if complex) or Lambda + EventBridge (if simple) |

## Frontend Strategy — React

React apps built as static bundles, served from nginx containers running inside EKS behind Istio. nginx handles client-side routing (SPA fallback) and proxies API calls to backend services via Istio mesh networking.

CloudFront sits in front for caching and edge delivery. For apps that don't need server-side rendering, static assets can alternatively be served directly from S3 + CloudFront without a container.

## Workflow Orchestration — Temporal

Temporal Server deployed on EKS via the official Helm chart. Uses Aurora PostgreSQL as its persistence backend (Cassandra/Elasticsearch not required for most workloads — PostgreSQL visibility store is sufficient up to moderate scale).

Temporal Workers run as standard Kubernetes deployments inside the Istio mesh. Workers scale independently via HPA based on task queue depth. Temporal Web UI exposed internally for workflow visibility.

For companies that want zero Temporal ops burden, Temporal Cloud is an option — workers still run on EKS but the server is SaaS.

## Observability

| Concern | Tool |
|---|---|
| Metrics | Prometheus (in-cluster) → Amazon Managed Grafana or self-hosted Grafana |
| Logs | Fluent Bit → CloudWatch Logs or OpenSearch |
| Traces | Istio → OpenTelemetry Collector → AWS X-Ray or Jaeger |
| Dashboards | Grafana (Istio dashboards, Temporal dashboards, application dashboards) |

## Authentication & Authorization

### Authentication (Identity)

**Primary: Keycloak on EKS** — deployed via Helm, backed by Aurora PostgreSQL. Keycloak provides OIDC/OAuth2/SAML, user federation (LDAP, Active Directory), social login, MFA, and a full admin console. It issues JWT tokens consumed by all services in the mesh. CNCF incubating project with the broadest enterprise feature set.

**Alternative: AWS Cognito** — acceptable for simpler consumer-facing authentication where the company doesn't need Keycloak's admin capabilities. Cognito integrates natively with ALB (OIDC authentication action) and API Gateway. Limitations: limited customization of login flows, no equivalent admin console, pricing scales with MAU, and not portable. Use Cognito only when the application is simple and AWS lock-in is acceptable.

**Token flow:** User authenticates → Keycloak (or Cognito) issues OIDC JWT → JWT passed in Authorization header → Istio sidecar validates JWT at the mesh level → backend services extract claims for application-level decisions.

### Authorization

Three layers, each handling a different scope:

| Layer | Tool | Scope |
|---|---|---|
| Service-to-service | Istio Authorization Policies | Which services can call which services (east-west mesh rules) |
| Application-level | Cedar + Amazon Verified Permissions | Fine-grained user/role/resource authorization (e.g., "user with role X can edit resource Y") |
| Kubernetes admission | Cedar webhook or OPA Gatekeeper | What can be deployed to the cluster (pod security, image policies, resource limits) |

**Why Cedar on AWS:** Cedar is AWS's open-source policy language — 42-60x faster than OPA's Rego, more readable syntax, and supports formal verification (mathematically prove policies don't conflict). On AWS, Cedar pairs with Amazon Verified Permissions as a managed policy decision point, eliminating the need to run OPA sidecars. Cedar also has a Kubernetes authorization webhook for cluster-level policies.

**Istio authorization policies** are sufficient for service-to-service access control and don't require an external policy engine. They evaluate based on source identity (mTLS peer), JWT claims, HTTP method/path, and request headers.

## Security

- Istio mTLS for all east-west traffic.
- AWS WAF for north-south protection.
- Keycloak or Cognito for user authentication; OIDC JWT tokens validated at mesh edge.
- Cedar + Amazon Verified Permissions for fine-grained application authorization.
- IAM Roles for Service Accounts (IRSA) for pod-level AWS API access — no static credentials.
- EKS Pod Identity as the newer alternative to IRSA.
- Private subnets for worker nodes. Public subnets only for ALB/NLB.
- Secrets Manager or SSM Parameter Store for application secrets, synced via External Secrets Operator.
- Network policies via Calico or Istio authorization policies.

## AI Capabilities

### LLM Gateway — LiteLLM on EKS

LiteLLM proxy deployed as a Kubernetes service inside the Istio mesh. Provides a unified OpenAI-compatible API that all application code targets. LiteLLM handles routing to Bedrock, model fallback, cost tracking, rate limiting, and caching. Application code never calls Bedrock directly — it calls LiteLLM, making the AI tier swappable without code changes.

### Foundation Models — Amazon Bedrock

Bedrock is serverless — no GPU provisioning, no model hosting. Access to foundation models from Anthropic, Meta, Mistral, Amazon, Cohere, and others via a unified API. Pay per token. Access via IRSA/Pod Identity from EKS pods through LiteLLM.

Key Bedrock capabilities beyond raw inference:

| Capability | What It Does |
|---|---|
| Knowledge Bases | Managed RAG — point at S3 data sources, Bedrock handles chunking, embedding, retrieval. Alternative to self-built RAG. |
| Guardrails | Content filtering, hallucination detection (filters 75%+ hallucinated responses), PII redaction, topic denial. Works across any model. |
| Agents | Multi-step task automation with tool use and code execution. |
| Model Evaluation | Compare model outputs for quality, safety, and cost. |

### Vector Database — pgvector on Aurora PostgreSQL

Aurora PostgreSQL supports the pgvector extension natively. Since the architecture already uses Aurora as the primary database, enabling pgvector adds vector storage and similarity search without introducing a separate vector database. Handles up to ~5-10M vectors for most enterprise RAG use cases.

For larger-scale RAG or when managed ingestion is preferred, Bedrock Knowledge Bases with Amazon OpenSearch Serverless provides a fully managed alternative.

### AI Workflow Orchestration — Temporal

Temporal (already in the stack) orchestrates multi-step AI pipelines: document ingestion → chunking → embedding → storage, RAG query chains, agent tool-use loops, batch processing, and model evaluation workflows. Temporal's durability guarantees are critical for long-running AI operations that may involve retries, human-in-the-loop steps, or multi-model chains.

### Custom Model Hosting

For fine-tuned or custom models that aren't available on Bedrock, Amazon SageMaker provides managed model hosting with GPU instances. LiteLLM can route to SageMaker endpoints alongside Bedrock models.

## Trade-offs

| Advantage | Disadvantage |
|---|---|
| Deepest managed service integration | Highest vendor lock-in |
| Bedrock is serverless — zero GPU ops | Bedrock model availability may lag other providers |
| Aurora eliminates most database ops | Aurora pricing is higher than self-managed PostgreSQL |
| Bedrock Guardrails are production-ready | Guardrails add latency and per-request cost |
| CloudFront + WAF is turnkey | Migrating away requires rearchitecting ingress/egress |
| Lambda fills gaps without pods | Lambda cold starts; language/runtime constraints |
| ACM provides free auto-renewing TLS | ACM certs only work with AWS services |
