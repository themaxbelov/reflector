# Reflector AI Guardrail And Orchestration Specification

Date: 2026-03-08
Status: Draft v0.2
Depends On: product-specification.md v0.2, technical-architecture.md v0.3

## 1. Purpose

This document defines how Reflector should implement AI reflection in a way that is:

- tightly anchored to a specific article
- private to the user
- safe and predictable in production
- simple enough for a small team to operate
- extensible enough to add richer retrieval, evaluation, or agent-like behavior later

For MVP, Reflector should not be implemented as a general open-ended agent platform. It should be implemented as an article-scoped reflection workflow owned by the application backend.

## 2. Core Recommendation

Use a code-first AI orchestration layer inside Django.

Do not make a visual workflow builder, external agent backend, or generic multi-agent framework the primary production runtime for MVP.

Instead:

- Django owns the reflection session lifecycle
- Wagtail provides the source article content and metadata
- each AI session is scoped to exactly one article and one user
- the backend assembles the model context and policy instructions
- the backend validates, stores, and serves the responses

This approach matches the product’s real requirement: guided, bounded reflection around a specific post.

## 3. Position On Visual Builder Products

OpenAI’s developer platform now documents an Agent Builder and related AgentKit tooling.

Recommendation for Reflector:

- acceptable for prototyping workflows, testing prompts, or experimenting with future agentic features
- not recommended as the core production backend for MVP

Reasoning:

- product-critical rules such as article scoping, privacy, entitlement gating, moderation, and rate limits should remain in the application backend
- a visual workflow system may be useful for experiments, but it should not become the source of truth for core product behavior
- replacing or bypassing the backend-owned policy layer would create avoidable lock-in and make behavior harder to audit

## 4. AI System Shape

### 4.1 Session Layer

The session layer manages user-visible reflection threads.

Recommended rules:

- one user can have one or more AI conversations
- each AI conversation is scoped to a single article
- conversations are private and never exposed to other members
- conversation history is resumable per user and per article
- entitlement checks occur before starting or resuming a session

Suggested API surface:

- `POST /articles/{article_id}/reflection/messages`
- `GET /articles/{article_id}/reflection/thread`
- `POST /articles/{article_id}/reflection/thread/reset` if reset is supported later

### 4.2 Policy Layer

The policy layer is deterministic application logic that runs before and after the model call.

It should enforce:

- article exists and is published
- user is entitled to access the stream
- article language and stream language are known
- user and article identifiers are attached to the session
- input length and rate limits are respected
- abuse heuristics and cooldown state are checked
- only approved model tools or capabilities are available

For MVP, the approved tool list should be empty or nearly empty. The model does not need web browsing, arbitrary search, or autonomous tool use.

### 4.3 Prompt Layer

The prompt layer should be versioned in code and parameterized by article inputs.

The system prompt should instruct the model to:

- act as a private reflection guide
- stay adjacent to the selected article and stream
- respond in the article or stream language
- avoid generic assistant behavior
- redirect off-topic requests back to article-linked reflection
- avoid mentioning internal rules unless needed for refusal or redirection

The user-facing result should feel conversational, but the orchestration behind it should be structured and deterministic.

## 5. Article Grounding Strategy

Do not create a separate custom agent definition for each post.

Instead, create one reflection engine that is parameterized by article context.

Minimum context package:

- article id
- title
- summary
- body text or selected body chunks
- stream id
- language
- recent conversation history

Recommended preprocessing at publish time:

- generate plain-text normalized article content
- optionally generate a short article summary
- optionally extract 5 to 10 key ideas or themes
- optionally prepare 3 to 5 seed reflection prompts

These precomputed fields can improve consistency without requiring a complex retrieval system.

## 6. Model Output Contract

For MVP, use structured outputs rather than relying on completely free-form model text.

Suggested response shape:

