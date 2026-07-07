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

Clients, publication code, and notification code must not depend on the matcher implementation.

### 6.3 Derived Effective State

Do not persist both `alertsEnabled` and an independently mutable `status`; those values could
contradict each other. Persist the user preference and review issues, then derive state:

| Condition                                    | Effective state |
| -------------------------------------------- | --------------- |
| `reviewIssues.length > 0`                    | `needs_review`  |
| no review issues and `alertsEnabled = true`  | `active`        |
| no review issues and `alertsEnabled = false` | `paused`        |

Correcting a saved search clears its review issues. Its alert preference remains unchanged, so an
alert that was enabled before review resumes after successful correction.

### 6.4 Separate Matching from Delivery

Reverse matching creates durable match rows. Those rows are also the Postgres-backed job queue for
notification delivery. A separate notification process claims eligible rows, delivers email, and
records the result. Publication must never send email directly.

### 6.5 User-Owned Saved Searches

Each saved search is a user-owned object. The row stores the user's name, alert preference, review
state, filters, and match history. The primary identity is the UUID; saved-search names do not need a
uniqueness constraint.

Two users with identical criteria should still have two `saved_searches` rows in the initial
implementation. This keeps ownership, edit, delete, review, and notification behavior simple. A
future optimization may compute a canonical filter hash to batch evaluation for identical criteria,
or introduce separate `saved_search_definitions` and `saved_search_subscriptions` tables if measured
volume warrants it.

### 6.6 DDIA Framing: Source Data and Derived Data

Following the terminology from *Designing Data-Intensive Applications*, the MVP should keep a clear
boundary between source-of-truth records and derived data.

Listings, properties, users, custom-field definitions, saved-search filters, and alert preferences
are source-of-truth data. Alert matches are derived data: they are a materialized result of evaluating
saved-search criteria against listing state. Review issues are also derived from saved-search filters
and current custom-field definitions, but they are persisted so the product can explain invalid
filters and gate matching without recalculating every time.

Persisted derived data must be idempotently rebuildable. Reprocessing a listing, rerunning a
custom-field audit, or replaying future outbox events must converge on the same match and review
state rather than appending duplicates.

## 7. Functional Requirements

### 7.1 Saved Search Management

- An authenticated user can save the current supported listing filters with a name.
- A user can list, retrieve, rename, update, and delete their own saved searches.
- A user cannot read or modify another user's saved searches.
- A user can enable or disable alerts independently for each saved search.
- Applying a saved search restores supported filters to the listing-search UI and URL.
- Pagination, result limit, display mode, and sort order are not alert criteria and must not be
  stored in normalized filters.
- Saved filters must be validated and normalized on every create or update.
- Empty values and unsupported filter keys must be rejected or removed according to the shared schema;
  they must not be persisted as arbitrary JSON.
- Saved-search names do not need to be unique. The UUID is the durable identifier.

### 7.2 Reverse Matching

- Reverse matching runs when a listing transitions from a non-published state to `published`.
- Reverse matching also runs when an already-published listing changes any field that can affect
  matching.
- Only saved searches with alerts enabled and no review issues are eligible.
- Only the final committed version of a published listing is evaluated.
- One match row is created for every eligible saved search satisfied by the listing.
- Reprocessing the same listing is idempotent and does not create duplicate matches.
- Draft and archived listings never generate new matches.
- When a published listing is archived, pending or failed notification rows for that listing may be
  canceled. Sent matches remain historical records and are not retracted.
- When a published listing update causes a previously pending or failed match to no longer satisfy a
  saved search, that notification row should be canceled. If the same listing later satisfies the
  search again before notification, the row can be reactivated to pending through the same idempotent
  upsert path.
- One malformed saved search must not prevent other searches from being evaluated.
- A malformed saved search discovered during matching is marked for review and excluded from
  matching.

### 7.3 Custom-Field Review

- Only public and filterable custom fields can be saved as alert criteria.
- Saved criteria reference stable custom-field keys and stable option values, never display labels.
- Relevant custom-field changes trigger an audit of saved searches that reference the changed key.
- Invalid saved searches receive one or more structured review issues.
- A search with review issues remains visible and editable but cannot generate matches.
- Updating a saved search revalidates all filters against current definitions.
- A valid update clears all resolved review issues.
- Renaming a field label or option label does not trigger review when stable keys and values are
  unchanged.

