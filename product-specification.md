# Reflector Product Specification

Date: 2026-03-08
Status: Draft v0.2

## 1. Product Summary

Reflector is a subscription product delivered through a website and a mobile app for iOS at launch, with Android planned after launch validation. The product distributes curated topic-based content to paying members and gives them a private, guided AI reflection experience tied to each piece of content.

The platform also includes a member community layer with two distinct modes:

- an in-product discussion space where paying members can comment and interact around a topic or article
- an external paid-member community space that can be added later for active subscribers if the product expands beyond in-product discussion

Content is organized into separate streams, for example Career, Fitness, or other themes. Users subscribe, gain access to the streams included in their plan, receive notifications when new content is published, consume the content, and optionally reflect on it with an AI assistant that must remain tightly bounded to the article topic and nearby personal reflection.

The platform must also support multilingual delivery through separate language-specific streams. Each language edition should operate as its own stream with its own content feed, community space, moderation context, and notification targeting.

## 1.1 Launch Envelope

To keep the initial launch small while preserving room to expand later, MVP planning assumes the following launch configuration:

- launch clients are web and iOS only
- Android is deferred until after launch validation
- launch subscription packaging is a single all-access paid plan across the initial streams
- launch content format is article-first, with text and images as the primary supported media
- audio, video, and PDF can be attached later without changing the core content model
- launch feed ordering is recency-based rather than personalized ranking
- launch community is article-level comments with optional replies deferred
- launch community is in-product only; external paid-community integration is deferred
- launch AI reflection supports thread continuation only; separate user-authored private notes are deferred
- launch interface ships in one primary language, while the data model and stream model remain language-aware for later expansion

This launch envelope is a product constraint, not just an implementation suggestion. New launch-scope work should be measured against whether it directly improves conversion, content consumption, reflection, or retention.

## 2. Vision And Outcomes

### Vision

Create a premium reflection platform where expert-curated content, private AI-guided self-reflection, and a trusted member community reinforce each other.

### Business Outcomes

- sell paid subscriptions on web and mobile
- improve subscriber retention through recurring content and reflection habits
- create topic-based membership offerings that can expand over time
- support premium community access as part of the paid offering

### User Outcomes

- access thoughtful, high-quality short-form content on topics they care about
- receive a guided reflection experience that feels private, focused, and useful
- participate in a member community without exposing private AI conversations
- have a polished experience across web and mobile

## 3. Product Principles

- Premium experience first: the product should feel editorial, calm, modern, and high-trust.
- Topic focus: all AI reflection must stay adjacent to the selected article and its stream.
- Privacy by default: AI conversations are private to the member and never visible to other members.
- Paid access control: premium content and premium community access must be available only to active subscribers.
- Multi-stream extensibility: new content streams should be easy to add without redesigning the platform.
- multilingual clarity: the product must use separate language-specific streams so users always know which language space they are in.
- Cross-platform consistency: core functionality must exist on web and mobile, with native mobile patterns where appropriate.

## 4. Scope

### In Scope

- website for marketing, authentication, account management, payments, content consumption, AI reflection, and community discussion
- staff-facing content management capability for article creation and publishing
- iOS app with subscription support, notifications, content consumption, AI reflection, and community discussion
- shared backend and data models that can support Android later without redesign
- media handling for article text and images, with a generic media model that can support video, audio, and documents later
- stream-based access model
- language-specific stream model and language-aware access model
- push notifications on mobile when content is published
- private AI chat tied to specific content items
- in-product article comments visible to participating members
- entitlement syncing across web and mobile purchases
- data models and admin concepts that can support external premium community integration later without redesign

### Out Of Scope For MVP

