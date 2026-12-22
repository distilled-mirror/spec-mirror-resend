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

# Skip Repeats

> Stop a run when the contact already went through a step.

Use a Skip repeats step to send an email or series once per contact, even when your application sends the trigger event again. When the contact already went through the step, the run ends as `skipped`, with the `status_reason` as `skip_repeats`, and nothing after the step runs.

You can add the step anywhere in an Automation, and add several, like one per branch. Each step keeps track of its own contacts.

## Options

| Option | A run goes through when | Good for |
| - | - | - |
| **For a time** | No run of this contact went through the step within the window | Follow-up series (set the window to at least the length of the series) |
| **Always** | The contact hasn't reached the step in the last 180 days. Skipped runs count, so a contact who keeps triggering stays out. | Welcome, first-purchase, and one-off announcement emails |

* The window can be from 1 hour to 90 days.
* If a run fails before it sends an email, the contact can go through again right away. A run that sent an email, or that you cancelled, keeps the contact out.
* A skipped run is billed like any other run.

## How it works

> [tab] Using the dashboard
>
> Add a **Skip repeats** step where runs should stop, then choose **For a time** and enter the window, like `7 days`, or choose **Always**.

> [tab] Using the API
>
> Add a `skip_repeats` step to your Automation's `steps` array, and connect it like any other step.
>
> ```ts Node.js {13-17,27-28} theme={"theme":{"light":"github-light","dark":"vesper"}}
> import { Resend } from 'resend';
>
> const resend = new Resend(process.env.RESEND_API_KEY);
>
> const { data, error } = await resend.automations.create({
>   name: 'Welcome',
>   steps: [
>     {
>       key: 'start',
>       type: 'trigger',
>       config: { eventName: 'user.created' },
>     },
>     {
>       key: 'skip_repeats',
>       type: 'skip_repeats',
>       config: { skip: 'always' },
>     },
>     {
>       key: 'welcome',
>       type: 'send_email',
>       config: {
>         template: { id: '044db673-fff6-420f-a566-f6aba05d60e7' },
>       },
>     },
>   ],
>   connections: [
>     { from: 'start', to: 'skip_repeats' },
>     { from: 'skip_repeats', to: 'welcome' },
>   ],
> });
> ```
>
> ```bash cURL {10-14,20-21} theme={"theme":{"light":"github-light","dark":"vesper"}}
> curl -X POST 'https://api.resend.com/automations' \
>      -H "Authorization: Bearer $RESEND_API_KEY" \
>      -H 'Content-Type: application/json' \
>      -d '{
>   "name": "Welcome",
>   "steps": [{
>     "key": "start",
>     "type": "trigger",
>     "config": { "event_name": "user.created" }
>   }, {
>     "key": "skip_repeats",
>     "type": "skip_repeats",
>     "config": { "skip": "always" }
>   }, {
>     "key": "welcome",
>     "type": "send_email",
>     "config": { "template": { "id": "044db673-fff6-420f-a566-f6aba05d60e7" } }
>   }],
>   "connections": [
>     { "from": "start", "to": "skip_repeats" },
>     { "from": "skip_repeats", "to": "welcome" }
>   ]
> }'
> ```

## Editing the step

Skip repeats tracks contacts by the step's `key`. A new version with the same `key` keeps that history. Changing the `key` or removing the step resets it.

## Skip repeats or an idempotency key

Skip repeats works per contact. An [`Idempotency-Key`](https://resend.com/docs/dashboard/automations/trigger#avoid-duplicate-runs) works per request. Resend starts no run for a request whose key, event name, and contact match one it accepted in the last 24 hours. Send one to make retries safe.

When one contact can have several orders, bookings, or other records in progress at once, leave out the Skip repeats step and send the record's ID as the `Idempotency-Key`. An event for the same record more than 24 hours later still starts another run.

## Configuration

**config.skip** `string` *required*

How long a contact who went through this step is kept from going through it
again. Possible values:

* `for`: until `duration` has passed since their last run went through.
* `always`: until they haven't reached the step for 180 days.

**config.duration** `string`

Required when `skip` is `for`, and not allowed otherwise. The window in
natural language (e.g. `"12 hours"`, `"7 days"`, `"4 weeks"`). Minimum: 1
hour. Maximum: 90 days. A month counts as about 30 days, so `"3 months"` is
over the maximum.

```json Example theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "key": "skip_repeats",
  "type": "skip_repeats",
  "config": {
    "skip": "for",
    "duration": "7 days"
  }
}
```
