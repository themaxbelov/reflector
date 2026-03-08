# Reflector Technical Architecture

Date: 2026-03-08
Status: Draft v0.3
Depends On: product-specification.md v0.2, entitlement-rules.md v0.1, ai-guardrail-spec.md v0.2, ai-api-contract.md v0.1

## 1. Goals And Constraints

This architecture is designed for a small company shipping with a few employees and supporting roughly 10k monthly active users.

The primary goal is a system that is:

- simple to operate
- based on proven technology with large ecosystems
- cheap enough to launch without a large platform team
- scalable enough to handle normal content publishing, subscriptions, AI reflection, notifications, and community activity at the target size
- extensible enough to add Android, richer media, better moderation, and more packaging options later without a rewrite
- pleasant and disciplined for day-to-day development by a small team

This architecture intentionally avoids:

- microservices as a starting point
- hard vendor lock-in where a conventional abstraction is practical
- cutting-edge frameworks whose long-term operational story is unclear
- infrastructure complexity that requires dedicated DevOps headcount on day one

It should also support a practical progression:

- local development and staging on self-hosted infrastructure
- a lab or early-production environment on a moderately sized Hetzner server or VPS
- later migration to managed cloud services without a full rewrite if scale, reliability, or team size require it

## 2. Recommended Architecture Shape

Use a modular monolith with background jobs.

That means:

- one primary backend application containing well-separated modules
- one relational database
- one background worker process consuming jobs from the same codebase
- one web frontend
- one iOS client
- one CMS

Recommended module boundaries inside the backend:

- auth and user accounts
- subscriptions and entitlements
- content delivery
- comments and moderation
- AI orchestration
- notifications
- analytics event ingestion
- admin operations

This gives the small team one deployable backend to understand, one schema to manage, and one place to enforce critical rules like entitlement checks. If a future hotspot emerges, specific modules can later be extracted without throwing away the current design.

## 3. Technology Selection Principles

- choose boring, widely-used components first
- prefer PostgreSQL for primary data storage
- prefer object storage over storing media in the database
- prefer REST or pragmatic JSON APIs over early GraphQL complexity
- use asynchronous jobs for webhooks, notifications, and non-blocking AI side effects
- keep application ownership over entitlement logic even if billing providers differ
- use managed services where they materially reduce ops load for a small team

## 4. Recommended Stack

### 4.1 Application Layer

Recommended default:

- web frontend: Next.js with TypeScript
- mobile client: React Native preferred, Flutter as a viable alternative, native Swift only if the team decides not to optimize for Android reuse
- backend: Django with Django REST Framework and Wagtail

Python development tooling recommendation:

- use `uv` for Python dependency management, virtual environments, and lockfiles
- use `ty` as a mandatory type-checking gate for backend code
- use `pytest` and `pytest-django` for backend tests

Preferred recommendation for this company profile:

- Django plus Django REST Framework, with Wagtail for editorial CMS

Reasoning:

- Django is proven, stable, and unlikely to go out of fashion suddenly
- Wagtail is a mature Django-native CMS that fits an editorial article product well
- Django admin and Wagtail admin can cover most internal operations without adding a second backend platform
- Django works well for modular monoliths, background jobs, and PostgreSQL-centric systems
- the hiring and maintenance market for Django is broad and predictable

Mobile recommendation:

- prefer React Native for this product if the web frontend is already TypeScript-based and Android is expected later
- React Native is not suboptimal at this scale; it is a pragmatic choice for a content-and-workflow-heavy app with moderate UI complexity
- Flutter, the Dart-based option, is also mature and viable, but it adds another language and a separate development ecosystem
- choose native Swift only if the product is expected to stay iOS-only for a long time or if the team needs unusually high iOS-specific UI polish very early

React Native does not guarantee large UI code reuse with the web app, but it does reduce hiring and mental-overhead costs compared with introducing Dart or maintaining separate iOS and Android native clients.

### 4.2 Data And Storage

- primary database: PostgreSQL
- cache and job broker: Redis
- media storage: S3-compatible object storage
- CDN: CloudFront, Cloudflare, or equivalent

Why PostgreSQL:

- proven reliability
- strong transactional model for subscriptions and entitlements
- rich indexing and JSON support where helpful
- easy migration path from managed to self-hosted or the reverse

### 4.3 Background Jobs

Use a job queue for:

- billing webhook processing
- entitlement reconciliation
- push notification fan-out
- analytics event forwarding or aggregation
- moderation review workflows if needed later

