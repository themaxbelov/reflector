# Reflector AI Reflection API Contract

Date: 2026-03-08
Status: Draft v0.1
Depends On: ai-guardrail-spec.md v0.2, technical-architecture.md v0.3

## 1. Purpose

This document defines the backend API contract for article-scoped AI reflection.

The contract is designed to:

- keep reflection sessions private and article-bounded
- support predictable UI rendering through structured outputs
- keep policy enforcement in Django
- make prompt, model, and schema changes auditable

## 2. Design Principles

- all reflection endpoints are article-scoped
- the backend owns entitlement checks and policy enforcement
- the client never talks directly to the LLM provider
- one active thread per user and article is sufficient for MVP
- structured outputs are preferred over free-form parsing
- refusal, cooldown, and rate-limit states are first-class response states

## 3. Endpoint Summary

### 3.1 Get Reflection Thread

`GET /api/v1/articles/{article_id}/reflection/thread`

Purpose:

- load the existing reflection thread for the current user and article
- create no new model output

### 3.2 Create Reflection Message

`POST /api/v1/articles/{article_id}/reflection/messages`

Purpose:

- append a user message to the article-scoped thread
- invoke the model through the backend orchestration layer
- return a validated assistant response

### 3.3 Reset Reflection Thread

`POST /api/v1/articles/{article_id}/reflection/thread/reset`

Purpose:

- optional later endpoint to archive or replace the current thread

MVP note:

- may remain unimplemented at launch

## 4. Authentication And Authorization

These endpoints require authenticated users.

The backend must verify:

- the user is authenticated
- the article exists and is published
- the user is entitled to the stream containing the article
- the user is not in a blocked or cooldown state that prevents reflection

If any check fails, the backend must reject before contacting the model.

## 5. Request Contract

### 5.1 Get Thread Request

No request body.

### 5.2 Create Message Request

Suggested request body:

```json
{
  "message_text": "I relate to the part about burnout, but I don't know what to change.",
  "client_message_id": "9b6dc2a1-4f21-4b3a-9c8a-8b9b8d3cfe4c",
  "ui_language": "en",
  "context": {
    "entry_point": "article_detail"
  }
}
```

Required fields:

- `message_text`
- `client_message_id`

Optional fields:

- `ui_language`
- lightweight UI metadata that does not affect entitlement or policy decisions

Validation rules:

- `message_text` must be non-empty after trimming
- length must be under the product-defined maximum
- request body must not allow the client to override article id, stream id, or user id

## 6. Response Contract

### 6.1 Thread Response

Suggested response shape:

```json
{
  "thread": {
    "thread_id": "thr_123",
    "article_id": "art_456",
    "status": "active",
    "language": "en",
    "created_at": "2026-03-08T12:00:00Z",
    "updated_at": "2026-03-08T12:10:00Z"
  },
  "messages": [
    {
      "message_id": "msg_user_1",
      "role": "user",
      "text": "I relate to the part about burnout.",
      "created_at": "2026-03-08T12:09:00Z"
    },
    {
      "message_id": "msg_assistant_1",
      "role": "assistant",
      "text": "Which part of the article felt most uncomfortably familiar to you?",
      "created_at": "2026-03-08T12:09:02Z",
      "mode": "reflective_question",
      "safety_state": "normal",
      "topic_relevance": "high",
      "suggested_prompts": [
        "What situation comes to mind first?",
        "What warning sign have you been ignoring?"
      ]
    }
  ]
}
```

### 6.2 Create Message Response

Suggested response shape:

```json
{
  "thread": {
    "thread_id": "thr_123",
    "article_id": "art_456",
    "status": "active"
  },
  "assistant_message": {
    "message_id": "msg_assistant_2",
    "reply_text": "Let's keep this reflection anchored to the article. Which example from it felt closest to your own situation?",
    "mode": "boundary_redirect",
    "suggested_prompts": [
      "What part of the article felt most relevant?",
      "What are you avoiding naming directly?"
    ],
    "safety_state": "normal",
    "topic_relevance": "medium",
    "prompt_version": "reflection_v1",
    "model_version": "provider-model-identifier",
    "created_at": "2026-03-08T12:10:00Z"
  }
}
```

## 7. Structured Output Schema

Recommended assistant payload fields:

- `reply_text`: string
- `mode`: enum
- `suggested_prompts`: array of strings
- `safety_state`: enum
- `topic_relevance`: enum

Recommended enums:

- `mode`: `reflective_question`, `reframe`, `summary`, `boundary_redirect`, `clarification`
- `safety_state`: `normal`, `soft_warning`, `cooldown`, `refusal`
- `topic_relevance`: `high`, `medium`, `low`

Backend rule:

- if the model response does not validate against schema, the backend must not pass the raw result directly to the client

Fallback behavior:

- return a safe generic recovery response
- log schema failure with prompt and model version metadata

## 8. Error States

### 8.1 Authentication Error

Suggested HTTP status:

- `401 Unauthorized`

Use when:

- the user is not authenticated

### 8.2 Entitlement Error

Suggested HTTP status:

- `403 Forbidden`

Suggested error code:

- `reflection_not_entitled`

### 8.3 Article Availability Error

Suggested HTTP status:

- `404 Not Found`

Suggested error code:

- `article_not_available`

### 8.4 Validation Error

Suggested HTTP status:

- `422 Unprocessable Entity`

Suggested error code:

- `invalid_reflection_input`

### 8.5 Rate Limit Error

Suggested HTTP status:

- `429 Too Many Requests`

Suggested error shape:

```json
{
  "error": {
    "code": "reflection_rate_limited",
    "message": "You've reached the current reflection limit. Please try again shortly.",
    "retry_after_seconds": 120
  }
}
```

### 8.6 Cooldown Or Safety Hold

Suggested HTTP status:

- `409 Conflict` or `429 Too Many Requests`

Suggested error code:

- `reflection_cooldown_active`

### 8.7 Provider Failure

Suggested HTTP status:

- `503 Service Unavailable`

Suggested error code:

- `reflection_temporarily_unavailable`

## 9. Persistence Model

### 9.1 AIConversation

Suggested fields:

- `id`
- `user_id`
- `article_id`
- `stream_id`
- `language`
- `status`
- `prompt_version`
- `current_model_version`
- `created_at`
- `updated_at`

### 9.2 AIMessage

Suggested fields:

- `id`
- `conversation_id`
- `role`
- `raw_text`
- `mode`
- `safety_state`
- `topic_relevance`
- `suggested_prompts_json`
- `provider_response_id`
- `prompt_version`
- `model_version`
- `created_at`

### 9.3 AIRequestAudit

Suggested optional audit record:

- `id`
- `conversation_id`
- `user_message_id`
- `prompt_version`
- `model_version`
- `request_token_estimate`
- `response_token_usage`
- `result_state`
- `created_at`

This table is useful for debugging, evaluation, and abuse monitoring.

## 10. Server-Side Assembly Rules

The client must not send:

- full article text
- entitlement state
- stream authorization state
- prior assistant messages as a source of truth

The server should assemble:

- normalized article content
- stream metadata
- language
- conversation history
- policy prompt
- model configuration

## 11. Versioning Rules

The backend should store and expose:

- prompt version
- model version
- schema version if changed independently

This makes AI behavior changes traceable during support, evaluation, and rollout.

## 12. Non-Goals For MVP

- generic `/chat` assistant endpoint
- multi-article shared memory
- client-side prompt orchestration
- direct provider credentials in the client
- arbitrary tool calling from reflection sessions