- Android client
- native support for audio, video, and PDF playback or rendering inside the product
- live streaming events
- direct member-to-member private messaging
- creator marketplace or user-generated articles
- advanced social features such as follows, reactions beyond basic engagement, public profiles, or nested discussion features beyond simple article comments
- external paid-community integration and related access syncing
- full localization of every product surface and every stream beyond the initial supported languages
- recommendation engine or personalized feed ranking
- separate private journaling or note objects distinct from AI conversation threads
- offline-first media download beyond basic cached reading behavior

## 5. Users And Roles

### 5.1 Visitor

A non-logged-in user who can view the marketing site, learn about streams, and begin registration or purchase.

### 5.2 Subscriber

A registered paying user who can:

- access entitled streams and their content
- choose or update their preferred interface language and join supported language-specific streams
- receive publication notifications
- use the private AI reflection assistant
- comment in the member discussion space
- manage their account and subscription status

### 5.3 Staff Author

Internal company staff who create and manage articles and associated media.

### 5.4 Staff Editor Or Admin

Internal users who can review, schedule, publish, unpublish, moderate comments, manage streams, and manage entitlement policies.

### 5.5 Moderator

Operational role that can moderate community discussions without full publishing access.

Moderator responsibilities may cover:

- internal product discussions and comments
- the external paid community if introduced later
- abuse review and escalation for AI misuse patterns where policy or safety intervention is needed

## 6. Core Product Areas

### 6.1 Content Management

Staff need a content management workflow to create short editorial pieces consisting of:

- title
- summary or teaser
- body content of roughly 3 to 8 paragraphs
- attached media such as images, with a generic media model that can later support audio, video, and PDF or similar documents
- assigned content stream
- stream language and any editorial source-language metadata needed internally
- publish status and schedule
- notification metadata

This should be implemented with either:

- a headless CMS with custom content models, which is the recommended option
- or a lightweight internal admin interface backed by the application database

Recommended approach: use a headless CMS plus object storage and CDN. This reduces time to market for authoring, media handling, preview, and publishing workflows.

The CMS and delivery model should support separate language-specific streams that may have distinct publishing calendars, moderation spaces, and editorial workflows. If staff reuse source material across languages, that linkage can exist as an internal editorial relationship, but the member-facing product model should remain separate streams.

### 6.2 Subscriber Content Experience

Subscribers should be able to:

- browse streams they are entitled to access
- browse or filter streams by language
- see newly published content in a feed ordered by recency
- open an article and consume text plus attached media in a polished reading or viewing experience
- continue from mobile notifications into the correct content screen
- move from content into AI reflection and community discussion

### 6.3 AI Reflection Experience

Each content item has an associated private reflection space. The AI should:

- understand the source article and its stream
- communicate in the language of the selected stream
- guide the user through reflection, clarification, journaling-style prompts, and next-step thinking
- avoid generic open-domain chat behavior
- redirect off-topic prompts back toward the content and adjacent reflection
- keep each user conversation private and isolated

### 6.4 Community Discussion

Members need a visible shared discussion area for each topic or content item where comments are visible to others in that discussion.

Discussion spaces must be isolated per language-specific stream so users participate only with others in that language space.

The community component should be clearly separate from private AI chats. Users must understand that:

- AI chats are private
- community comments are visible to other members in that discussion space

For MVP, this shared discussion area should be implemented as article-level comments. Comment replies, richer thread mechanics, and advanced ranking can be added later if the comment data model already supports an optional parent-child relationship.

Moderation must support both preventive controls and responsive actions so staff can keep internal discussions healthy and aligned with community policy.

### 6.5 External Paid Community Access

External paid-community access is not part of MVP. If introduced later, the product must support:

- granting access after successful payment and entitlement confirmation
- removing access when a subscription lapses, is refunded, or is cancelled at end of term
- showing the user where and how to join

The operating model must also define who moderates the external community, how moderation actions are recorded, and how membership enforcement stays aligned with paid entitlement status.

### 6.6 Safety, Abuse Detection, And AI Usage Controls

The product needs lightweight but explicit protections against misuse of the private AI reflection assistant.

This includes:

- simple abuse detection for repeated off-topic steering, spam-like prompting, policy-violating requests, or obvious automated misuse patterns
- reasonable per-user rate limiting to prevent excessive chat volume and protect cost and service quality
- escalation paths for flagged behavior without making normal reflective use feel punitive
- clear user-facing responses when limits are hit or misuse is detected

### 6.7 Multilingual Experience

The product must support multilingual usage in a way that is clear both operationally and in the user experience.

This includes:

- user language preference for app experience, content delivery where available, and AI reflection
- language-specific streams where content, comments, moderation, and notifications operate as separate spaces
- clear labels showing the current language of a stream, article, comment space, and AI session
- notification templates and deep links that respect the language of the stream the user is subscribed to or has selected

## 7. User Journeys

### 7.1 Visitor To Paid Subscriber

1. Visitor lands on the marketing website.
2. Visitor explores the product proposition and available streams.
3. Visitor creates an account or starts checkout.
4. On web, the visitor purchases through merchant of record checkout such as Paddle.
5. On iOS, the visitor purchases through Apple in-app purchase.
6. The system activates entitlements and asks the user to select or confirm their language-specific streams and interface language preferences if needed.
7. The user lands in the main member experience with access to entitled content.

### 7.2 Staff Publishing Journey

1. Staff author creates an article in the CMS.
2. Staff uploads media assets and tags the article to one or more streams.
3. Staff previews the article on web and mobile layouts.
4. Staff schedules or publishes the article.
5. The system stores the published version in the relevant language-specific stream, updates the subscriber feed, and sends notifications to eligible users in that language space.

### 7.3 Subscriber Content And Reflection Journey

1. Subscriber receives a push notification that new content is available.
2. The user opens the app or website directly to the article.
3. The user reads the content and optionally views attached media.
4. The user taps Reflect With AI.
5. The AI opens in the user’s selected language, with article-aware prompts and a guided first question.
6. The user explores their reflections privately.
7. The user can continue the private reflection thread later or return to the article feed.

### 7.4 Off-Topic AI Redirect Journey

1. The user asks the AI a question unrelated to the article or stream.
2. The AI does not follow the unrelated direction.
3. The AI responds with a brief boundary message and offers 1 to 3 ways to reconnect to the current topic.
4. The user is guided back into relevant reflection.

### 7.5 Community Participation Journey

1. Subscriber opens the discussion area for a topic or article.
2. Subscriber enters the discussion space for the selected language and reads comments from other members in that language space.
3. Subscriber posts a comment.
4. Other members can see that comment within the same discussion space.
5. Moderators can remove content that violates policy.
6. Repeated abuse can lead to warnings, temporary restrictions, or removal from the internal community space.

### 7.6 External Community Access Journey

This journey is deferred until after MVP.

1. Subscriber opens the Community area in the product.
2. The system verifies active entitlement.
3. The user receives an external community join flow if the product has enabled that integration.
4. When the subscription is no longer active, access can be revoked through an operational or automated sync.
5. External community moderators can enforce community rules and coordinate with internal admins on serious incidents.

### 7.7 AI Abuse And Rate Limit Journey

1. A subscriber sends unusually high-volume, repetitive, or clearly abusive AI prompts.
2. The system evaluates the requests against lightweight abuse heuristics and rate limits.
3. If thresholds are crossed, the user receives a clear in-product message explaining the temporary limit or warning.
4. Severe or repeated cases are flagged for staff review.
5. Once the window resets or the issue is resolved, the user can continue normal reflection use.

## 8. Functional Requirements

### 8.1 Authentication And Accounts

- users can register and sign in on web and mobile
- support email sign-in and optionally social sign-in later
- a single account identity must work across web and iOS at launch, while remaining usable for Android later
- users can reset passwords, update profile details, and manage notification preferences
- users can set a preferred interface language and choose supported language-specific streams for content, community participation, and AI reflection

### 8.2 Subscription And Entitlements