### 7.4 Notification Delivery

- Newly created matches are visible in-app and start in a pending email notification state.
- A worker or scheduled command processes pending matches outside the publication request.
- Successful email delivery records the delivery time and is never resent automatically.
- Failed delivery records a safe error summary and remains retryable until the maximum attempt count
  is reached.
- Concurrent workers cannot successfully deliver the same match twice.
- Deleting a saved search deletes its matches and prevents future notifications.
- Notification content includes the saved-search name and matched listing, but does not expose private
  listing or user data.

## 8. Canonical Filter Contract

Saved filters must use a versioned, normalized shape rather than preserving raw URL parameters.
Currency is stored in cents and dates use `YYYY-MM-DD`.

```ts
type SavedSearchFiltersV1 = {
  version: 1;
  query?: string;
  minPriceCents?: number;
  maxPriceCents?: number;
  bedrooms?: { value: number; operator: "eq" | "gte" };
  bathrooms?: { value: number; operator: "eq" | "gte" };
  availableBy?: string;
  accessibility?: boolean;
  customFields?: Record<string, boolean | string | string[]>;
};
```

Normalization requirements:

- trim text and omit empty strings
- normalize current `search` and `location` UI or URL inputs into one canonical `query` field,
  preserving the current listing service precedence of `search` over `location`
- case-normalize only where existing listing-search semantics do so
- convert dollar values to integer cents
- reject negative or unsafe numeric values
- convert UI values such as `2+` to `{ value: 2, operator: "gte" }`
- deduplicate and deterministically order multi-value filters
- reject invalid ISO dates
- omit `customFields` when empty
- reject unknown top-level keys and unsupported custom-field types
- increment `version` only for a breaking persisted-filter change

Existing saved rows must be migrated or lazily upgraded before they can become alert-enabled.

## 9. Matching Semantics

All configured criteria use logical AND. A listing must satisfy every criterion in the saved search.
An empty saved search is invalid for alerts.

| Filter          | Match rule                                                                                 |
| --------------- | ------------------------------------------------------------------------------------------ |
| `query`         | Case-insensitive substring match across the same fields as current listing search behavior |
| `minPriceCents` | Listing monthly rent is greater than or equal to the value                                 |
| `maxPriceCents` | Listing monthly rent is less than or equal to the value                                    |
| `bedrooms.eq`   | Listing bedrooms equal the value                                                           |
| `bedrooms.gte`  | Listing bedrooms are greater than or equal to the value                                    |
| `bathrooms.eq`  | Listing bathrooms equal the value                                                          |
| `bathrooms.gte` | Listing bathrooms are greater than or equal to the value                                   |
| `availableBy`   | Listing availability date is on or before the requested date                               |
| `accessibility` | Use the same definition as the existing public listing filter                              |

Price and date boundaries are inclusive. Missing listing values fail criteria that require those
values.

The matcher and interactive listing search must share semantic helpers where possible. A test suite
must explicitly compare representative interactive-search and alert-matching outcomes to prevent
behavioral drift.

### 9.1 Custom-Field Semantics

| Field type     | Initial alert behavior                      |
| -------------- | ------------------------------------------- |
| `boolean`      | Exact equality                              |
| `select`       | Listing value equals the saved option value |
| `multi_select` | Listing contains all saved option values    |
| `number`       | Not supported in the first release          |
| `date`         | Not supported in the first release          |
| `text`         | Not supported in the first release          |

Attempting to save an unsupported custom-field type returns a validation error. Existing searches
that become unsupported receive a review issue.

## 10. Review System

### 10.1 Review Issue Shape

Review issues are stored as JSONB using a shared, versioned schema:

```ts
type SavedSearchReviewIssue = {
  code:
    | "custom_field_deleted"
    | "custom_field_not_public"
    | "custom_field_not_filterable"
    | "custom_field_type_changed"
    | "custom_field_option_removed"
    | "invalid_filter_format"
    | "unsupported_filter";
  fieldKey?: string;
  values?: string[];
};
```

The database stores codes and context, not user-facing sentences. The UI maps codes to current,
localizable messages. Review context must not contain secrets or unnecessary user data.

### 10.2 Audit Triggers

Audit affected saved searches when an administrator:

- deletes a custom-field definition
- changes a field from public to private
- changes a field from filterable to non-filterable
- changes the field type incompatibly
- removes or changes a stable select option value

The audit locates affected rows through the predictable JSON path:

```sql
filters->'customFields' ? :fieldKey
```

The custom-field mutation and saved-search audit should occur in one database transaction where the
current repository boundaries permit it. At minimum, the audit operation must be idempotent and
retryable.

### 10.3 User Resolution Flow

1. The API returns the saved search with effective state `needs_review` and structured issues.
2. The UI explains the affected fields or options and opens the search for editing.
3. The user removes or replaces invalid criteria.
4. The update service validates the complete filter set against current field definitions.
5. If valid, the service clears `reviewIssues`.
6. The effective state returns to `active` or `paused` based on `alertsEnabled`.

## 11. Data Model

### 11.1 `saved_searches` Changes

Add:

| Column           | Type    | Requirement                                             |
| ---------------- | ------- | ------------------------------------------------------- |
| `alerts_enabled` | boolean | Not null, default `false`                               |
| `review_issues`  | jsonb   | Not null, default `[]`, validated at service boundaries |

Keep the existing ownership index. Consider a partial index for alert matching after measuring query
plans; do not add one preemptively unless the generated SQL benefits from it.

Do not add `last_checked_at` for event-driven matching. It would be required only for a polling or
digest design.

### 11.2 `saved_search_matches`

Add a table with:

| Column                                   | Type        | Requirement                                              |
| ---------------------------------------- | ----------- | -------------------------------------------------------- |
| `id`                                     | uuid        | Primary key, generated by default                        |
| `saved_search_id`                        | uuid        | Not null, FK to `saved_searches`, cascade delete         |
| `listing_id`                             | uuid        | Not null, FK to `listings`, cascade delete               |
| `matched_at`                             | timestamptz | Not null, default now                                    |
| `notification_status`                    | enum        | `pending`, `processing`, `sent`, `failed`, or `canceled` |
| `notification_attempts`                  | integer     | Not null, default `0`                                    |
| `next_notification_attempt_at`           | timestamptz | Nullable retry time                                      |
| `notification_processing_started_at`     | timestamptz | Nullable processing lease start time                     |
| `notification_claim_token`               | uuid        | Nullable worker claim token                              |
| `notified_at`                            | timestamptz | Nullable delivery time                                   |
| `notification_error`                     | text        | Nullable sanitized error summary                         |

Constraints and indexes:

- unique constraint on (`saved_search_id`, `listing_id`)
- index on (`notification_status`, `next_notification_attempt_at`)
- index on (`notification_status`, `notification_processing_started_at`) for processing lease expiry
- index on `listing_id` if publication reconciliation queries require it

Do not duplicate `user_id` on the match row. Ownership is authoritative through `saved_search_id`.

`saved_search_matches` also acts as the notification job table. Rows in `pending` or retryable
`failed` state are eligible for worker claiming. Rows in `canceled` are retained for auditability and
in-app history, but are not delivered by email.

### 11.3 Source-of-Truth and Derived Data Classification

| Table or state                                  | Classification                                  | Notes                                                                                  |
| ----------------------------------------------- | ----------------------------------------------- | -------------------------------------------------------------------------------------- |
| `users`                                         | Source of truth                                 | Authoritative identity, ownership, and notification recipient lookup.                  |
| `properties`                                    | Source of truth                                 | Authoritative property details used by listing search and matching.                    |
| `listings`                                      | Source of truth                                 | Authoritative listing state and match-relevant fields.                                 |
| `listing_images`                                | Source of truth                                 | Authoritative listing media; not match-relevant for the MVP.                           |
| `listing_field_definitions`                     | Source of truth                                 | Authoritative custom-field keys, types, visibility, filterability, and options.        |
| `saved_listings`                                | Source of truth                                 | Authoritative user bookmark relationship, unrelated to saved-search alert derivation.  |
| `saved_searches.name`                           | Source of truth                                 | User-authored label.                                                                   |
| `saved_searches.filters`                        | Source of truth                                 | Authoritative normalized search criteria.                                              |
| `saved_searches.alerts_enabled`                 | Source of truth                                 | Authoritative user alert preference.                                                   |
| `saved_searches.review_issues`                  | Persisted derived data                          | Derived from filters plus current custom-field definitions; must be recomputable.      |
| Effective state                                 | Derived data, not persisted                     | Derived from `alerts_enabled` and `review_issues`.                                     |
| `saved_search_matches` match relationship       | Persisted derived data                          | Materialized result of evaluating listings against saved searches.                     |
| `saved_search_matches.notification_*` columns   | Operational delivery state                      | Authoritative state for this application's email workflow.                             |