Recommended options:

- Django path: Celery or Dramatiq with Redis
- NestJS path: BullMQ with Redis

### 4.4 AI Integration Approach

Recommended model:

- implement AI reflection as a code-first orchestration layer inside Django
- treat AI as an article-scoped workflow, not as a general open-ended agent runtime
- use structured outputs for response contracts where supported

Why this approach fits Reflector:

- the product needs article-specific grounding, not broad autonomy
- privacy, entitlement checks, rate limits, and topic boundaries belong in application code
- the backend should remain the source of truth for conversation storage and policy enforcement

Position on OpenAI Agent Builder or similar visual tooling:

- acceptable for prototyping, testing prompts, or future experiments
- not recommended as the primary production backend for MVP

For production MVP, the backend should own:

- session lifecycle
- prompt versioning
- article context assembly
- structured response validation
- moderation and abuse signals

### 4.5 Authentication And Identity Ownership

Recommendation:

- Django should own canonical identity, credentials, entitlements, and user profile data
- Next.js and React Native should be clients of the Django auth system, not separate identity authorities

Why Django should own auth:

- subscriptions, entitlements, AI conversations, moderation, and notification preferences already live with the backend domain model
- splitting identity ownership between Next.js and Django would create unnecessary synchronization and debugging problems
- the product needs one canonical user record across web, iOS, and later Android

Recommended ownership model:

- PostgreSQL behind Django is the source of truth for users, credentials, profile data, device tokens, and auth-linked preferences
- Next.js should hold only client-facing session state and cached profile data
- React Native should hold only client tokens or session pointers needed for authenticated API use

Recommended auth approach:

- Django issues and validates authentication
- web should prefer secure, httpOnly session cookies when the deployment topology allows same-site cookie use
- mobile should use short-lived access tokens with rotating refresh tokens issued by Django
- if one unified token strategy is preferred across web and mobile, Django should still be the issuer and source of truth

Recommended libraries and patterns:

- use Django auth as the core identity system
- use `django-allauth` or a similar mature package for email-password flows and future social login if needed
- use DRF-compatible token issuance for mobile APIs

Avoid:

- making Next.js auth the canonical source of user data
- storing authoritative user profile state outside Django
- allowing entitlement checks to depend on frontend session interpretation alone

### 4.6 CMS

Recommended model:

- use Wagtail inside the Django application for editorial content rather than building a separate CMS platform first

Why Wagtail first:

- it keeps the editorial stack inside the same Python application and deployment model
- it avoids operating a second backend runtime just for content management
- it fits structured editorial content, moderation-aware publishing, and preview workflows well
- it is proven and much less likely to create migration pressure from ecosystem churn

Alternative self-hosted options:

- Directus if the team later wants a clearly separate headless CMS product
- Strapi only if the team becomes strongly Node-centric and wants the CMS to live in that ecosystem

Recommendation:

- start with Wagtail
- expose app-facing content through Django APIs rather than letting web or mobile depend directly on CMS schemas
- if content operations outgrow Wagtail later, migration to a separate CMS is possible because the app clients talk to Django, not to the CMS directly

Migration note:

- Wagtail is not a dead end; it is a reasonable first CMS for a Django-first company, and later migration is practical if content modeling or organizational needs change

### 4.7 Self-Hosted Platform Tooling

If self-hosting is chosen for development, staging, and possibly early production, use a lightweight deployment control plane rather than managing raw Docker by hand.

Recommended choice:

- Coolify for deployment management on Hetzner-hosted servers or VPS instances

Why Coolify:

- simpler operational model for a small team than hand-rolled Docker Compose plus shell scripts
- good fit for deploying web app, backend app, worker, Redis, and utility services
- sufficient for lab and staging environments and acceptable for early production if backup and monitoring discipline exists

Dokploy is also viable, but Coolify is the better default here because it is more established and easier to recommend as a pragmatic standard choice.

CI/CD recommendation:

- GitHub Actions as the default CI/CD path
- build and test in GitHub Actions
- deploy to Coolify through webhook or API trigger
- avoid building a self-hosted CI system early unless there is a strong compliance or network-isolation requirement

### 4.8 Development Environment And Quality Gates

Recommended backend development setup:

- use `uv` to create and sync the Python environment from project metadata and lockfiles
- keep backend dependencies in `pyproject.toml`
- run backend tests with `pytest`
- run mandatory backend type checks with `ty`

Recommended CI gates for Django code:

