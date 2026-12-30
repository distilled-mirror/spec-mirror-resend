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

# Update automation

> Update an existing automation.

> [!NOTE]
>
> Provide at least one of `name`, `status`, or both `steps` and `connections`.
> When updating the workflow graph, `steps` and `connections` must be sent
> together.

## Path Parameters

The Automation ID.

## Body Parameters

**name** `string`

The name of the Automation.

**status** `string`

The status of the Automation. Possible values are `enabled` or `disabled`.
Setting `disabled` also cancels the Automation's runs in progress. Each run
stops when it reaches its next step. To let the runs in progress finish, use
[Stop Automation](https://resend.com/docs/api-reference/automations/stop-automation.md) with `drain` set
to `true`.

Setting `enabled` on a `disabled` or `draining` Automation publishes its
latest workflow (the unpublished draft, if any) and turns the Automation on. On
an Automation that's already `enabled`, it does nothing, and an unpublished
draft stays unpublished.

If the workflow fails validation, the API returns `422` with the name
`validation_error`. Nothing is published and the status doesn't change. The
`message` is one of:

* ``This automation has no steps to run. Send `steps` and `connections` in a PATCH request, then enable it.``
* ``This automation has no trigger step. Send `steps` and `connections` with a trigger, then enable it.``
* `Connect the trigger to at least one step.`
* `Step "<key>": <message>` for the first invalid step, such as a send email
  step whose template isn't published.

If the Automation changes while it's being enabled, the API returns `409` with
the name `resource_locked`. Retry the request.

**steps** `Step[]`

The steps that compose the Automation graph. Must be provided together with
`connections`. Sending `steps` and `connections` replaces the workflow,
including any unpublished draft. The graph of an `enabled` Automation can't be
updated: duplicate it and edit the copy, or disable the Automation first,
which cancels its runs in progress. See [Step
Properties](https://resend.com/docs/dashboard/automations/steps.md#step-properties) for full object
definition.

**connections** `Connection[]`

The connections between steps in the Automation graph. Must be provided
together with `steps`. See [Connection
Properties](https://resend.com/docs/dashboard/automations/connections.md#connection-properties) for full
object definition.

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.automations.update(
  'c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd',
  { status: 'enabled' },
);
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$resend->automations->update('c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd', [
  'status' => 'enabled',
]);
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

params: resend.Automations.UpdateParams = {
  "automation_id": "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd",
  "status": "enabled",
}

resend.Automations.update(params)
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

params = {
  automation_id: "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd",
  status: "enabled",
}

Resend::Automations.update(params)
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	params := &resend.UpdateAutomationRequest{
		Status: resend.AutomationStatusEnabled,
	}

	client.Automations.Update("c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd", params)
}
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::{
  types::{AutomationStatus, UpdateAutomationOptions},
  Resend, Result,
};

#[tokio::main]
async fn main() -> Result<()> {
  let api_key = std::env::var("RESEND_API_KEY")
    .ok()
    .filter(|key| !key.trim().is_empty())
    .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
  let resend = Resend::new(api_key.trim());

  let opts = UpdateAutomationOptions::new().with_status(AutomationStatus::Enabled);
  let _automation = resend
    .automations
    .update("c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd", opts)
    .await?;

  Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.core.exception.ResendException;
import com.resend.services.automations.model.AutomationStatus;
import com.resend.services.automations.model.UpdateAutomationOptions;
import com.resend.services.automations.model.UpdateAutomationResponseSuccess;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        UpdateAutomationOptions options = UpdateAutomationOptions.builder()
                .id("c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd")
                .status(AutomationStatus.ENABLED)
                .build();

        UpdateAutomationResponseSuccess response = resend.automations().update(options);
    }
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

var resp = await resend.AutomationUpdateAsync(
    new Guid( "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd" ),
    new AutomationUpdateData { Status = "enabled" }
);
Console.WriteLine( "AutomationId={0}", resp.Content );
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X PATCH 'https://api.resend.com/automations/c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json' \
     -d '{
  "status": "enabled"
}'
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend automations update c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd --status enabled
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "automation",
  "id": "c9b16d4f-ba6c-4e2e-b044-6bf4404e57fd"
}
```