Do not treat `saved_search_matches` as immutable source data. If matching semantics change or data is
repaired, the table may need reconciliation or rebuild logic. Sent notification records remain
historical delivery records even if a later reconciliation determines the listing no longer matches.

## 12. API Requirements

All endpoints require an active authenticated session. Item endpoints must scope repository queries by
both saved-search ID and current user ID.

| Method   | Endpoint                           | Behavior                                           |
| -------- | ---------------------------------- | -------------------------------------------------- |
| `GET`    | `/api/saved-searches`              | List the current user's saved searches             |
| `POST`   | `/api/saved-searches`              | Validate, normalize, and create a saved search     |
| `GET`    | `/api/saved-searches/[id]`         | Get one owned saved search                         |
| `PATCH`  | `/api/saved-searches/[id]`         | Rename, change filters, or change alert preference |
| `DELETE` | `/api/saved-searches/[id]`         | Delete one owned saved search and its matches      |
| `GET`    | `/api/saved-searches/[id]/matches` | List matched listings for the owned search         |

Responses must include the derived effective state. APIs must never accept `reviewIssues` or effective
state directly from clients.

Expected errors:

- `400` for malformed or unsupported filters
- `401` without an active session
- `404` for missing or non-owned saved searches, avoiding ownership disclosure
- no `409` is required for saved-search names because names are not unique

Shared request and response schemas belong in `shared/schemas/`.

## 13. Processing Workflows

### 13.1 Save and Apply

```mermaid
flowchart LR
  User["Authenticated user"] --> UI["Listing filters"]
  UI --> API["Saved-search API"]
  API --> Normalize["Normalize and validate"]
  Normalize --> Definitions["Validate custom fields"]
  Definitions --> Saved[("saved_searches")]
  Saved --> Load["Load saved search"]
  Load --> UI
```

### 13.2 Publication Reverse Matching

```mermaid
flowchart TD
  Publish["Listing becomes published or matching fields change"] --> Commit["Persist final listing"]
  Commit --> Service["Reverse-match service"]
  Service --> Eligible["Load eligible saved searches in batches"]
  Eligible --> Evaluate["Pure matcher"]
  Evaluate -->|Match| Insert["Insert match on conflict do nothing"]
  Evaluate -->|No longer matches| Cancel["Cancel pending or failed notification"]
  Evaluate -->|No match| Skip["No action"]
  Evaluate -->|Invalid search| Review["Record review issues"]
  Insert --> Matches[("saved_search_matches")]
  Matches --> Worker["Notification worker"]
  Worker --> Email["Email provider"]
  Email --> Result["Record sent or retryable failure"]
```

### 13.3 Custom-Field Audit

```mermaid
flowchart TD
  Admin["Admin changes custom field"] --> Affected["Find searches referencing field key"]
  Affected --> Validate["Validate against new definition"]
  Validate -->|Valid| Preserve["Preserve current review state"]
  Validate -->|Invalid| Issues["Store structured review issues"]
  Issues --> Pause["Effective state becomes needs_review"]
  Pause --> User["User edits saved search"]
  User --> Revalidate["Validate complete filter set"]
  Revalidate -->|Valid| Clear["Clear resolved issues"]
```

## 14. Consistency and Failure Handling

### 14.1 Transaction Boundaries

- Saved-search create and update operations must validate, normalize, validate custom fields, write
  `saved_searches`, and clear resolved `review_issues` in one database transaction.
- Listing publication and listing updates must commit the final listing state before reverse matching
  evaluates it. Reverse matching must not run against uncommitted draft state.
- Reverse matching may run immediately after the listing transaction commits for the MVP. A
  reverse-matching failure must not roll back or unpublish an otherwise valid listing.
- Custom-field mutations should update the definition and audit affected saved searches in one
  database transaction where repository boundaries permit it. If that is not practical, the audit
  operation must be idempotent, retryable, and safe to resume after partial completion.