- dependency sync succeeds with `uv`
- backend test suite passes with `pytest`
- type checks pass with `ty`

If additional linting or formatting tools are added later, they should remain secondary to these required gates rather than replacing them.

## 5. Cloud-Managed And Self-Hosted Deployment Options

Both are possible. The backend design should stay portable by packaging the application in containers and keeping core state in PostgreSQL, Redis, and object storage abstractions.

### 5.1 Option A: Managed Cloud

Suggested shape:

- web frontend on Vercel or a similar managed platform
- backend app and worker on AWS ECS Fargate, Render, or Fly.io
- PostgreSQL on AWS RDS or a managed Postgres provider
- Redis on ElastiCache, Upstash, or managed Redis provider
- object storage on S3
- CDN via CloudFront or Cloudflare
- monitoring via Sentry plus managed log aggregation
- CMS equivalent can be handled by Wagtail running in the backend stack rather than a separate SaaS CMS

Pros:

- lowest operations burden for a small team
- fast path to launch
- easier backups, patching, and scaling at the target size
- good fit for 10k MAU with modest engineering overhead

Cons:

- higher vendor spend over time
- some dependency on managed platform behavior and pricing
- less control over every operational detail

Recommendation:

- a good later target if the self-hosted path becomes operationally noisy

### 5.2 Option B: Self-Hosted Or Mostly Self-Hosted

Suggested shape:

- web frontend, backend app, and worker containers on Hetzner-hosted servers or VPS instances
- Coolify as the deployment and environment management layer
- PostgreSQL as plain self-hosted Postgres or a managed Postgres service
- Redis as a self-hosted container or managed Redis if desired
- object storage on SeaweedFS in S3-compatible mode as the default self-hosted option
- managed S3-compatible object storage remains a valid alternative if the team wants to reduce storage operations burden while still self-hosting the main application stack
- CDN via Cloudflare
- Wagtail running within the Django application
- observability via Sentry, Prometheus, Grafana, and central logs

Pros:

- lower recurring platform cost in some cases
- more control over data location and infrastructure choices
- easier to align with stronger self-hosting preferences
- works well for dev, staging, and an early-production Hetzner deployment at the target scale

Cons:

- higher operational load
- greater burden for backups, upgrades, patching, and incident response
- more risk for a very small team without dedicated ops ownership

Recommendation:

- this is a valid launch path if the team accepts the operational responsibility and keeps the stack boring

Database guidance:

- prefer plain PostgreSQL over self-hosted Supabase for this architecture
- Supabase is useful when its auth, realtime, and client platform are central to the app, but here Django already owns auth, business logic, and APIs
- adding self-hosted Supabase would mostly add moving parts rather than reducing complexity

Object storage guidance:

- prefer SeaweedFS for self-hosted S3-compatible storage in this architecture
- run it in the simplest viable layout first rather than over-designing a distributed storage topology
- if storage operations become noisy before app scale justifies self-hosting, move media storage to a managed S3-compatible service without changing application-level storage interfaces

### 5.3 Portability Guidance

To keep both options viable:

- containerize the backend and worker
- containerize the Next.js frontend
- keep configuration in environment variables and secret stores
- avoid platform-specific database features unless clearly justified
- use S3-compatible storage interfaces
- keep editorial content access behind Django delivery APIs rather than exposing Wagtail models directly to clients
- centralize payment provider and AI provider adapters behind interfaces in the codebase
- keep infrastructure assumptions compatible with migration from Hetzner and Coolify to managed cloud services later

## 6. Recommended Architecture Decision

Launch with a self-hosted-friendly modular monolith built for later cloud migration.

Specifically:

- Next.js web app
- React Native mobile app for iOS at launch and Android later
- Django backend API with Wagtail admin and editorial workflows
- Django worker process with Redis-backed jobs
- PostgreSQL
- SeaweedFS or managed S3-compatible media storage
- Coolify for lab and staging deployments, and acceptable for early production on Hetzner if operational discipline is in place
- Sentry and basic log aggregation
- GitHub Actions for CI and deployment triggers

This keeps the initial system understandable by a few engineers, supports the target scale comfortably on a moderately beefy server, and preserves a clean migration path to managed cloud infrastructure later.

It also avoids the two common startup mistakes:

- overbuilding microservices too early
- choosing trendy infrastructure that later needs to be unwound

## 7. High-Level Component Architecture