- `reply_text`: the user-visible reflection response
- `mode`: one of `reflective_question`, `reframe`, `summary`, `boundary_redirect`, `clarification`
- `suggested_prompts`: zero or more short follow-up prompts the UI can display
- `safety_state`: one of `normal`, `soft_warning`, `cooldown`, `refusal`
- `topic_relevance`: one of `high`, `medium`, `low`

The backend can then:

- render the response consistently
- display recovery UI when the model redirects or refuses
- track off-topic patterns and moderation signals
- avoid tightly coupling UI behavior to brittle string parsing

## 7. Structured Outputs Recommendation

Use OpenAI Structured Outputs or an equivalent schema-validated response mode where supported.

Reasons:

- safer integration between backend and UI
- easier logging and evaluation
- reduced parsing fragility
- explicit handling of refusals

Implementation guidance:

- keep schemas in code using Pydantic or equivalent typed objects
- avoid schema drift by generating or validating schema definitions from the same types used in application code
- handle refusal cases explicitly

## 8. Off-Topic And Boundary Handling

When the user goes off-topic, the assistant should not continue as a general-purpose assistant.

Recommended response behavior:

1. briefly acknowledge the user message
2. state that the reflection stays anchored to the current article
3. offer 1 to 3 relevant ways back into the topic

This behavior should be treated as a product rule, not merely a prompt suggestion.

## 9. Tool Use Recommendation

For MVP, do not give the reflection assistant broad tools.

Avoid at launch:

- web search
- arbitrary file search
- autonomous tool calling across product systems
- multi-agent routing

Allowed at launch:

- deterministic backend-provided article context
- deterministic backend-provided conversation history

Possible later additions:

- retrieval over longer article archives
- internal tool calls for analytics or personalization features
- evaluation-only pipelines for prompt testing

## 10. Retrieval Recommendation

Do not start with a heavy vector-search system unless article length or archive size clearly requires it.

For MVP:

- short articles can usually be grounded directly in prompt context
- long articles can be pre-chunked and selectively included
- embeddings can be added later for archive search or more sophisticated grounding

If retrieval is needed later:

- keep retrieval article-bounded first
- do not let the model roam across unrelated content by default
- retrieval should strengthen topicality, not weaken it

## 11. Privacy And Data Handling

The backend must treat AI conversation data as private application data.

Required rules:

- AI conversations are never mixed with public comments
- routine staff access to raw AI conversations is disallowed
- support or trust-and-safety access must be auditable
- retention and deletion behavior must be documented before launch
- model provider data usage posture must be documented before launch

## 12. Abuse And Rate Limits

The AI layer must integrate with product abuse controls.

MVP should support:

- per-user request limits
- per-session cooldowns if needed
- detection of repeated off-topic steering or obvious spam
- warning and cooldown UI states
- staff-review flags for repeated misuse

The AI system should not be allowed to bypass application-level rate-limit enforcement.

## 13. Evaluation Strategy

Before launch, maintain a small but explicit evaluation set.

Recommended eval categories:

- article-grounded reflective prompts
- ambiguous but still relevant prompts
- clearly off-topic prompts
- adversarial attempts to break topic boundaries
- multilingual prompts in supported launch languages
- refusal and cooldown scenarios

The team should version:

- prompts
- schemas
- test conversations
- pass or fail expectations

## 14. MVP Implementation Plan

Launch implementation should include:

- Django orchestration layer
- article-scoped conversation storage
- structured response schema
- prompt templates stored in code
- model adapter abstraction in backend code
- logging of prompt version and model version per response
- evaluation dataset for regression checking

Deferred until later:

- open-ended agents
- multi-agent orchestration
- broad tool use
- visual workflow builder as runtime infrastructure
- archive-wide semantic retrieval unless clearly needed

## 15. Related Technical Artifacts

This document is complemented by:

- [docs/ai-api-contract.md](docs/ai-api-contract.md) for the backend request and response contract
- [docs/ai-evals.md](docs/ai-evals.md) for launch and regression evaluation guidance
