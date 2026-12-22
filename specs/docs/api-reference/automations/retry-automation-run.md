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

# Retry Automation Run

> Retry an automation run.

Retry a run that stopped at your plan's Automation run limit, or a run that failed with an `internal_error` in the last 30 days. You don't need to send the event again, and the event isn't billed twice. A retry can send emails.

* A `quota_exceeded` run resumes and keeps its ID.
* A `failed` run is retried as a new run with a new ID. The new run starts from the trigger on the Automation's published version, and the failed run stays `failed`. You can retry a failed run once, and only if it hasn't sent an email.

A run that failed because of its setup, such as a `missing_variable` error, would fail the same way again. Fix the Automation and send the event again. The Automation must be enabled, and test runs can't be retried.

If your plan is over its Automation run limit, the request returns a `429` [`run_quota_exceeded`](https://resend.com/docs/api-reference/errors#run_quota_exceeded) error. Learn more about [retrying runs](https://resend.com/docs/dashboard/automations/runs.md#retrying-a-run).

## Path Parameters

The Automation ID.

The Automation run ID.

## Errors

A run that can't be retried returns a `422` `validation_error` with one of these messages:

| Message | Why |
| - | - |
| Only runs that failed on Resend's side can be retried. | The run failed because of its setup |
| This run already sent an email, so it can't be retried. | The run already sent an email |
| Runs that failed more than 30 days ago can't be retried. | The run failed more than 30 days ago |
| This run was already retried. | You already retried this run |
| The automation's trigger changed since this run, so it can't be retried. | The published version has no trigger for this event |
| This run is already running. | The run is `running` |
| This run can't be retried. | The run is `completed`, `cancelled`, `skipped`, or failed without an error code |
| Test runs can't be retried. | The run is a test run |
| Enable the automation to retry this run. | The Automation is disabled |

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.automations.runs.retry({
  automationId: 'c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd',
  runId: 'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
});
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/automations/c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd/runs/a1b2c3d4-e5f6-7890-abcd-ef1234567890/retry' \
     -H "Authorization: Bearer $RESEND_API_KEY"
```

```json failed run theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "automation_run",
  "id": "f7e6d5c4-b3a2-4190-8f7e-6d5c4b3a2190"
}
```

```json quota_exceeded run theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "automation_run",
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```
