---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://resend.com/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://resend.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieve metrics

> Retrieve segment metrics.

> [!WARNING]
>
> Segment metrics are currently in private beta and only available to a limited
> number of users. The response shape might change before GA. [Get in
> touch](https://resend.com/help) if you're interested in testing this
> feature.
>
> Once you have access, upgrade your Resend SDK to use the methods on this
> page:
>
> ```bash Node.js theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}}
> npm install resend@6.31.1-preview-headless-dashboard.0
> ```

Contact counts for your account, optionally broken down by segment. Works
across your whole account by default, or scoped to specific segments via
`segment_id`.

> [!NOTE]
>
> Responses are cached for up to 15 minutes, so repeating the same request may
> return slightly stale data within that window.

All parameters are optional. With none, the response covers your whole account,
includes every metric, and returns only `totals`. There's no date range, so
counts are a point-in-time snapshot rather than a historical window.

## Query Parameters

List-type query parameters below accept a comma-separated value, the
parameter repeated (`segment_id=a&segment_id=b`), or a mix of
both.

List of metrics to include in `totals` and `data`. Omit for all. See
[Metrics](#metrics).

List of dimensions to break `data` down by. Omit for only `totals`, with no
`data`.

Possible values:

* `segment`: one row per segment, using its current contact counts.

List of segment IDs. Narrows `totals` (and `data`, when requested) to just
these segments, without double-counting contacts that belong to more than one.

> [!NOTE]
>
> When `dimensions` includes `segment`, `data` is ordered by each segment's
> creation date, newest first.

## Metrics

Every metric counts contacts, not emails.

| Metric | Description |
| - | - |
| `all_contacts` | Every contact. Sum of `subscribers` and `unsubscribers`. |
| `subscribers` | Contacts with `unsubscribed` set to `false`. |
| `unsubscribers` | Contacts with `unsubscribed` set to `true`. |

> [!NOTE]
>
> `totals` counts each contact once. `data` counts a contact in every segment it
> belongs to.

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.segments.metrics({
  dimensions: ['segment'],
  metrics: ['all_contacts'],
});
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X GET 'https://api.resend.com/segments/metrics?dimensions=segment&metrics=all_contacts' \
     -H "Authorization: Bearer $RESEND_API_KEY"
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "metrics",
  "metrics": ["all_contacts"],
  "dimensions": ["segment"],
  "totals": {
    "all_contacts": 12450
  },
  "data": [
    {
      "id": "78261eea-8f8b-4381-83c6-79fa7120f1cf",
      "name": "Registered Users",
      "all_contacts": 4300
    }
  ]
}
```