- Notification workers must claim rows in a short database transaction, commit the claim, send email
  outside the transaction, and then record `sent` or `failed` in a follow-up transaction. The database
  transaction must not remain open while calling the email provider.

### 14.2 Idempotency Keys

- Match creation must use `INSERT ... ON CONFLICT DO NOTHING` or equivalent behavior.
- The match idempotency key is the unique pair (`saved_search_id`, `listing_id`).
- Notification delivery should use `saved_search_matches.id` as the provider-level idempotency key or
  stable application message identifier when the email provider supports it.
- Custom-field audit issue generation must deduplicate issues by logical identity:
  (`saved_search_id`, issue `code`, `fieldKey`, and `values`).
- Reconciliation commands must be safe to rerun for the same listing ID after partial failure.

### 14.3 Reverse Matching and Reconciliation

- Matching must be safe to rerun for a listing after partial failure.
- A reverse-matching failure must not unpublish an otherwise valid listing.
- Failures must be logged with the listing ID and run summary, without saved filter contents that may
  contain user-derived text.
- The system must expose a server-side command or service entry point to reconcile matches for a
  published listing.

When a matching run creates or cancels rows, it should evaluate the current committed listing state.
If a saved search changes while a matching run is evaluating it, the insert should either verify the
saved-search row is still at the evaluated `updated_at` value or accept eventual correction by a later
reconciliation run. The MVP should prefer the `updated_at` guard to avoid creating matches from stale
user criteria.

### 14.4 Notification Retry Behavior

- Notification workers must claim rows atomically, such as with a transaction and `FOR UPDATE SKIP
LOCKED`, before delivery.
- Claiming should write a processing lease timestamp and, where practical, a claim token so stale
  workers cannot overwrite the result of a newer claim.
- Rows stuck in `processing` for more than 10 minutes become eligible for retry.
- Retry attempts must use bounded exponential backoff and a configurable maximum attempt count.
- The default retry policy is 5 attempts with retry delays of 1 minute, 5 minutes, 30 minutes, 2
  hours, and 12 hours.
- Exhausted notifications remain visible as failed; they must not be deleted automatically.
- Workers claim notification jobs with a transaction that selects eligible rows using `FOR UPDATE SKIP
LOCKED` and marks them `processing`. Email delivery occurs after that claim transaction commits.
  Workers then record `sent` or `failed` in a separate transaction.
- Without email-provider idempotency, delivery is at-least-once. If the provider accepts the message
  but the database update to `sent` fails, a retry may send a duplicate email.
- The production scheduler only needs to wake the worker or command that processes eligible
  `saved_search_matches` rows. It does not need to store job state outside Postgres.

For the initial release, reverse matching may run immediately after publication. If publish latency or
reliability becomes unacceptable, move invocation to a durable Postgres outbox without changing the
matcher or match tables.

### 14.5 Race Conditions

| Race condition                                       | Risk                                                                            | Required mitigation                                                                                 |
| ---------------------------------------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Listing changes while matching is running            | A stale listing snapshot creates or preserves an incorrect match.               | Evaluate a committed snapshot and reconcile by listing ID; consider checking listing `updated_at`.   |
| Listing is archived while notification is processing | A user may receive email for a listing that is no longer actionable.            | Check listing status after claim and before send; cancel only `pending` and retryable `failed` rows. |
| Saved search changes while matching is running       | Old criteria may create a match after the user changed filters or paused alerts. | Guard inserts with the evaluated saved-search `updated_at` or rerun reconciliation.                  |
| Saved search is deleted while worker is processing   | A notification may be sent after deletion.                                      | Join back to `saved_searches` and `users` immediately before send; cascade deletes pending rows.     |
| Custom-field audit races with matching               | Invalid custom-field criteria may be treated as eligible.                       | Revalidate custom-field criteria during matching and mark malformed searches for review.             |
| Processing lease expires while worker is still alive | Two workers may attempt to send the same notification.                          | Use conservative lease durations and claim tokens; record results only for the current claim.        |

## 15. Security and Privacy

- All saved-search operations require authentication.
- Repository methods for user-facing access must require `userId`; authorization must not rely only on
  a prior UI or route check.
- Return `404`, not `403`, for another user's saved-search ID.
- Never expose email addresses, notification errors, or other users' match counts through saved-search
  endpoints.