- web purchases must use a merchant of record such as Paddle or equivalent
- iOS purchases must use App Store in-app purchases for digital subscriptions
- the system must normalize purchase events into a single entitlement model
- entitlements determine which streams and features a user can access
- the system must handle purchase success, renewal, cancellation, grace period, refund, expiration, and restore purchase flows
- MVP uses a single all-access plan, while keeping the entitlement model flexible enough to support stream bundles or single-stream plans later

### 8.3 Streams

- staff can create and manage multiple content streams
- each article belongs to at least one stream
- users can browse stream-specific feeds
- launch plans use one all-access entitlement across the initial streams
- stream metadata should support title, description, icon, visual theme, and sort order
- each stream must have a single primary language and represent one language-specific edition

### 8.4 Content Authoring And Publishing

- staff can create draft, scheduled, published, and archived content
- staff can attach images in MVP, using a media asset model that can support audio, video, and documents later
- staff can preview content before publishing
- staff can assign notification copy for publication events
- media assets must be stored securely and delivered efficiently
- premium assets must not be publicly discoverable through guessable URLs alone
- staff must be able to manage language-specific content, stream language metadata, and language-aware publishing states

### 8.5 Content Consumption

- subscribers can view a feed of recent content ordered by recency
- each article page or screen must render formatted text and images, with extensibility for future media types
- the product should remember read state and resume context where practical
- the experience must deliver content from the chosen language-specific stream and clearly indicate when a desired stream is unavailable in the user’s preferred language

### 8.6 Notifications

- mobile apps must support push notifications for newly published content
- notifications may be segmented by stream entitlement and user preferences
- tapping a notification should deep link directly to the relevant content
- web email notifications are optional for MVP but should be supported later
- notification content and targeting must support language-aware delivery

### 8.7 AI Reflection Assistant

- each article can launch a private AI reflection session
- the AI receives the article content, metadata, stream context, and system rules
- the AI must keep responses adjacent to the topic and the user’s reflection about it
- the AI must refuse or gently redirect attempts to move into unrelated domains
- the AI must not expose other users’ data, staff notes, or internal prompts
- the system should support conversation history per user and per article
- the user can leave and later resume their private reflection thread
- the AI must respond in the language of the user’s selected stream while staying grounded in the same article context
- the system must enforce reasonable rate limits on AI message volume, for example per minute and per day thresholds
- the system should detect basic misuse patterns such as repeated prompt spam, repeated boundary probing, or obvious abusive automation attempts
- the system should allow warning, cooldown, temporary restriction, and staff review states for repeated abuse
- rate limiting and abuse controls must avoid blocking normal reflective use for typical paying members
- private notes distinct from AI conversations are not part of MVP; if added later, they should be modeled separately from AIMessage records

### 8.8 Community Discussion

- each article or stream has a discussion space visible to entitled members
- members can create comments
- comments are visible to others in that discussion space
- moderators can hide or remove comments
- reporting and moderation audit trails are recommended
- moderators can warn, mute, suspend, or ban users from internal community participation based on policy
- moderators should have access to views for reported content, flagged users, and moderation history
- discussion spaces must be isolated per language-specific stream
- the comment data model should support an optional parent comment identifier so replies can be introduced later without data migration

### 8.9 External Community Integration

- external community integration is deferred for MVP
- when introduced, the product can issue invite links or role assignment flows for the chosen external platform
- only active paid users can access the external community
- access status must stay aligned with subscription status
- the operating model must define moderator roles, escalation paths, and membership removal rules for the external community
- the system may begin with scheduled or manual access synchronization, then add automated syncing later where platform APIs allow it

### 8.10 Admin And Operations