```text
Web App / React Native App
        |
        v
Django Backend Application
        |
        +-- Wagtail Admin + Editorial Workflows
        +-- Auth + Accounts
        +-- Subscription + Entitlements
        +-- Content Delivery
        +-- Comments + Moderation
        +-- AI Orchestration
        +-- Notifications
        +-- Analytics Ingestion
        |
        +--> PostgreSQL
        +--> Redis / Job Queue
        +--> Object Storage + CDN
        +--> Billing Providers
        +--> Push Providers
        +--> LLM Provider
```

## 8. Core Flows

### 8.1 Content Publishing Flow

1. Staff author creates or updates content in Wagtail.
2. Wagtail publishes content.
3. Backend fetches or receives the new content state.
4. Backend writes normalized content metadata to PostgreSQL if required for product operations.
5. Feed entries become available to entitled users.
6. Notification jobs are created for eligible subscribers.

### 8.2 Purchase And Entitlement Flow

1. Billing provider event is received.
2. Backend verifies and normalizes the event.
3. Subscription state is updated in PostgreSQL.
4. Entitlement rules are evaluated.
5. Access changes are persisted.
6. Analytics jobs are queued if needed.

### 8.3 AI Reflection Flow

1. User opens an article-scoped reflection session.
2. Backend loads the article context, stream metadata, user thread history, and AI policy rules.
3. Backend applies deterministic policy checks, including entitlement, rate limits, and topic-boundary rules.
4. Backend constructs the provider request using versioned prompt templates and structured output definitions.
5. LLM response returns to the backend.
6. Backend validates the structured response, stores conversation state, and returns the safe response to the client.
7. Optional abuse checks and analytics events run asynchronously where possible.

### 8.4 Push Notification Flow

1. The React Native app registers for remote notifications on iOS.
2. APNs returns a device token.
3. The app sends that token to Django after authentication.
4. Django stores the device token, platform, app version, and notification preferences.
5. When content is published, Django creates a NotificationEvent and enqueues delivery jobs.
6. Worker jobs select eligible users by entitlement, stream, language, and preference settings.
7. The worker sends notifications to APNs.
8. Notification payloads deep-link the user into the relevant article screen.

At launch, direct APNs integration is sufficient. When Android is added later, the notification module can add FCM behind the same provider abstraction.

### 8.5 Mobile App Flow

1. The mobile app authenticates against Django.
2. The app loads feed, article, comments, and AI reflection data from Django APIs.
3. In-app purchases are initiated with StoreKit on device.
4. Purchase data is sent to Django for verification and entitlement update.
5. The app refreshes account state from Django after purchase or restore.
6. AI requests go through Django rather than calling the LLM provider directly.
7. Push notifications open the app to the relevant article or member surface.

The mobile app should remain a relatively thin client. Business rules, entitlements, moderation, and AI policy should stay server-side.

## 9. AI Runtime Design

Reflector should implement AI reflection as a backend-owned workflow, not as a generic agent platform.

Recommended layers:

- session layer: one private conversation per user and article
- policy layer: entitlement, rate limit, and abuse checks before model execution
- prompt layer: versioned system and task prompts parameterized by article content

Recommended context package:

- article id
- title
- summary
- article body or selected chunks
- stream id and language
- recent conversation history

Recommended output contract:

- reply text
- response mode such as reflective question, summary, or boundary redirect
- suggested follow-up prompts
- safety state
- topic relevance band

The full prompt and guardrail design is documented in [docs/ai-guardrail-spec.md](docs/ai-guardrail-spec.md).
The concrete backend request and response contract is documented in [docs/ai-api-contract.md](docs/ai-api-contract.md).

## 10. Data Ownership

### 10.1 PostgreSQL Owns

- users
- credentials and auth-linked identity state
- subscriptions
- entitlements
- stream metadata
- normalized article metadata if needed by the app
- Wagtail editorial models and publishing state
- AI conversation metadata and messages
- comments and moderation actions
- notification history
- analytics event pointers or lightweight event records if stored internally

### 10.2 Wagtail Owns

- editorial article source content
- editorial scheduling and preview state
- media references and editorial metadata

Wagtail is not treated as a separate system boundary in the initial architecture. It is an editorial subsystem within the Django application.

### 10.3 Object Storage Owns

- uploaded images and future media assets

## 11. API Design Guidance

Use versioned JSON APIs.

Recommended characteristics:

- REST-style endpoints
- session or token-based auth suitable for web and mobile
- consistent entitlement check middleware
- idempotent webhook endpoints where needed
- pagination for feeds, comments, and admin lists
- explicit admin endpoints separated from member endpoints
- content delivery responses shaped for app consumption rather than mirroring Wagtail internals
- AI reflection endpoints that are article-scoped rather than general assistant endpoints