- Validate all JSONB at service boundaries with shared Zod schemas.
- Notification templates must escape user-controlled saved-search names and listing text.
- Logs must not contain complete saved filters or email content.
- Custom fields must be both public and filterable at save and match time.

## 16. Performance Requirements

Initial implementation targets:

- Process saved searches in bounded batches rather than loading all rows into memory.
- Avoid one custom-field-definition query per saved search.
- Load required definitions once per matching run or batch.
- Match and insert results in batches where repository patterns permit.
- Keep matching idempotent so workloads can be partitioned or retried later.

Before adopting OpenSearch, measure:

- number of alert-enabled saved searches
- publish-time matching duration at p50 and p95
- saved searches evaluated per published listing
- match rate per listing
- notification queue age
- custom-field audit duration

No fixed OpenSearch migration threshold is required initially. A new architecture decision should be
made from observed latency, throughput, and search-quality requirements.

## 17. Observability

Record structured summaries for:

- saved-search creation and validation failure counts
- reverse-match runs: listing ID, evaluated count, match count, invalid count, duration, and outcome
- custom-field audits: field key, affected count, invalid count, duration, and outcome
- notification processing: claimed, sent, failed, retried, and exhausted counts
- notification delivery leases: expired processing rows, reclaimed rows, and stale claim-token writes
- future outbox processing, if introduced: event age, claim count, success count, retry count, and
  dead-letter count

Do not log full filter values or message bodies. Operational failures must be discoverable without
database inspection alone.

## 18. Testing Requirements

### 18.1 Unit Tests

- filter normalization and version validation
- price conversion and inclusive boundaries
- exact and `gte` bedroom and bathroom matching
- canonical query case-insensitive behavior
- availability-date boundaries and missing dates
- boolean, select, and multi-select custom-field matching
- unsupported custom-field types
- all defined review issue conditions
- derived effective state
- notification retry-state transitions

### 18.2 Integration Tests

- saved-search CRUD and ownership isolation
- validation against current custom-field definitions
- publication creates expected match rows
- updates to already-published listings create new match rows when matching-relevant fields change
- drafts and archived listings create no matches
- archiving a listing cancels pending or failed notification rows
- disabled and needs-review searches are skipped
- rerunning matching does not create duplicates
- custom-field mutation audits only affected saved searches
- valid saved-search update clears review issues
- match deletion follows saved-search and listing deletion
- notification claiming prevents concurrent processing
- stale saved-search updates do not create matches from old criteria when guarded by `updated_at`
- notification processing leases prevent stale workers from overwriting newer claim results
- provider-level notification idempotency key, when supported, is derived from `saved_search_matches.id`

### 18.3 End-to-End Tests

- save and reapply listing filters
- enable and pause an alert
- publish a matching listing, show the match in-app, and send the alert email
- display review guidance after an incompatible custom-field change
- correct a saved search and restore its effective state

## 19. Rollout and Migration

1. Add the filter contract, review schema, database columns, and match table.
2. Migrate or lazily normalize existing saved-search rows with `version: 1`.
3. Default existing and new rows to `alertsEnabled = false` until alert matching is deployed.
4. Deploy saved-search CRUD and management UI.
5. Deploy reverse matching with notification delivery disabled or in a non-sending mode.
6. Validate match quality and operational metrics using test accounts.
7. Enable in-app match visibility and email delivery.
8. Deploy custom-field audit and review UI before administrators can unknowingly invalidate active
   alerts.

Rollback must be possible by disabling alert matching and notification processing while retaining
saved searches and match history.

### 19.1 Volume Growth Migration Path

If measured volume outgrows immediate post-publication matching, migrate in this order:

1. Add structured timing and queue-age dashboards before changing architecture.
2. Add a Postgres transactional outbox for listing published and match-relevant updated events.
3. Move reverse matching from the publication request path to an outbox worker while keeping the same
   matcher and `saved_search_matches` table.
4. Partition worker processing by listing ID or saved-search batch if a single worker cannot keep up.
5. Add a canonical filter hash to batch identical saved-search criteria and reduce duplicate
   evaluation.
6. Consider separate `saved_search_definitions` and `saved_search_subscriptions` tables only after
   identical-filter batching shows meaningful benefit.
