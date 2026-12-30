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

# Runs

> Monitor and debug your Automation executions.

Every time an event [triggers](https://resend.com/docs/dashboard/automations/trigger.md) an Automation, Resend creates a run.

Each run is for one contact, the one [identified in the event](https://resend.com/docs/dashboard/automations/trigger.md#identifying-contacts). A run needs that contact to keep going. If the contact is deleted while the run is in progress, the run ends as [`skipped`](#skipped-runs).

A run tracks the execution of each step in the workflow, including its status and timing, along with any errors.

## How it works

Each run has one of the following statuses:

| Status | Description |
| - | - |
| `running` | The run is still going, including while it waits in a Delay or Wait for event step |
| `completed` | Every step on the run's path finished |
| `failed` | A step hit an error it couldn't recover from. Something needs fixing |
| `cancelled` | The run was stopped on purpose before it finished. See [Cancelled runs](#cancelled-runs) |
| `quota_exceeded` | The team went over its Automation run quota, so the run is waiting to start. See [Retrying a run](#retrying-a-run) |
| `skipped` | The run ended on its own because it could no longer continue. See [Skipped runs](#skipped-runs) |

In the API, `failed` and `skipped` runs include a `status_reason`, so you can see why a run ended without retrieving it:

| Status | `status_reason` |
| - | - |
| `failed` | The error code of the step that failed, such as `missing_variable` |
| `skipped` | The [skip reason](#skipped-runs), such as `contact_deleted` |

It's `unknown` when the step has no code. Runs with any other status don't include the field.

### Cancelled runs

A `cancelled` run was stopped on purpose, not by an error. Nothing needs fixing.

A run is cancelled when:

* Someone cancels it in the dashboard or with the [Cancel Automation Run API](https://resend.com/docs/api-reference/automations/cancel-automation-run.md).
* Someone stops the Automation with **Stop now**, or with [Stop Automation](https://resend.com/docs/api-reference/automations/stop-automation.md) when `drain` is `false`.
* Someone stops the Automation with **Stop new runs**, or with Stop Automation and `drain` set to `true`. This cancels only its `quota_exceeded` runs.
* The Automation is disabled or deleted while the run is in progress. The run stops when it reaches its next step, so a run waiting in a [Delay](https://resend.com/docs/dashboard/automations/delay.md) shows as `running` until the delay ends.

Steps that already finished stay finished, and emails the run already sent aren't recalled. The remaining steps show as `skipped`.

### Skipped runs

A `skipped` run ended on its own because it could no longer continue. It isn't an error, and nothing needs fixing.

* The step where the run ended shows the reason, and the steps after it are `skipped`.
* Steps that already finished stay finished, and emails the run already sent aren't recalled.
* A skipped run has already ended, so it can't be cancelled.

A run is skipped for one of these reasons:

| Reason | Description |
| - | - |
| `contact_deleted` | The contact the run was for was deleted while the run was in progress |
| `skip_repeats` | The contact already went through a [Skip repeats](https://resend.com/docs/dashboard/automations/skip-repeats.md) step |

When the contact is deleted:

* The run keeps going until it reaches a step that needs the contact, such as **Send Email**, **Update Contact**, or **Add to Segment**. It ends there.
* **Delay** and **Wait for event** steps don't need the contact, so a run waiting in one shows as `running` until that step ends.
* If none of the remaining steps need the contact, the run completes as usual.

### Skipped steps

Each step in a run also has its own status, separate from the run's status. A step can be `skipped` while the run keeps going.

A step is skipped when:

* It's on a branch path the contact didn't follow.
* It's a **Send Email** step and the contact unsubscribed.
* It's a **Send Email** step with a [Topic](https://resend.com/docs/dashboard/automations/send-email.md#send-with-a-topic) and the contact isn't subscribed to that Topic.
* It's a **Send Email** step and the contact's address is on your [suppression list](https://resend.com/docs/dashboard/emails/email-suppressions.md).

In the **Send Email** cases, other step types, such as **Delay**, **Condition**, or **Update Contact**, still run as usual.

## Listing runs

> [tab] Using the dashboard
>
> Navigate to the [Automations page](https://resend.com/automations) and select an Automation to view its runs.
>
> ![Automation Runs](https://mintcdn.com/resend/ePnINhGLisYSJsWT/images/automations-runs.png?fit=max\&auto=format\&n=ePnINhGLisYSJsWT\&q=85\&s=b15322c27ffd309ee310250f6fc6dedd)
>
> Each run shows:
>
> * **Status** — Whether the run is `running`, `completed`, `failed`, `cancelled`, `quota_exceeded`, or `skipped`.
> * **Started** — When the run began.
> * **Duration** — When the run finished (if applicable).

> [tab] Using the API
>
> List all runs for an Automation:
>
> ```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
> import { Resend } from 'resend';
>
> const resend = new Resend(process.env.RESEND_API_KEY);
>
> const { data, error } = await resend.automations.runs.list({
>   automationId: 'c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd',
> });
> ```
>
> ```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
> $resend = Resend::client(getenv('RESEND_API_KEY'));
>
> $resend->automations->runs->list('c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd');
> ```
>
> ```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
> import os
> import resend
>
> resend.api_key = os.environ["RESEND_API_KEY"]
>
> resend.Automations.Runs.list("c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd")
> ```
>
> ```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
> require "resend"
>
> Resend.api_key = ENV.fetch("RESEND_API_KEY")
>
> Resend::Automations::Runs.list("c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd")
> ```
>
> ```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
> package main
>
> import (
> 	"os"
>
> 	"github.com/resend/resend-go/v4"
> )
>
> func main() {
> 	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))
>
> 	client.Automations.ListRuns("c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd")
> }
> ```
>
> ```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
> use resend_rs::{list_opts::ListOptions, Resend, Result};
>
> #[tokio::main]
> async fn main() -> Result<()> {
>   let api_key = std::env::var("RESEND_API_KEY")
>     .ok()
>     .filter(|key| !key.trim().is_empty())
>     .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
>   let resend = Resend::new(api_key.trim());
>
>   let _runs = resend
>     .automations
>     .list_runs(
>       "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd",
>       None,
>       ListOptions::default(),
>     )
>     .await?;
>
>   Ok(())
> }
> ```
>
> ```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
> import com.resend.*;
> import com.resend.core.exception.ResendException;
> import com.resend.services.automations.model.ListAutomationRunsResponseSuccess;
>
> public class Main {
>     public static void main(String[] args) throws ResendException {
>         Resend resend = new Resend(
>                 System.getenv("RESEND_API_KEY"));
>
>         ListAutomationRunsResponseSuccess data = resend.automations().listRuns("c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd");
>     }
> }
> ```
>
> ```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
> using Resend;
>
> var apiKey = Environment.GetEnvironmentVariable(
>     "RESEND_API_KEY" );
> IResend resend = ResendClient.Create( apiKey );
>
> var resp = await resend.AutomationRunListAsync( new Guid( "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd" ) );
> Console.WriteLine( "Count={0}", resp.Content.Data.Count );
> ```
>
> ```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
> curl -X GET 'https://api.resend.com/automations/c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd/runs' \
>      -H "Authorization: Bearer $RESEND_API_KEY"
> ```
>
> ```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
> resend automations runs list c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd
> ```
>
> Response:
>
> ```json theme={"theme":{"light":"github-light","dark":"vesper"}}
> {
>   "object": "list",
>   "has_more": false,
>   "data": [
>     {
>       "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
>       "status": "completed",
>       "started_at": "2026-10-01 12:00:00.000000+00",
>       "completed_at": "2026-10-01 12:05:00.000000+00",
>       "created_at": "2026-10-01 12:00:00.000000+00"
>     }
>   ]
> }
> ```

View the [List Automation Runs API reference](https://resend.com/docs/api-reference/automations/list-automation-runs.md) for more details.

## Filtering runs by status

> [tab] Using the dashboard
>
> You can filter runs by status to find specific executions.
>
> ![Automation Runs Filter](https://mintcdn.com/resend/ePnINhGLisYSJsWT/images/automations-runs-filter.png?fit=max\&auto=format\&n=ePnINhGLisYSJsWT\&q=85\&s=9e9cb92b783ce0dbcb8569004fb9e9ef)

> [tab] Using the API
>
> You can filter by multiple statuses using a comma-separated list.
>
> ```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
> import { Resend } from 'resend';
>
> const resend = new Resend(process.env.RESEND_API_KEY);
>
> const { data, error } = await resend.automations.runs.list({
>   automationId: 'c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd',
>   status: ['running', 'completed'],
> });
> ```
>
> ```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
> $resend = Resend::client(getenv('RESEND_API_KEY'));
>
> $resend->automations->runs->list('c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd', [
>   'status' => 'running,completed',
> ]);
> ```
>
> ```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
> import os
> import resend
>
> resend.api_key = os.environ["RESEND_API_KEY"]
>
> resend.Automations.Runs.list(
>   "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd",
>   params={"status": "running,completed"},
> )
> ```
>
> ```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
> require "resend"
>
> Resend.api_key = ENV.fetch("RESEND_API_KEY")
>
> Resend::Automations::Runs.list(
>   "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd",
>   status: "running,completed",
> )
> ```
>
> ```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
> package main
>
> import (
> 	"context"
> 	"os"
>
> 	"github.com/resend/resend-go/v4"
> )
>
> func main() {
> 	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))
>
> 	client.Automations.ListRunsWithContext(
> 		context.TODO(),
> 		"c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd",
> 		&resend.ListAutomationRunsOptions{
> 			Status: []resend.AutomationRunStatus{
> 				resend.AutomationRunStatusRunning,
> 				resend.AutomationRunStatusCompleted,
> 			},
> 		},
> 	)
> }
> ```
>
> ```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
> use resend_rs::{list_opts::ListOptions, Resend, Result};
>
> #[tokio::main]
> async fn main() -> Result<()> {
>   let api_key = std::env::var("RESEND_API_KEY")
>     .ok()
>     .filter(|key| !key.trim().is_empty())
>     .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
>   let resend = Resend::new(api_key.trim());
>
>   let _runs = resend
>     .automations
>     .list_runs(
>       "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd",
>       Some("running,completed".to_owned()),
>       ListOptions::default(),
>     )
>     .await?;
>
>   Ok(())
> }
> ```
>
> ```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
> import com.resend.*;
> import com.resend.core.exception.ResendException;
> import com.resend.services.automations.model.ListAutomationRunsParams;
> import com.resend.services.automations.model.ListAutomationRunsResponseSuccess;
> import com.resend.services.automations.model.RunStatus;
>
> public class Main {
>     public static void main(String[] args) throws ResendException {
>         Resend resend = new Resend(
>                 System.getenv("RESEND_API_KEY"));
>
>         ListAutomationRunsParams params = ListAutomationRunsParams.builder()
>                 .status(RunStatus.RUNNING, RunStatus.COMPLETED)
>                 .build();
>         ListAutomationRunsResponseSuccess data = resend.automations().listRuns("c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd", params);
>     }
> }
> ```
>
> ```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
> using Resend;
>
> var apiKey = Environment.GetEnvironmentVariable(
>     "RESEND_API_KEY" );
> IResend resend = ResendClient.Create( apiKey );
>
> var resp = await resend.AutomationRunListAsync(
>     new Guid( "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd" ),
>     new AutomationRunListQuery() { Status = "running,completed" }
> );
> ```
>
> ```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
> curl -X GET 'https://api.resend.com/automations/c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd/runs?status=running,completed' \
>      -H "Authorization: Bearer $RESEND_API_KEY"
> ```
>
> ```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
> resend automations runs list c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd
> ```

## Viewing a single run

> [tab] Using the dashboard
>
> Click on a run to view its details, and select the step you want to debug.
>
> ![Automation Run View](https://mintcdn.com/resend/ePnINhGLisYSJsWT/images/automations-run-view.png?fit=max\&auto=format\&n=ePnINhGLisYSJsWT\&q=85\&s=57ab5b2a94a3f0a932482bb1635ae4ab)

> [tab] Using the API
>
> Get the details of a specific run:
>
> ```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
> import { Resend } from 'resend';
>
> const resend = new Resend(process.env.RESEND_API_KEY);
>
> const { data, error } = await resend.automations.runs.get({
>   automationId: 'c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd',
>   runId: 'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
> });
> ```
>
> ```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
> $resend = Resend::client(getenv('RESEND_API_KEY'));
>
> $resend->automations->runs->get(
>   'c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd',
>   'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
> );
> ```
>
> ```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
> import os
> import resend
>
> resend.api_key = os.environ["RESEND_API_KEY"]
>
> resend.Automations.Runs.get(
>   "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd",
>   "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
> )
> ```
>
> ```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
> require "resend"
>
> Resend.api_key = ENV.fetch("RESEND_API_KEY")
>
> Resend::Automations::Runs.get(
>   "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd",
>   "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
> )
> ```
>
> ```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
> package main
>
> import (
> 	"os"
>
> 	"github.com/resend/resend-go/v4"
> )
>
> func main() {
> 	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))
>
> 	client.Automations.GetRun(
> 		"c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd",
> 		"a1b2c3d4-e5f6-7890-abcd-ef1234567890",
> 	)
> }
> ```
>
> ```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
> use resend_rs::{Resend, Result};
>
> #[tokio::main]
> async fn main() -> Result<()> {
>   let api_key = std::env::var("RESEND_API_KEY")
>     .ok()
>     .filter(|key| !key.trim().is_empty())
>     .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
>   let resend = Resend::new(api_key.trim());
>
>   let _run = resend
>     .automations
>     .get_run(
>       "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd",
>       "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
>     )
>     .await?;
>
>   Ok(())
> }
> ```
>
> ```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
> import com.resend.*;
> import com.resend.services.automations.model.AutomationRun;
> import com.resend.services.automations.model.GetAutomationRunOptions;
>
> Resend resend = new Resend(
>         System.getenv("RESEND_API_KEY"));
>
> AutomationRun data = resend.automations().getRun(
>         GetAutomationRunOptions.builder()
>                 .automationId("c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd")
>                 .runId("a1b2c3d4-e5f6-7890-abcd-ef1234567890")
>                 .build()
> );
> ```
>
> ```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
> using Resend;
>
> var apiKey = Environment.GetEnvironmentVariable(
>     "RESEND_API_KEY" );
> IResend resend = ResendClient.Create( apiKey );
>
> var resp = await resend.AutomationRunRetrieveAsync(
>     new Guid( "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd" ),
>     new Guid( "a1b2c3d4-e5f6-7890-abcd-ef1234567890" )
> );
> Console.WriteLine( "Status={0}", resp.Content.Status );
> ```
>
> ```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
> curl -X GET 'https://api.resend.com/automations/c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd/runs/a1b2c3d4-e5f6-7890-abcd-ef1234567890' \
>      -H "Authorization: Bearer $RESEND_API_KEY"
> ```
>
> ```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
> resend automations runs get --automation-id c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd --run-id a1b2c3d4-e5f6-7890-abcd-ef1234567890
> ```
>
> Response:
>
> ```json theme={"theme":{"light":"github-light","dark":"vesper"}}
> {
>   "object": "automation_run",
>   "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
>   "status": "completed",
>   "started_at": "2026-10-01 12:00:00.000000+00",
>   "completed_at": "2026-10-01 12:05:00.000000+00",
>   "created_at": "2026-10-01 12:00:00.000000+00",
>   "steps": [
>     {
>       "key": "start",
>       "type": "trigger",
>       "status": "completed",
>       "started_at": "2026-10-01 12:00:00.000000+00",
>       "completed_at": "2026-10-01 12:00:01.000000+00",
>       "output": null,
>       "error": null
>     },
>     {
>       "key": "welcome",
>       "type": "send_email",
>       "status": "completed",
>       "started_at": "2026-10-01 12:00:01.000000+00",
>       "completed_at": "2026-10-01 12:00:02.000000+00",
>       "output": {
>         "to": "user@example.com",
>         "email_id": "6278820d-2421-42d0-85f0-80e9e28c1c69",
>         "template": {
>           "id": "caa9851e-e7bf-4a50-a408-56024edc19c0",
>           "variables": null
>         }
>       },
>       "error": null
>     }
>   ]
> }
> ```
>
> Each step in the response includes:
>
> | Field | Description |
> | - | - |
> | `key` | The unique key of the step in the automation graph |
> | `type` | The step type (e.g., `trigger`, `send_email`, `delay`) |
> | `status` | The step's execution status |
> | `started_at` | When the step started executing |
> | `completed_at` | When the step finished |
> | `output` | Output data from the step (if any) |
> | `error` | Error details if the step failed |

View the [Retrieve Automation Run API reference](https://resend.com/docs/api-reference/automations/get-automation-run.md) for more details.

## Debugging failed runs

> [tab] Using the dashboard
>
> Go to the **Runs** tab and click on a run to view the details.
>
> ![Automation Run Failed](https://mintcdn.com/resend/ePnINhGLisYSJsWT/images/automations-run-failed.png?fit=max\&auto=format\&n=ePnINhGLisYSJsWT\&q=85\&s=adf5c604c5000f28f85a65b7f2bcf82e)

> [tab] Using the API
>
> Get the details of a specific failed run:
>
> ```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
> import { Resend } from 'resend';
>
> const resend = new Resend(process.env.RESEND_API_KEY);
>
> const { data, error } = await resend.automations.runs.get({
>   automationId: 'c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd',
>   runId: 'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
> });
> ```
>
> ```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
> $resend = Resend::client(getenv('RESEND_API_KEY'));
>
> $resend->automations->runs->get(
>   'c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd',
>   'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
> );
> ```
>
> ```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
> import os
> import resend
>
> resend.api_key = os.environ["RESEND_API_KEY"]
>
> resend.Automations.Runs.get(
>   "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd",
>   "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
> )
> ```
>
> ```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
> require "resend"
>
> Resend.api_key = ENV.fetch("RESEND_API_KEY")
>
> Resend::Automations::Runs.get(
>   "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd",
>   "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
> )
> ```
>
> ```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
> package main
>
> import (
> 	"os"
>
> 	"github.com/resend/resend-go/v4"
> )
>
> func main() {
> 	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))
>
> 	client.Automations.GetRun(
> 		"c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd",
> 		"a1b2c3d4-e5f6-7890-abcd-ef1234567890",
> 	)
> }
> ```
>
> ```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
> use resend_rs::{Resend, Result};
>
> #[tokio::main]
> async fn main() -> Result<()> {
>   let api_key = std::env::var("RESEND_API_KEY")
>     .ok()
>     .filter(|key| !key.trim().is_empty())
>     .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
>   let resend = Resend::new(api_key.trim());
>
>   let _run = resend
>     .automations
>     .get_run(
>       "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd",
>       "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
>     )
>     .await?;
>
>   Ok(())
> }
> ```
>
> ```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
> import com.resend.*;
> import com.resend.services.automations.model.AutomationRun;
> import com.resend.services.automations.model.GetAutomationRunOptions;
>
> Resend resend = new Resend(
>         System.getenv("RESEND_API_KEY"));
>
> AutomationRun data = resend.automations().getRun(
>         GetAutomationRunOptions.builder()
>                 .automationId("c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd")
>                 .runId("a1b2c3d4-e5f6-7890-abcd-ef1234567890")
>                 .build()
> );
> ```
>
> ```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
> using Resend;
>
> var apiKey = Environment.GetEnvironmentVariable(
>     "RESEND_API_KEY" );
> IResend resend = ResendClient.Create( apiKey );
>
> var resp = await resend.AutomationRunRetrieveAsync(
>     new Guid( "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd" ),
>     new Guid( "a1b2c3d4-e5f6-7890-abcd-ef1234567890" )
> );
> Console.WriteLine( "Status={0}", resp.Content.Status );
> ```
>
> ```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
> curl -X GET 'https://api.resend.com/automations/c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd/runs/a1b2c3d4-e5f6-7890-abcd-ef1234567890' \
>      -H "Authorization: Bearer $RESEND_API_KEY"
> ```
>
> ```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
> resend automations runs get --automation-id c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd --run-id a1b2c3d4-e5f6-7890-abcd-ef1234567890
> ```

When a run fails, use the step-level details to identify the issue:

1. **List failed runs:** Filter runs by `status=failed` to find problematic executions. Each one has a `status_reason` with the error code of the step that failed.
2. **Retrieve the run:** Get the full run details including the `steps` array.
3. **Find the failed step:** Look for the step with a `failed` status.
4. **Check the error:** The `error` field on the failed step contains details about what went wrong.

Common failure scenarios:

* **Condition error:** A referenced field may not exist in the event payload. See [Condition](https://resend.com/docs/dashboard/automations/condition.md) for how conditions are evaluated.
* **Wait for event timeout:** The expected event was not received within the timeout window.
* **Send email failed:** The template may not be published, or the sender address may not be verified.

If the step failed with an `internal_error`, you can [retry the run](#retrying-a-run). Otherwise, fix the Automation and send the event again.

## Cancelling a run

Cancel a single run to skip its remaining steps, for example when the same event triggered a duplicate run. Emails the run already sent are not affected, and the Automation stays enabled. Only a `running` or `quota_exceeded` run can be cancelled, and the dashboard cancels `running` runs only. A run that's `completed`, `failed`, or `skipped` can't be cancelled.

> [tab] Using the dashboard
>
> In the runs list, click the **Run actions** button on a `running` run and select **Cancel run**. Type `CANCEL` to confirm.

> [tab] Using the API
>
> Cancel a run programmatically:
>
> ```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
> import { Resend } from 'resend';
>
> const resend = new Resend(process.env.RESEND_API_KEY);
>
> const { data, error } = await resend.automations.runs.cancel({
>   automationId: 'c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd',
>   runId: 'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
> });
> ```
>
> ```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
> curl -X POST 'https://api.resend.com/automations/c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd/runs/a1b2c3d4-e5f6-7890-abcd-ef1234567890/cancel' \
>      -H "Authorization: Bearer $RESEND_API_KEY"
> ```

View the [Cancel Automation Run API reference](https://resend.com/docs/api-reference/automations/cancel-automation-run.md) for more details.

## Retrying a run

Retry a `quota_exceeded` run, or a run that failed with an `internal_error` in the last 30 days, without sending the event again. A `quota_exceeded` run resumes and keeps its ID. A `failed` run is retried as a new run with a new ID, and the failed run stays `failed`. See the [Retry Automation Run API reference](https://resend.com/docs/api-reference/automations/retry-automation-run.md) for every limit.

> [tab] Using the dashboard
>
> In the runs list, click the **Run actions** button on a `failed` or `quota_exceeded` run and select **Retry run**. The option only shows when the run can be retried. A retried `failed` run links to its new run, which has a **Retry** tag.

> [tab] Using the API
>
> Retry a run programmatically:
>
> ```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
> import { Resend } from 'resend';
>
> const resend = new Resend(process.env.RESEND_API_KEY);
>
> const { data, error } = await resend.automations.runs.retry({
>   automationId: 'c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd',
>   runId: 'a1b2c3d4-e5f6-7890-abcd-ef1234567890',
> });
> ```
>
> ```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
> curl -X POST 'https://api.resend.com/automations/c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd/runs/a1b2c3d4-e5f6-7890-abcd-ef1234567890/retry' \
>      -H "Authorization: Bearer $RESEND_API_KEY"
> ```
>
> For a `failed` run, `id` is the new run's ID. For a `quota_exceeded` run, it's the same ID.

## Stopping an Automation

> [tab] Using the dashboard
>
> Click **Stop** and choose:
>
> * **Stop now** to cancel the runs in progress.
> * **Stop new runs** to let the runs in progress finish. The Automation is `draining` until the last run finishes. To cancel those runs early, click **Stop now**.
>
> Either way, no new runs start and the Automation's `quota_exceeded` runs are cancelled.
>
> ![Automation Run Stop](https://mintcdn.com/resend/ePnINhGLisYSJsWT/images/automations-run-stop.png?fit=max\&auto=format\&n=ePnINhGLisYSJsWT\&q=85\&s=8b4eb6acb320dc5960c037d327cd5fb8)

> [tab] Using the API
>
> Stop an Automation programmatically:
>
> ```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
> import { Resend } from 'resend';
>
> const resend = new Resend(process.env.RESEND_API_KEY);
>
> const { data, error } = await resend.automations.stop(
>   'c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd',
> );
> ```
>
> ```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
> $resend = Resend::client(getenv('RESEND_API_KEY'));
>
> $resend->automations->stop('c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd');
> ```
>
> ```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
> import os
> import resend
>
> resend.api_key = os.environ["RESEND_API_KEY"]
>
> resend.Automations.stop("c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd")
> ```
>
> ```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
> require "resend"
>
> Resend.api_key = ENV.fetch("RESEND_API_KEY")
>
> Resend::Automations.stop("c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd")
> ```
>
> ```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
> package main
>
> import (
> 	"os"
>
> 	"github.com/resend/resend-go/v4"
> )
>
> func main() {
> 	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))
>
> 	client.Automations.Stop("c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd")
> }
> ```
>
> ```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
> use resend_rs::{Resend, Result};
>
> #[tokio::main]
> async fn main() -> Result<()> {
>   let api_key = std::env::var("RESEND_API_KEY")
>     .ok()
>     .filter(|key| !key.trim().is_empty())
>     .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
>   let resend = Resend::new(api_key.trim());
>
>   let _automation = resend
>     .automations
>     .stop("c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd")
>     .await?;
>
>   Ok(())
> }
> ```
>
> ```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
> import com.resend.*;
> import com.resend.services.automations.model.StopAutomationResponseSuccess;
>
> Resend resend = new Resend(
>         System.getenv("RESEND_API_KEY"));
>
> StopAutomationResponseSuccess data = resend.automations().stop("c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd");
> ```
>
> ```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
> using Resend;
>
> var apiKey = Environment.GetEnvironmentVariable(
>     "RESEND_API_KEY" );
> IResend resend = ResendClient.Create( apiKey );
>
> var resp = await resend.AutomationStopAsync( new Guid( "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd" ) );
> Console.WriteLine( "Status={0}", resp.Content.Status );
> ```
>
> ```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
> curl -X POST 'https://api.resend.com/automations/c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd/stop' \
>      -H "Authorization: Bearer $RESEND_API_KEY"
> ```
>
> ```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
> resend automations stop c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd
> ```
>
> > [!NOTE]
> >
> > Stopping an Automation prevents new runs from being created.
> >
> > By default, it also cancels the runs in progress. To let them finish, set `drain` to `true` (see [Stop Automation](https://resend.com/docs/api-reference/automations/stop-automation.md)). The `quota_exceeded` runs are cancelled in both cases. To cancel a single run instead, see [Cancelling a run](#cancelling-a-run).

View the [Stop Automation API reference](https://resend.com/docs/api-reference/automations/stop-automation.md) for more details.

## Viewing Metrics

In the dashboard, you can view overall metrics for any Automation. In the **Observability** panel for any Automation, select **Metrics**.

![Automation Runs Metrics](https://mintcdn.com/resend/HwMhsRC0UaHCUVdg/images/automations-runs-metrics.png?fit=max\&auto=format\&n=HwMhsRC0UaHCUVdg\&q=85\&s=c94ad9540f4cc11e09a67258b26745cf)

The API does not support fetching metrics for an Automation.
