# Technical Writing Examples

These examples are original illustrations, not quotations from the book.
They assume that the stated facts are supported by the source material.

## A Linear investigation update

Before:

> Support initially attributed the delay to concurrency saturation. Subsequent
> examination of agent metrics indicated that the limit may not have been reached.
> Further investigation will be required in order to determine the underlying
> root cause of the observed delays.

After:

> We first thought the delay was caused by hitting the concurrency limit, but
> the agent metrics suggest that the limit might not have been reached. We
> still need to find the cause.

The revision names the actor and connects the evidence to the earlier
explanation. It removes formal padding without claiming that the metrics
rule out the initial hypothesis.

## A short PR description

Before:

> ## Overview
>
> This pull request introduces a change to the retry logic for the webhook
> delivery worker. The purpose of this change is to address an issue where
> permanent failures are retried unnecessarily.
>
> ## Implementation
>
> The worker now checks whether a failure is permanent before scheduling a retry.
>
> ## Summary
>
> In summary, this change prevents unnecessary retries of permanent failures.

After:

> The webhook delivery worker retries permanent failures. This change checks
> whether a failure is permanent before scheduling a retry.

The problem and the change fit in one paragraph. The headings and closing
summary added no information. A required PR template should still be followed.

## A PR description that selects rather than inventories

Before:

> The acceptance job also ran the offline tests, and several independent resource
> groups ran in separate parallel phases. This change separates unit and live
> acceptance execution and lets 14 independent resource groups share the existing
> parallel slots. Tests that need exclusive access to shared organization settings
> or webhook fixtures remain serial, and the cross-build concurrency lock is unchanged.
>
> The change also replaces a timing-sensitive GraphQL retry test with deterministic
> fake-clock cases, shortens a mocked retry backoff, adds a source guard for the
> unit/acceptance boundary, and retains JSON and JUnit timing artifacts.
> Production code is unchanged.
>
> Test execution fell from 9m 25s in the baseline build to 6m 11s in the latest
> passing build, a 34% reduction. The whole acceptance job fell from 11m 18s to
> 8m 05s (28%). These are individual runs rather than averages. The unit and
> acceptance suites together retain all previous test identities and outcomes,
> with additional partition checks.

After:

> This change speeds up the acceptance tests by moving offline tests out of the
> acceptance job and running independent test groups together in the existing
> parallel slots. Tests that need exclusive access to shared resources remain
> serial, and the cross-build concurrency lock is unchanged.
>
> In one before-and-after comparison, the acceptance job finished in 8m 05s
> rather than 11m 18s, about 28% faster.

Here, the established objective is to speed up the acceptance tests. The opening
states that purpose and connects it to the mechanism; the timing supplies
evidence of the result. Describing the old arrangement alone would leave the
reader to infer why it needed to change. The revision keeps the concurrency
constraints because they matter to review, but leaves out the inventory of
smaller edits and overlapping measurements. The timing remains explicitly a
single comparison, not an average or a promise.
If a smaller edit changes behaviour or needs separate reviewer attention,
explain its significance rather than adding it to a list of accomplishments.

## Concision without losing reasoning

Before:

> Queue depth increased after the deployment. This does not prove that the
> deployment caused the increase. We have not yet compared incoming job volume
> before and after the deployment.

Too short:

> The deployment may have increased queue depth.

Better:

> Queue depth increased after the deployment, but we have not compared incoming
> job volume before and after it, so we cannot yet attribute the increase to
> the deployment.

The better revision retains both the observation and the reason for caution.
Its longer sentence connects the ideas rather than leaving the reader to
supply the relationship.

## Technical precision without ceremony

Before:

> It is important to note that the request was unsuccessful due to the fact
> that the API returned an HTTP 429 response, which indicates that the request
> was rate limited.

After, for colleagues familiar with HTTP status codes:

> The API rejected the request with HTTP 429.

If the audience needs the explanation:

> The API rejected the request with HTTP 429, indicating that it was rate limited.

The audience determines whether the explanation earns its place. Technical
terms are not needless words merely because they are specialised.

## A useful passive and a necessary qualification

Before:

> It has been confirmed that the token was revoked at 14:32 UTC. The identity
> of the person responsible for this action has not yet been established.

After:

> The token was revoked at 14:32 UTC. We do not yet know who revoked it.

The passive keeps the focus on the token without inventing an actor. The
second sentence preserves an important gap in the investigation.
