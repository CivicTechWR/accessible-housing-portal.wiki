# Saved Search Alerts: Technical Requirements
## Document Status
- Status: Proposed
- Scope: Saved searches, Postgres reverse matching, custom-field review, and alert delivery
- Primary datastore: Postgres
- Search engine for MVP: Existing Postgres listing search
## 1. Purpose
Users need to save listing criteria and optionally receive alerts when a newly published listing
matches those criteria. The initial implementation will use Postgres and application-level matching.
It will not require OpenSearch.
This document defines the required data model, API boundaries, matching semantics, custom-field
review system, notification workflow, security controls, testing, and rollout plan.
## 2. Goals
- Allow an authenticated user to create, read, update, and delete their own saved searches.
- Allow a user to enable or pause alerts for a saved search.
- Match newly published listings and match-relevant updates to already-published listings against
  eligible saved searches.
- Prevent duplicate matches and duplicate notifications.
- Support built-in listing filters and supported admin-configured custom fields.
- Detect when custom-field changes make a saved search invalid.
- Explain invalid filters to the user and pause affected alerts until corrected.
- Keep matching logic isolated so another implementation, such as OpenSearch percolator, can replace
  it later without changing the product API.
## 3. Non-Goals
- OpenSearch integration or OpenSearch percolator.
- Replacing the existing listing search implementation.
- Relevance ranking, stemming, synonyms, or typo tolerance.
- Alerting on draft or archived listings.
- SMS or push notifications.
- Daily or weekly digest scheduling in the initial release.
### 3.1 Non-Goal Rationale
| Non-goal                                                 | Reason                                                                                                                                                | Related area                                                                                                                                         |
| -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| OpenSearch integration or OpenSearch percolator          | The expected initial volume does not justify a second datastore, and the product API can be kept independent of the matching implementation.          | [Postgres for the Initial Implementation](#61-postgres-for-the-initial-implementation), [OpenSearch Reconsideration](#214-opensearch-reconsideration) |
| Replacing the existing listing search implementation     | Saved searches should match the existing user-facing listing-search behavior instead of introducing a parallel search experience in the first pass.   | [Canonical Filter Contract](#8-canonical-filter-contract), [Matching Semantics](#9-matching-semantics)                                               |
| Relevance ranking, stemming, synonyms, or typo tolerance | The MVP is deterministic alert matching, not search-quality expansion. These features would change match expectations and are better evaluated later. | [Matching Semantics](#9-matching-semantics), [OpenSearch Reconsideration](#214-opensearch-reconsideration)                                           |
| Alerting on draft or archived listings                   | Alerts should only notify users about public, actionable listings. Draft and archived listings are not eligible for new matches.                      | [Reverse Matching](#72-reverse-matching), [Consistency and Failure Handling](#14-consistency-and-failure-handling)                                   |
| SMS or push notifications                                | The first release uses the existing email provider and in-app match visibility. Additional channels require separate consent, templates, and retries. | [Current System Context](#5-current-system-context), [Notification Delivery](#74-notification-delivery)                                              |
| Daily or weekly digest scheduling in the initial release | The first release creates durable per-listing matches and sends alert emails from the queue. Digest batching can be layered on later if needed.       | [Separate Matching from Delivery](#64-separate-matching-from-delivery), [Remaining Deployment Decisions](#22-remaining-deployment-decisions)         |
## 4. Terminology
- **Saved search:** A user-owned, normalized snapshot of listing filters.
- **Alert:** A saved search for which the user has enabled notification matching.
- **Reverse matching:** Evaluating one new or updated listing against existing saved searches.
- **Match:** A durable association between a saved search and a listing that satisfied it.
- **Review issue:** A structured explanation that a saved filter is no longer valid.
- **Effective state:** The state presented to clients, derived from `alertsEnabled` and
  `reviewIssues`.
## 5. Current System Context
The repository already contains:
- a `saved_searches` table with `id`, `user_id`, `name`, `filters`, and timestamps
- a `SavedSearchFilters` TypeScript type
- URL and API listing-query validation in `shared/schemas/listings.ts`
- listing search behavior in `lib/listings/`
- admin-configured custom-field definitions and listing values stored as JSONB
- authenticated users and user ownership through NextAuth and `lib/auth/session.ts`
- an email provider integration through Resend
The existing saved-search schema is a starting point. It does not currently represent alert
preference, review issues, durable matches, or notification state.
## 6. Architectural Decisions
### 6.1 Postgres for the Initial Implementation
Postgres will remain the system of record for listings and saved searches. Reverse matching will be
implemented in server-side TypeScript with Postgres repositories.
The expected initial data volume does not justify operating a second datastore. This decision should
be revisited if matching latency, saved-search volume, or full-text requirements outgrow this design.
### 6.2 Isolated Matcher Boundary
Matching rules must be implemented as a pure domain function with no database or network access:
```ts
matchesSavedSearch(listing, filters, customFieldDefinitions): MatchEvaluation
```
The publication workflow will call a separate orchestration service:
```ts
matchPublishedListingToSavedSearches(listingId): Promise<MatchRunResult>
```