7. Reconsider OpenSearch percolator or another stream-fed search index only if measured Postgres
   matching, batching, and outbox processing cannot meet latency or search-quality requirements.

## 20. Reviewable Delivery Chunks

1. **Contracts and schema:** normalized filter contract, review issues, schema changes, and migration.
2. **CRUD API:** repositories, services, endpoints, ownership, and custom-field validation.
3. **Saved-search UI:** save, load, rename, delete, and alert preference.
4. **Reverse matching:** pure matcher, publication orchestration, match persistence, and tests.
5. **Alert and match UI:** effective state, review indication, and matched-listing visibility.
6. **Custom-field audit:** affected-search lookup, validation, review issues, and correction flow.
7. **Notification delivery:** worker, concurrency control, retries, email, and delivery state.
8. **Scheduling and operations:** production invocation, metrics, logging, and runbook.
9. **End-to-end coverage:** complete workflows and regression coverage.

The pure matcher is a task within the reverse-matching delivery chunk, not a separate product issue.

## 21. Scaling Architecture Alternatives

### 21.1 Fanout-on-Write

Fanout-on-write is the recommended MVP design. When a listing is published or match-relevant fields
change, the system evaluates that listing against eligible saved searches and materializes matching
rows in `saved_search_matches`.

Benefits:

- match history and in-app alert visibility are cheap to read
- notification delivery can run from durable Postgres state
- duplicate prevention is simple through (`saved_search_id`, `listing_id`)
- reconciliation can rerun by listing ID after partial failure

Costs:

- publication or post-publication processing does work proportional to eligible saved searches
- hot listings may create many match rows at once
- matching latency must be monitored as alert volume grows

### 21.2 Fanout-on-Read

Fanout-on-read would store only saved-search definitions and compute matching listings when a user
opens the saved search or alert page.

Benefits:

- little or no write amplification when listings are published
- no match table is required for read-only saved searches

Costs:

- email alerts still require a background scan to discover recipients
- durable "already notified" state must be stored somewhere
- user-facing reads become more expensive and harder to cache consistently
- historical match visibility is harder to explain after listings or filters change

Fanout-on-read is not recommended for alert delivery. It may still be useful for non-alert saved
searches if the product later wants live result counts without storing match rows.

### 21.3 Stream Processing and Outbox

A stream-processing design would write listing-change events to a durable outbox or event log and let
one or more consumers maintain derived data such as `saved_search_matches`.

Benefits:

- listing publication latency is isolated from matching work
- consumers can be scaled, partitioned, retried, and replayed
- derived data can be rebuilt from source tables and events
- the same event stream can support future analytics or indexing consumers

Costs:

- additional operational complexity
- more moving parts to monitor and recover
- eventual consistency becomes more visible to users and operators

The first migration step, if volume grows, should be a Postgres transactional outbox. The publication
transaction writes the final listing state and an outbox event together. A worker claims outbox events
and calls the same reverse-matching service. This preserves the MVP matcher, match table, and product
API while moving work off the publication request path.

### 21.4 OpenSearch Reconsideration

OpenSearch percolator implements the same reverse-search concept by storing queries and testing new
documents against them. Consider it later if:

- Postgres/application matching cannot meet measured latency or throughput needs
- alert volume makes batching or partitioning impractical
- alerts require advanced full-text analysis, synonyms, relevance, or geospatial behavior
- interactive listing search also moves to OpenSearch and sharing one query model reduces drift

OpenSearch is not free operationally merely because its software license is free. A production
decision must account for hosting, availability, indexing consistency, monitoring, and fallback
behavior. Adopt it only after measuring that simpler Postgres batching, an outbox worker, and
canonical-filter batching are insufficient or no longer match product requirements.

## 22. Remaining Deployment Decisions

The product decisions above are resolved for the first release: matches are visible in-app and sent by
email, already-published listing updates can create matches, saved-search names are not unique,
`search` and `location` inputs normalize into one canonical `query`, and number, date, and text
custom-field alert operators are out of scope.

The remaining deployment decisions are:

- Select the production scheduler or worker platform after the hosting environment is known. Common
  options include Vercel Cron, Render cron, AWS EventBridge, a Kubernetes CronJob, or an existing
  background-worker process.
- Confirm acceptable email delivery latency, such as within 5 minutes of publication versus a less
  frequent scheduled interval.
