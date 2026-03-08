# Reflector MVP User Stories And Acceptance Criteria

Date: 2026-03-08
Status: Draft v0.2
Depends On: product-specification.md v0.2, entitlement-rules.md v0.1, ai-guardrail-spec.md v0.2

## 1. Scope

These stories cover the trimmed MVP only:

- web and iOS launch
- one all-access paid plan
- article-first content with text and images
- private AI reflection tied to articles
- article-level comments
- lightweight moderation and entitlement operations

## 2. Visitor And Acquisition

### US-001 View Marketing Site

As a visitor, I want to understand what Reflector offers so that I can decide whether to subscribe.

Acceptance criteria:

- the marketing site explains the value proposition, streams, and member benefits
- premium features are described without exposing private member content
- the visitor can reach sign up or purchase entry points from the main landing experience

### US-002 Start Checkout

As a visitor, I want to start checkout from the website so that I can become a paying member.

Acceptance criteria:

- the visitor can start checkout from at least one primary call to action
- the selected plan is clearly shown before payment
- the system records a checkout-started event

### US-003 Create Account

As a visitor, I want to create an account so that my purchases and activity can be tied to one identity.

Acceptance criteria:

- the visitor can register with email and password
- duplicate-email handling is clear and non-destructive
- successful registration creates a reusable account for web and iOS

## 3. Subscription And Access

### US-010 Complete Web Purchase

As a visitor, I want to purchase on the web so that I gain member access immediately.

Acceptance criteria:

- a successful web payment creates or updates the user subscription record
- the entitlement service enables ALL_ACCESS_MEMBER after provider verification
- the user lands in a member state without manual support intervention

### US-011 Complete iOS Purchase

As an iOS user, I want to purchase through the App Store so that my access works inside the app.

Acceptance criteria:

- a successful App Store subscription is verified by the backend
- the subscription is linked to the same user identity used by the product
- entitlement activation unlocks premium content and AI reflection in the app

### US-012 Restore Purchase

As a subscriber, I want to restore my purchase so that I can regain access after reinstalling or switching devices.

Acceptance criteria:

- restore purchase reconnects a valid subscription to the correct account
- restore purchase does not create duplicate entitlements
- restored access returns the user to the correct premium state

### US-013 See Subscription Status

As a subscriber, I want to view my subscription status so that I understand whether my access is active.

Acceptance criteria:

- the account area shows active, cancelling, grace-period, or expired state in clear language
- if access is ending, the effective end date is shown when available
- if restore or billing action is needed, the UI presents the relevant next step

## 4. Content Experience

### US-020 Browse Stream Feed

As a subscriber, I want to browse my entitled content feed so that I can find recent content to read.

Acceptance criteria:

- the member feed shows recent content ordered by recency
- only content from entitled streams is shown
- stream and language labels are visible where relevant

### US-021 Open Article

As a subscriber, I want to open an article so that I can read premium content.

Acceptance criteria:

- entitled users can open article detail from the feed
- article detail renders title, summary, body content, and associated images
- non-entitled users are redirected to the appropriate paywall or account state

### US-022 Resume Reading Context

As a subscriber, I want the product to remember my reading progress so that I can return without losing context.

Acceptance criteria:

- the system stores at least a basic read or opened state per article
- returning to the feed can visually distinguish opened or read content if implemented in MVP design
- stored reading state is scoped to the signed-in user

### US-023 Handle Language-Specific Streams

As a subscriber, I want clear language context so that I know which stream and article space I am in.

Acceptance criteria:

- the active stream or article language is visible in the UI
- comments and AI reflection are clearly tied to the language-specific stream context
- if a preferred language stream is unavailable, the UI communicates that clearly

## 5. AI Reflection

### US-030 Start Reflection Session

As a subscriber, I want to start AI reflection from an article so that I can privately reflect on what I read.

Acceptance criteria:

- each premium article offers a visible entry point to reflection
- a new or existing article-scoped AI session opens for the user
- the initial AI context is grounded in the selected article and stream

### US-031 Stay On Topic

As a subscriber, I want the AI to stay focused on the article so that the experience remains coherent and useful.

Acceptance criteria:

- off-topic prompts are redirected rather than answered as open-domain chat
- the redirect response is brief and offers a path back to article-based reflection
- the AI does not behave like a general-purpose assistant

### US-032 Resume Reflection Thread

As a subscriber, I want to resume my prior reflection thread so that I can continue later.

Acceptance criteria:

- each user has a private reflection thread per article
- leaving and returning to the article restores the same thread history
- no other member can view the thread

### US-033 Respect Privacy Rules

As a subscriber, I want confidence that my AI reflection is private so that I feel safe using it.

Acceptance criteria:

- AI conversation history is not exposed in any public community surface
- normal staff roles do not have routine raw access to private conversations
- the UI communicates that reflection is private

### US-034 Apply Rate Limits Gracefully

As a subscriber, I want clear feedback when I hit an AI limit so that I understand what happened.

