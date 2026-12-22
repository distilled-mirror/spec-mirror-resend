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

# Update topic subscription

> Opt the run's contact in or out of one topic.

Use an Update topic subscription step to opt the run's contact in or out of one [topic](https://resend.com/docs/dashboard/contacts/manage-topics.md).

One topic per step. `opt_in` subscribes the contact. `opt_out` unsubscribes them from that topic.

Opting in doesn't clear a [global unsubscribe](https://resend.com/docs/dashboard/contacts/managing-unsubscribe-list.md#subscription-statuses). Opting out of every topic doesn't set a global unsubscribe.

The subscription is saved before the next step runs, so a later [send email](https://resend.com/docs/dashboard/automations/send-email.md#send-with-a-topic) step on that topic uses the new value.

The API rejects a missing or deleted topic with a `422` when you save the Automation.

## How it works

> [tab] Using the API
>
> Add a `topic_update` step to your Automation's `steps` array, then a `send_email` step on the same topic.
>
> ```ts Node.js {13-20,31-32} theme={"theme":{"light":"github-light","dark":"vesper"}}
> import { Resend } from 'resend';
>
> const resend = new Resend(process.env.RESEND_API_KEY);
>
> const { data, error } = await resend.automations.create({
>   name: 'Product tips',
>   steps: [
>     {
>       key: 'start',
>       type: 'trigger',
>       config: { eventName: 'user.created' },
>     },
>     {
>       key: 'topic_update',
>       type: 'topic_update',
>       config: {
>         topicId: 'b6d24b8e-af0b-4c3c-be0c-359bbd97381e',
>         subscription: 'opt_out',
>       },
>     },
>     {
>       key: 'tips',
>       type: 'send_email',
>       config: {
>         template: { id: '044db673-fff6-420f-a566-f6aba05d60e7' },
>         topicId: 'b6d24b8e-af0b-4c3c-be0c-359bbd97381e',
>       },
>     },
>   ],
>   connections: [
>     { from: 'start', to: 'topic_update' },
>     { from: 'topic_update', to: 'tips' },
>   ],
> });
> ```
>
> ```bash cURL {10-16,26-27} theme={"theme":{"light":"github-light","dark":"vesper"}}
> curl -X POST 'https://api.resend.com/automations' \
>      -H "Authorization: Bearer $RESEND_API_KEY" \
>      -H 'Content-Type: application/json' \
>      -d '{
>   "name": "Product tips",
>   "steps": [{
>     "key": "start",
>     "type": "trigger",
>     "config": { "event_name": "user.created" }
>   }, {
>     "key": "topic_update",
>     "type": "topic_update",
>     "config": {
>       "topic_id": "b6d24b8e-af0b-4c3c-be0c-359bbd97381e",
>       "subscription": "opt_out"
>     }
>   }, {
>     "key": "tips",
>     "type": "send_email",
>     "config": {
>       "template": { "id": "044db673-fff6-420f-a566-f6aba05d60e7" },
>       "topic_id": "b6d24b8e-af0b-4c3c-be0c-359bbd97381e"
>     }
>   }],
>   "connections": [
>     { "from": "start", "to": "topic_update" },
>     { "from": "topic_update", "to": "tips" }
>   ]
> }'
> ```

## Output

When the step finishes, its output is `contact_id`, `topic_id`, `subscription`, and `changed`. `changed` is `false` when the contact's current subscription already equals the step's `subscription`. The current subscription is their saved choice, or the topic's default when they have no saved choice.

## Configuration

**config.topic\_id** `string` *required*

The topic ID. The step updates one topic.

**config.subscription** `string` *required*

`opt_in` or `opt_out`. `opt_in` subscribes the contact. `opt_out` unsubscribes
them from that topic.

```json Example theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "key": "topic_update",
  "type": "topic_update",
  "config": {
    "topic_id": "b6d24b8e-af0b-4c3c-be0c-359bbd97381e",
    "subscription": "opt_out"
  }
}
```
