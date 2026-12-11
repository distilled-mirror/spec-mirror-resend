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

# topic.updated

> Received when a topic is updated.

Event triggered whenever a **topic is updated**.

## Response Body Parameters

All webhook payloads follow a consistent top-level structure with
event-specific data nested within the `data` object.

**type** `string`

The event type that triggered the webhook (e.g., `topic.updated`).
**created\_at** `string`

ISO 8601 timestamp when the webhook event was created.
**data** `object`

Event-specific data containing detailed information about the event. The
data object for the `topic.updated` event contains the following
parameters:

**object parameters**

**id** `string`

Unique identifier for the topic

**name** `string`

The topic name

**description** `string | null`

The topic description

**default\_subscription** `opt_in | opt_out`

The default subscription preference for new contacts

**deleted** `boolean`

Whether the topic was deleted

**created\_at** `string`

ISO 8601 timestamp when the topic was created

**updated\_at** `string`

ISO 8601 timestamp when the topic was last updated

```json theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "type": "topic.updated",
  "created_at": "2026-02-12T10:00:00.000Z",
  "data": {
    "id": "b6d24b8e-af0b-4c3c-be0c-359bbd97381e",
    "name": "Product Updates",
    "description": "New features and improvements",
    "default_subscription": "opt_in",
    "deleted": false,
    "created_at": "2026-02-12T10:00:00.000Z",
    "updated_at": "2026-02-12T10:00:00.000Z"
  }
}
```
