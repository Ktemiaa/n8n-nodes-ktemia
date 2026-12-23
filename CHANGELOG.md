# Changelog

## 0.1.4

- Hotel search: Property Types option (house, apartment, condo, villa) keeps only those kinds of home and leaves hotels out.

## 0.1.3

- Plan limits include Growth: 100,000 requests a month, 20 running at once. The rate-limit message names it too.
- README: Guides section linking each Ktemia guide by topic.
- Hotel reviews: the Sources filter is gone, matching the API, which no longer takes `sources`.

## 0.1.1

- The rate-limit message now also covers the per-plan limit on requests running at once (Free 2, Pro 10, Business 50), which the API enforces from this release.
- README: plan limits table includes requests at once.

## 0.1.0

First release.

- Ktemia node with Lookup, Flight, Hotel, Car, and Account resources: 15 operations covering the whole Ktemia API.
- Ktemia API credential with a free credential test (`GET /key`).
- Usable as an AI Agent tool.
- Retries `RATE_LIMIT_EXCEEDED` after `Retry-After`, never retries `QUOTA_EXCEEDED`, and retries 5xx once.
- Checks dates, codes, and counts before calling the API, so input mistakes cost no quota.