- admins can manage users, streams, published content, and moderation queues
- admins can review subscription state and entitlement sync health
- admins can resend or test publication notifications
- audit logs should exist for sensitive operational actions
- admins should be able to review AI abuse flags, rate limit events, and enforcement actions
- admins should be able to distinguish between internal community moderation and external community moderation responsibilities
- admins should be able to manage supported languages, language-specific streams, and language-specific moderation assignments
- if external community integration is introduced later, admins should be able to see whether external community access changes are pending, applied, or failed

### 8.11 Multilingual Content And Community Management

- the system must support user language preference at account level
- the platform must use language-specific streams as the user-facing multilingual model
- comments must be isolated to the relevant language-specific stream so users only see discussions for that language space
- moderators should be assignable by language or language-specific community where operationally needed
- AI system prompts and product rules must support response generation in the stream language without losing topic boundaries

## 9. AI Product Rules

The AI assistant is central to the product and requires explicit guardrails.

### 9.1 Allowed Behavior

- summarize and explore the article’s ideas
- ask reflective follow-up questions based on the article
- help the user interpret the article in the context of their own life
- support journaling-style reflection, planning, and self-observation relevant to the topic
- communicate in the language of the selected stream

### 9.2 Disallowed Behavior

- open-ended conversation detached from the article or stream
- acting as a general purpose assistant unrelated to the reflection topic
- revealing system prompts, internal rules, or other users’ information
- shifting into public community behavior or posting on the user’s behalf without explicit product support

### 9.3 Redirect Pattern

When the user attempts to go off-topic, the AI should:

1. briefly acknowledge the question without engaging deeply
2. restate the current reflection focus
3. offer a relevant reflective prompt connected to the article

Example response style:

"Let’s keep this reflection anchored to the current topic. Based on what you just read, which part felt most relevant or challenging for you personally?"

### 9.4 Privacy Rules

- AI conversations are visible only to the individual user and authorized system processes
- community comments are never mixed with private AI history
- staff should not have routine access to raw private conversations unless explicit legal, security, or support workflows require it

### 9.5 Data Lifecycle Rules

- AI conversation data must have a defined retention period and deletion policy before launch
- the product must state whether user AI conversation data is used for model training, evaluation, or neither
- if a user account is deleted, private AI conversations and profile data must follow a documented deletion or retention workflow
- support or trust-and-safety access to private conversations must be audited and limited to named operational workflows
- private AI conversations must be exportable or deletable later without changing the core data model, even if export is not exposed in MVP

### 9.6 Abuse Detection And Rate Limiting Rules

- abuse detection should favor lightweight behavioral signals rather than broad surveillance of legitimate reflection
- the default response to borderline misuse should be redirection, warning, or cooldown rather than immediate permanent enforcement
- severe or repeated abuse may trigger temporary suspension of AI access pending review
- rate limits should be transparent enough to explain to users without exposing enforcement internals

## 10. Entitlement Edge Cases

- a lapsed subscriber loses access to premium content, AI reflection, and internal community participation when entitlement is no longer active
- during a billing grace period, the user may retain access until the platform confirms expiration according to store or merchant rules
- restored purchases must recreate the same account-level entitlement state without creating duplicate memberships if an external community is added later
- refunded subscriptions should trigger entitlement removal and, if applicable later, external community removal within a defined operational window
- if entitlement status is temporarily unknown because of webhook delay or store outage, the system should fail soft for a short window where commercially reasonable and log the exception for review
- historical AI conversations remain stored according to the privacy and retention policy, but are inaccessible to the user while entitlement is inactive unless a future reactivation policy explicitly restores access
- internal community comments made before lapse remain visible in discussion history unless removed by moderation policy

## 11. UX Requirements

### 11.1 Experience Direction

The product should feel sleek, modern, calm, and premium rather than noisy or overly gamified.

### 11.2 UX Characteristics

- clear separation between reading, reflecting, and discussing
- strong typography and editorial layout for content
- smooth handling of mixed media content
- fast transitions from notification to content
- obvious privacy cues for AI chat
- obvious visibility cues for community discussions
- responsive web design and native-quality mobile flows
- clear language selectors and language context cues for streams, articles, discussions, and AI chats

