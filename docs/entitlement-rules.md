# Reflector Subscription And Entitlement Rules

Date: 2026-03-08
Status: Draft v0.1
Depends On: product-specification.md v0.2

## 1. Purpose

This document defines how Reflector converts commercial purchase events into product access decisions.

The goal is to keep entitlement behavior predictable for users, simple for operations, and flexible enough to support future packaging changes without changing the core access model.

For MVP, Reflector launches with:

- one all-access paid plan
- web purchases through a merchant of record such as Paddle
- iOS purchases through App Store subscriptions
- no Android purchase flow at launch
- no external paid-community integration in MVP

## 2. Principles

- product access is granted by entitlements, not directly by raw billing provider events
- billing providers are sources of subscription truth, but the Reflector entitlement service is the operational source of access truth inside the product
- the entitlement model must support future stream bundles or single-stream plans without redesign
- temporary billing uncertainty should fail soft for a short window where commercially reasonable
- access removal should be consistent across content, AI reflection, and internal community participation
- internal admin tools must show both subscription state and entitlement state so support can diagnose mismatches

## 3. Core Model

### 3.1 Billing Source

A billing source is the provider from which a paid subscription originates.

Supported at launch:

- web merchant of record
- App Store subscription

Deferred:

- Google Play billing

### 3.2 Subscription Record

A subscription record represents the commercial agreement as reported by a billing source.

Suggested fields:

- subscriptionId
- userId
- billingSource
- externalCustomerId
- externalSubscriptionId
- productCode
- planCode
- status
- currentPeriodStartAt
- currentPeriodEndAt
- willCancelAtPeriodEnd
- gracePeriodEndsAt
- refundedAt
- lastProviderEventAt
- lastProviderEventId

### 3.3 Entitlement Record

An entitlement record represents what the user can do in Reflector.

Suggested fields:

- entitlementId
- userId
- entitlementCode
- sourceSubscriptionId
- status
- effectiveFromAt
- effectiveUntilAt
- accessScope
- sourceOfTruthVersion
- lastEvaluatedAt

For MVP, the primary entitlement is:

- ALL_ACCESS_MEMBER

This entitlement grants access to:

- all launch streams included in the paid plan
- premium article feed and article detail
- private AI reflection
- internal article comments

### 3.4 Access Scope

Access scope is modeled separately from product packaging.

For MVP, one entitlement maps to all launch streams.

Later, the same model can support:

- single-stream plan
- multi-stream bundle
- all-access plan
- promotional or comped access
- temporary moderator or staff access policies

## 4. Canonical Subscription States

The entitlement service should normalize provider-specific states into a smaller set of internal states.

### 4.1 Internal Subscription States

- PENDING: purchase started or received, but not yet fully verified
- ACTIVE: paid and in good standing
- GRACE_PERIOD: payment issue or store grace condition, access may continue temporarily
- CANCELS_AT_PERIOD_END: active now, but renewal disabled
- EXPIRED: paid term ended and no grace period remains
- REFUNDED: payment reversed and access should be removed according to policy
- REVOKED: manually or systemically invalidated because of fraud, abuse, or operational correction

### 4.2 Internal Entitlement States

- ENABLED: access is granted
- SOFT_HOLD: temporary state used during short verification uncertainty
- DISABLED: access is removed

The product should check entitlement state, not raw subscription state, when deciding whether to allow a protected feature.

## 5. MVP Access Matrix

### 5.1 When ALL_ACCESS_MEMBER Is ENABLED

The user can:

- view premium streams in the launch catalog
- read premium articles
- start and resume private AI reflection threads
- post internal article comments
- receive content publication notifications if preferences allow

### 5.2 When ALL_ACCESS_MEMBER Is DISABLED

The user cannot:

- open premium article content
- start or resume AI reflection sessions
- post new internal comments
- receive premium-content member experiences that depend on active paid status

The user may still:

- sign in
- view public marketing pages
- manage account information
- see subscription status and restore options where applicable

### 5.3 Historical Data Behavior After Lapse

When entitlement becomes disabled:

- historical AI conversations remain stored according to retention policy but are not accessible in the product while inactive
- existing internal comments remain visible unless removed by moderation policy
- read-state and account metadata may remain stored for future reactivation

## 6. Purchase And Activation Flows

### 6.1 Web Purchase Flow

1. User completes checkout with the merchant of record.
2. Reflector receives provider confirmation by redirect, API callback, webhook, or combination.
3. Reflector verifies the provider event and links it to a user account.
4. Reflector creates or updates the subscription record.
5. Reflector evaluates entitlements and enables ALL_ACCESS_MEMBER.
6. Reflector records an entitlement activation audit event.
7. The product experience updates immediately or on the next authenticated refresh.

### 6.2 iOS Purchase Flow