Avoid starting with:

- public GraphQL unless there is a clear product need
- frontend-direct billing logic that bypasses backend normalization
- provider-specific entitlement rules embedded in the client
- broad open-ended agent endpoints that are not tied to article context
- frontend-owned canonical identity separate from Django

## 12. Security And Privacy Architecture

- all transport over HTTPS
- server-side entitlement enforcement for premium actions
- role-based access control for members, moderators, staff authors, editors, and admins
- encrypted secrets in a secret manager or equivalent
- least-privilege access to private AI conversations
- audit logging for moderation, entitlement overrides, and sensitive support access
- object storage access through signed URLs or protected delivery patterns where appropriate
- prompt versions, model versions, and refusal states should be logged for debugging without exposing raw private user content more broadly than necessary

## 13. Reliability And Scale Expectations

For roughly 10k MAU, the architecture should comfortably handle expected load with modest horizontal scaling.

Expected strategy:

- scale the web tier independently from the worker tier
- keep the database vertically scaled first, then optimize indexes and query patterns before adding more complexity
- queue slow or bursty tasks instead of performing them in request time
- cache selective read-heavy responses rather than adopting a large caching layer everywhere

At this scale, operational simplicity matters more than theoretical hyperscale patterns.

## 14. Observability

Minimum launch observability:

- application error tracking
- structured logs
- request latency metrics
- job success and failure metrics
- billing webhook processing metrics
- entitlement mismatch metrics
- AI provider latency and error metrics
- AI refusal, boundary-redirect, and schema-validation failure metrics

Recommended tooling:

- Sentry for errors
- Loki-compatible logs or another simple central log stack
- basic infrastructure and database monitoring
- health checks for PostgreSQL, Redis, object storage, and worker queues
- CI visibility for `pytest` and `ty` results

## 15. Backup And Recovery

- automated PostgreSQL backups with tested restore procedure
- object storage versioning or backup policy for important media
- Wagtail content export or database backup plan
- documented recovery steps for billing webhook replay and entitlement reconciliation
- documented Coolify service restore procedure for lab and staging

Recovery planning should assume that a few employees may need to execute it without a dedicated SRE team.

## 16. Build Vs Buy Guidance

Build internally:

- entitlement logic
- AI orchestration rules
- comments and moderation logic tightly tied to the product
- admin views specific to subscriptions, moderation, and entitlement health
- prompt templates, response schemas, and evaluation sets for article-scoped reflection
- Django-owned auth and identity flows

Buy or use managed service:

- error tracking and observability basics
- payment processing infrastructure

Use open-source/self-hosted first where it reduces cost without materially raising complexity:

- Wagtail for CMS
- Coolify for deployment management
- PostgreSQL and Redis in self-hosted or lightly managed form
- SeaweedFS for S3-compatible storage when a managed object store is not being used

Be cautious about buying:

- niche backend frameworks
- specialized community tools that cannot express the product’s access model
- AI orchestration layers that hide too much of the prompt and policy logic
- visual agent builders as the primary runtime for product-critical reflection behavior

## 17. Migration And Evolution Path

This architecture should evolve without rewrite in the following order:

1. add Android client against the same backend APIs
2. add richer media types using MediaAsset.type
3. add comment replies using parentCommentId
4. add more plans and stream bundles through entitlement rules
5. add article-bounded retrieval if longer content or archive search justifies it
6. add external paid-community integration if the product later justifies it
7. migrate selected infrastructure layers from Hetzner and Coolify to managed cloud offerings if reliability or ops load justifies it
8. split high-load modules into separate services only if real operational pain appears

## 18. Architecture Decision Summary

- choose a modular monolith, not microservices
- prefer Django plus Wagtail plus PostgreSQL plus Redis plus S3-compatible object storage
- prefer React Native over Flutter or separate native clients for this team shape and roadmap
- use Coolify plus Hetzner for lab, staging, and potentially early production if ops discipline is acceptable
- prefer plain PostgreSQL over self-hosted Supabase in a Django-first system
- implement AI as a backend-owned, article-scoped reflection workflow rather than a general agent runtime
- use `uv`, `ty`, and `pytest` as required backend development tooling and CI gates
- keep Django as the canonical identity owner for web and mobile
- preserve portability through containers and standard infrastructure abstractions
- optimize for maintainability by a small team over fashionable architecture choices