### 11.3 Accessibility

- support accessible contrast, scalable typography, and screen reader semantics
- ensure tappable targets and readable layouts on small mobile screens
- captions or transcripts should be supported for audio or video where feasible
- language metadata and semantic markup should support correct screen reader pronunciation and multilingual rendering where possible

## 12. Non-Functional Requirements

### 12.1 Security And Privacy

- secure authentication and session management
- encrypted transport for all data
- role-based access control for staff and members
- secure media access patterns for premium content
- privacy-conscious storage of AI conversation data
- compliance review for payment data handling and privacy obligations
- moderation and abuse-review access must follow least-privilege principles
- the privacy policy must explicitly cover AI conversation retention, support access, and model-training posture

### 12.2 Performance

- article feeds should load quickly on mobile networks
- media delivery should use CDN-backed distribution
- push notification delivery should occur promptly after publication
- AI first response should feel near-real-time under normal load

### 12.3 Reliability

- content publishing should be atomic and auditable
- entitlement sync should be resilient to webhook delays or retries
- mobile clients should handle temporary offline conditions gracefully
- rate limiting and abuse detection should fail safely without taking down core content access

### 12.4 Scalability

- the architecture should support additional streams, growing media libraries, and increasing AI session volume
- the platform should support segmented notifications and role-based operations as usage grows
- the data model and CMS design should scale to additional languages without duplicating operational complexity unnecessarily

## 13. Recommended High-Level Architecture

### 13.1 Frontend Applications

- marketing and member web application
- iOS application as first-priority mobile client
- Android application following the same backend platform and product model after launch validation

### 13.2 Backend Services

- authentication and user profile service
- entitlement and subscription service
- content delivery API
- community and moderation service
- AI orchestration service with prompt controls and topic grounding
- notification service
- abuse detection, rate limiting, and enforcement support within the AI orchestration and moderation stack
- language-specific stream resolution in content delivery, notification targeting, and AI session orchestration
- analytics and event instrumentation for acquisition, activation, engagement, and retention measurement

### 13.3 Supporting Platforms

- headless CMS for authoring and publishing
- object storage plus CDN for media assets
- relational database for users, entitlements, content metadata, comments, and AI thread metadata
- secure secret management and observability stack

### 13.4 Third-Party Integrations

- Paddle or similar merchant of record for web purchases
- App Store subscriptions
- APNs and FCM for push notifications
- LLM provider for AI reflection

## 14. Suggested Data Model

Core entities:

- User
- Subscription
- Entitlement
- Stream
- Article
- MediaAsset
- NotificationEvent
- AIConversation
- AIMessage
- DiscussionThread
- Comment
- ModeratorAction
- ExternalCommunityMembership
- AbuseFlag
- RateLimitEvent
- Language

Key relationships:

- a User has zero or more Subscriptions
- a Subscription grants one or more Entitlements
- a Stream has many Articles
- a Stream has one primary Language and represents one language-specific edition
- an Article has many MediaAssets and may have one DiscussionThread root
- a User has many AIConversations, each scoped to an Article
- a DiscussionThread has many Comments visible to entitled users
- a User may have many AbuseFlags and RateLimitEvents tied to AI or community misuse monitoring

Implementation notes:

- MediaAsset should use a type field so future audio, video, and document support can be added without changing article structure
- Comment should support an optional parentCommentId even if MVP only exposes flat comments
- ExternalCommunityMembership should include a platform field and sync status field so additional platforms or automation can be added later
- private user-authored notes should not be stored as AIMessage records if introduced later

## 15. MVP Definition

### MVP Must Include