1. User completes App Store purchase or restore.
2. The app sends the receipt or transaction information to Reflector.
3. Reflector verifies the transaction with Apple through the chosen validation workflow.
4. Reflector creates or updates the subscription record.
5. Reflector evaluates entitlements and enables ALL_ACCESS_MEMBER.
6. Reflector records the activation and returns the updated account state.

### 6.3 Restore Flow

Restore purchase must:

- reconnect the existing provider-backed subscription to the correct user account
- avoid creating duplicate subscriptions or duplicate entitlements
- reactivate ALL_ACCESS_MEMBER if the source subscription is valid
- preserve prior read-state, AI history retention state, and account metadata where allowed

## 7. Renewal, Cancellation, And Expiration Rules

### 7.1 Renewal

On successful renewal:

- the subscription period dates are extended
- ALL_ACCESS_MEMBER remains enabled
- no user-facing interruption occurs

### 7.2 Cancel At Period End

If a user cancels but the current period remains active:

- subscription state becomes CANCELS_AT_PERIOD_END
- entitlement remains ENABLED until the current period ends unless a refund or revoke event overrides it
- the account UI should show the end date clearly

### 7.3 Grace Period

If the billing source reports a grace state:

- subscription state becomes GRACE_PERIOD
- entitlement may remain ENABLED or enter SOFT_HOLD according to the provider-specific confidence level
- the product should prefer continued access for a short commercially reasonable window
- the account UI should indicate billing needs attention

### 7.4 Expiration

When the current paid period and any allowed grace window end:

- subscription state becomes EXPIRED
- ALL_ACCESS_MEMBER becomes DISABLED
- protected product features are blocked at the next entitlement refresh

## 8. Refund And Revocation Rules

### 8.1 Refund

When a valid refund event is received:

- the subscription state becomes REFUNDED
- ALL_ACCESS_MEMBER becomes DISABLED
- premium access is removed within the operational window
- the support team can view the refund reason if the provider exposes it

### 8.2 Revocation

Revocation is stronger than normal expiration and may be used for:

- fraud or chargeback handling
- confirmed provider invalidation
- manual operational correction

When revoked:

- subscription state becomes REVOKED
- ALL_ACCESS_MEMBER becomes DISABLED immediately unless legal or support review requires delay
- access restoration requires a new verified entitlement evaluation

## 9. Entitlement Evaluation Logic

Entitlements should be recomputed whenever one of the following occurs:

- purchase completion
- renewal event
- cancellation update
- grace-period update
- expiration event
- refund or revocation event
- restore purchase event
- admin correction
- periodic reconciliation job

Suggested evaluation pseudologic:

1. load the most recent valid subscription state from each provider-linked subscription
2. discard duplicate or stale provider events
3. determine whether any active or grace-valid subscription supports launch access
4. set ALL_ACCESS_MEMBER to ENABLED, SOFT_HOLD, or DISABLED
5. publish an entitlement-changed event if the result differs from the last state

## 10. Entitlement Mismatch Handling

Mismatch examples:

- provider says active, but entitlement is disabled
- provider says expired, but entitlement remains enabled beyond the allowed window
- app client has stale local access state

Required handling:

- show the current internal entitlement state in admin tools
- keep a reconciliation job that rechecks recent subscriptions and entitlement state
- log mismatch reasons and last attempted fix
- give support a manual re-evaluate action
- avoid irreversible data deletion during short-lived mismatch resolution

## 11. Future Packaging Compatibility

The launch entitlement model must support later packaging changes without schema redesign.

Future-compatible rules:

- keep planCode distinct from entitlementCode
- store stream access as a scope, not as hardcoded logic in application code
- support multiple simultaneous entitlements per user
- do not assume only one subscription provider per user forever
- keep entitlement checks centralized in one service or module

Example future entitlement codes:

- STREAM_CAREER
- STREAM_FITNESS
- BUNDLE_GROWTH
- ALL_ACCESS_MEMBER

If an external paid community is added later, access should still be derived from entitlements rather than being managed as a separate source of truth.

## 12. Admin And Support Requirements

Admin or support users should be able to:

- search a user by email or internal ID
- see all linked provider subscriptions
- see the current entitlement state and why it was computed
- re-run entitlement evaluation
- view recent provider events and reconciliation attempts
- issue a safe manual override with audit logging if policy allows

Manual overrides should be time-bounded and attributable.

## 13. Acceptance Criteria Summary

- the product uses entitlement state rather than raw provider state at access check time
- a valid web purchase enables ALL_ACCESS_MEMBER
- a valid iOS purchase enables ALL_ACCESS_MEMBER
- cancellation at period end does not remove access early
- expiration disables premium access consistently across content, AI, and comments
- restore purchase does not create duplicate entitlements
- refund removes premium access within the defined operational window
- the model can add stream-specific packaging later without breaking MVP logic