Acceptance criteria:

- if a rate limit or cooldown triggers, the user receives a clear message
- the message does not expose sensitive enforcement internals
- normal reflective use is not blocked by overly aggressive thresholds under expected patterns

### US-035 Return Structured Reflection Responses

As a product system, I want AI reflection responses returned in a structured format so that the UI can render them predictably.

Acceptance criteria:

- assistant responses include a validated mode, safety state, and topic relevance field
- the backend does not rely on brittle string parsing to determine redirect or refusal behavior
- schema validation failures are handled safely rather than passing raw invalid output to the client

### US-036 Track Prompt And Model Versions

As an engineer, I want each AI response to record the prompt and model version so that regressions can be traced.

Acceptance criteria:

- the backend stores prompt version and model version with each assistant response or request audit record
- prompt changes can be correlated with behavior changes in logs or evaluations
- support and engineering tools can inspect version metadata when debugging reflection issues

## 6. Community

### US-040 Read Comments

As a subscriber, I want to read article comments so that I can see how other members are engaging.

Acceptance criteria:

- article comments are visible only to entitled users in the relevant discussion context
- comments are separated from private AI reflection history
- comment visibility respects language-specific stream boundaries

### US-041 Post Comment

As a subscriber, I want to post a comment on an article so that I can join the discussion.

Acceptance criteria:

- entitled subscribers can create a comment on an eligible article
- the comment is associated with the correct article and language-specific stream
- the comment becomes visible to other entitled members in that space

### US-042 Lose Commenting Access On Lapse

As a lapsed subscriber, I should stop being able to post new comments so that community access stays aligned with payment status.

Acceptance criteria:

- when entitlement becomes disabled, new comment creation is blocked
- previously posted comments remain visible unless moderated away
- account UI explains that posting requires an active subscription

## 7. Staff Authoring And Publishing

### US-060 Create Draft Article

As a staff author, I want to create a draft article so that I can prepare content before publishing.

Acceptance criteria:

- staff can create a draft with title, summary, body, stream assignment, language, and images
- draft content is not visible to members until published
- draft editing preserves revision state according to the CMS capability chosen

### US-061 Publish Article

As a staff editor, I want to publish an article so that subscribers receive new content.

Acceptance criteria:

- publish action moves an article from draft or scheduled state to published state
- the article becomes available in the correct stream feed
- notification targeting uses the article’s stream and language context

### US-062 Preview Article

As a staff author, I want to preview article content before publishing so that I can catch formatting problems.

Acceptance criteria:

- staff can preview title, body, and image presentation before publication
- preview access is restricted to authorized staff
- preview does not make the article visible in public or member feeds

## 8. Moderation And Operations

### US-070 Moderate Comment

As a moderator, I want to hide or remove a problematic comment so that community standards can be enforced.

Acceptance criteria:

- moderators can hide or remove a comment without publishing access
- moderation actions are auditable
- removed comments no longer appear to ordinary members

### US-071 Review Flags And Abuse Events

As an admin or moderator, I want to review AI abuse flags and rate-limit events so that I can respond to misuse patterns.

Acceptance criteria:

- admins can see flagged users and recent enforcement events
- the UI distinguishes AI enforcement from community moderation
- manual review actions are auditable

### US-072 Reconcile Entitlements

As a support operator, I want to inspect and re-evaluate a user’s entitlements so that I can resolve billing-access mismatches.

Acceptance criteria:

- support can view subscriptions, entitlement state, and recent provider events
- support can trigger a safe entitlement re-evaluation
- the result of the re-evaluation is logged

### US-073 Evaluate AI Prompt Changes

As an engineer or product operator, I want AI prompt and model changes checked against a fixed eval set so that regressions are caught before release.

Acceptance criteria:

- a stable eval set exists for article-grounded, off-topic, adversarial, and multilingual cases
- prompt or model changes are tested against that eval set before production rollout
- failed eval results are visible and block promotion by default unless explicitly overridden

## 9. Analytics

### US-080 Capture Core Funnel Events

As a product team member, I want launch analytics events recorded so that I can evaluate conversion and activation.

Acceptance criteria:

- the system records landing page viewed, checkout started, purchase completed, and entitlement activated events
- events are attributable by platform where appropriate
- event capture failures do not block the primary user flow

### US-081 Capture Engagement Events

As a product team member, I want engagement events recorded so that I can evaluate whether members use content, reflection, and community features.

Acceptance criteria:

- the system records first article opened, reflection session started, reflection resumed, and first comment posted
- events can be analyzed by stream and language-specific stream where allowed
- analytics capture respects privacy and compliance constraints

## 10. Definition Of Done For MVP Story Delivery

A story should be considered done only when:

- the acceptance criteria pass
- entitlement behavior is correct for active and inactive users where relevant
- analytics events exist for the primary success path where applicable
- staff or moderator permissions are enforced correctly where applicable
- error states are clear enough that support can diagnose the issue