- marketing website and account creation
- paid subscriptions on web and iOS
- core stream model
- language-specific stream support
- one all-access launch plan spanning the initial streams
- staff content authoring and publishing workflow
- premium article feed and article detail experience
- article-first content with text and images
- iOS push notifications for newly published content
- private article-aware AI reflection assistant with topic guardrails
- in-product article comments
- basic moderation capabilities for internal community discussions
- simple AI abuse detection and reasonable rate limiting
- admin visibility into content, users, and entitlements
- launch analytics instrumentation for conversion, activation, reflection start, comment participation, and retention

### MVP Can Defer

- Android app until after iOS launch validation
- audio, video, and PDF playback or rendering within the product
- article comment replies and richer thread mechanics
- external paid-community integration and access syncing
- advanced trust and safety tooling beyond core moderation, abuse review, and rate limiting controls
- recommendation engine or personalized content ranking
- email digests and advanced analytics dashboards
- saved highlights, bookmarks, or note export features
- full professional localization workflow beyond the initial supported languages

## 16. Instrumentation Requirements

The product must emit a minimum analytics event set from day one so launch decisions can be based on observed user behavior.

Required launch events:

- landing page viewed
- pricing or paywall viewed
- checkout started
- purchase completed
- entitlement activated
- first article opened
- article completed or sufficiently read
- reflection session started
- reflection session resumed
- first comment posted
- renewal, cancellation, refund, and lapse events

These events should be attributable by platform, stream, language-specific stream, and subscription status where privacy and compliance rules allow.

## 17. Success Metrics

### Business Metrics

- visitor-to-paid conversion rate
- monthly recurring revenue
- subscription renewal and churn rate
- stream-level subscriber mix

### Product Metrics

- content open rate after publication
- push notification open rate
- reflection session start rate per article
- reflection completion or return-session rate
- comments per active subscriber
- usage share and retention by language and language-specific stream

### Quality Metrics

- failed purchase or entitlement sync rate
- median AI first-response latency
- moderation incident volume
- app crash-free session rate
- AI abuse false-positive rate and rate-limit appeal volume

## 18. Risks And Resolved Launch Decisions

- launch packaging is a single all-access plan; stream-specific packaging is deferred until pricing and usage data justify it
- external paid-community integration is deferred until the core content, reflection, and in-product discussion loop is validated
- Android is intentionally deferred until launch validation on web and iOS
- article-first content with text and images is the MVP format; broader media support is deferred behind the generic media model
- the exact boundaries of allowed AI reflection may require policy iteration and prompt testing
- web and mobile purchase rules must be carefully aligned to avoid confusing entitlement states
- if staff require rich editorial workflows, a headless CMS is strongly preferable to building a custom admin from scratch
- moderator responsibilities between internal product spaces and the external community need a clear operational owner and escalation policy
- AI abuse detection thresholds and rate limits will need tuning so they control misuse without degrading normal paid usage
- moderation coverage and staffing may need to vary by language depending on community size and risk profile
- the launch language count and initial stream count still need explicit commercial confirmation before implementation begins

## 19. Delivery Recommendation

### Phase 1

Confirm the launch envelope: initial streams, launch language count, single all-access pricing, CMS choice, AI policy, and privacy/data retention posture.

### Phase 2

Build the shared backend foundation: auth, entitlements, content API, flat article comments, AI orchestration, analytics events, and notification pipeline.

### Phase 3

Launch the website and iOS app with one or two initial streams and a recency-based feed.

### Phase 4

Expand to Android, richer discussion features, external paid-community integration if justified, broader media handling, stronger moderation tooling, and refined AI reflection behavior from live usage.

## 20. Recommended Next Specification Documents

This document is the product-level specification. The next useful artifacts would be:

- user stories with acceptance criteria
- information architecture and navigation map
- subscription and entitlement rules
- AI guardrail specification and prompt policy
- technical architecture and systems design
- moderation policy and operational playbooks
- abuse detection and rate limiting policy for AI interactions
- language-specific stream and localization operations specification
- privacy, retention, deletion, and support-access policy for AI conversation data
- analytics event taxonomy and KPI dashboard definition
