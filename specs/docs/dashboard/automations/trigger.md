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

# Trigger

> Start your Automations based on custom events.

A trigger is the first step in every Automation. It defines which event will start the Automation when received.

When your application sends an event to Resend, every active Automation with a matching trigger will execute its workflow for that contact.

## How it works

> [tab] Using the dashboard
>
> The trigger is the first node in the editor.
>
> ![Add Trigger to Automation](https://mintcdn.com/resend/ePnINhGLisYSJsWT/images/automations-trigger.png?fit=max\&auto=format\&n=ePnINhGLisYSJsWT\&q=85\&s=1249bd18fbe832abb5b3ea0ecfe2b7ed)
>
> Choose an existing [custom event](https://resend.com/docs/dashboard/automations/custom-events.md) or type a new event name.
>
> ![Add Custom Event](https://mintcdn.com/resend/ePnINhGLisYSJsWT/images/automations-custom-event.png?fit=max\&auto=format\&n=ePnINhGLisYSJsWT\&q=85\&s=4e5b189cb756d8ca5a468746dac901a0)

> [tab] Using the API
>
> When creating an Automation via the API, the trigger is defined as the first item in the `steps` array with `type: 'trigger'`.
>
> ```ts Node.js {8-12} theme={"theme":{"light":"github-light","dark":"vesper"}}
> import { Resend } from 'resend';
>
> const resend = new Resend(process.env.RESEND_API_KEY);
>
> const { data, error } = await resend.automations.create({
>   name: 'Welcome series',
>   steps: [
>     {
>       key: 'start',
>       type: 'trigger',
>       config: { eventName: 'user.created' },
>     },
>   ],
>   connections: [],
> });
> ```
>
> ```php PHP {6-10} theme={"theme":{"light":"github-light","dark":"vesper"}}
> $resend = Resend::client(getenv('RESEND_API_KEY'));
>
> $resend->automations->create([
>   'name' => 'Welcome series',
>   'steps' => [
>     [
>       'key' => 'start',
>       'type' => 'trigger',
>       'config' => ['event_name' => 'user.created'],
>     ],
>   ],
>   'connections' => [],
> ]);
> ```
>
> ```python Python {9-13} theme={"theme":{"light":"github-light","dark":"vesper"}}
> import os
> import resend
>
> resend.api_key = os.environ["RESEND_API_KEY"]
>
> params: resend.Automations.CreateParams = {
>   "name": "Welcome series",
>   "steps": [
>     {
>       "key": "start",
>       "type": "trigger",
>       "config": {"event_name": "user.created"},
>     },
>   ],
>   "connections": [],
> }
>
> resend.Automations.create(params)
> ```
>
> ```ruby Ruby {8-12} theme={"theme":{"light":"github-light","dark":"vesper"}}
> require "resend"
>
> Resend.api_key = ENV.fetch("RESEND_API_KEY")
>
> params = {
>   name: "Welcome series",
>   steps: [
>     {
>       key: "start",
>       type: "trigger",
>       config: { event_name: "user.created" },
>     },
>   ],
>   connections: [],
> }
>
> Resend::Automations.create(params)
> ```
>
> ```go Go {15-21} theme={"theme":{"light":"github-light","dark":"vesper"}}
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
> 	params := &resend.CreateAutomationRequest{
> 		Name: "Welcome series",
> 		Steps: []resend.AutomationStep{
> 			{
> 				Key:  "start",
> 				Type: resend.AutomationStepTypeTrigger,
> 				Config: map[string]any{
> 					"event_name": "user.created",
> 				},
> 			},
> 		},
> 		Connections: []resend.AutomationConnection{},
> 	}
>
> 	client.Automations.Create(params)
> }
> ```
>
> ```rust Rust {15-20} theme={"theme":{"light":"github-light","dark":"vesper"}}
> use resend_rs::{
>   types::{AutomationStatus, CreateAutomationOptions, Step, TriggerStepConfig},
>   Resend, Result,
> };
>
> #[tokio::main]
> async fn main() -> Result<()> {
>   let api_key = std::env::var("RESEND_API_KEY")
>     .ok()
>     .filter(|key| !key.trim().is_empty())
>     .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
>   let resend = Resend::new(api_key.trim());
>
>   let opts = CreateAutomationOptions {
>     name: "Welcome series".to_owned(),
>     steps: vec![Step::Trigger {
>       key: "start".to_owned(),
>       config: TriggerStepConfig {
>         event_name: "user.created".to_owned(),
>       },
>     }],
>     connections: vec![],
>     status: AutomationStatus::Disabled,
>   };
>   let _automation = resend.automations.create(opts).await?;
>
>   Ok(())
> }
> ```
>
> ```java Java {14-18} theme={"theme":{"light":"github-light","dark":"vesper"}}
> import com.resend.*;
> import com.resend.core.exception.ResendException;
> import com.resend.services.automations.model.AutomationStep;
> import com.resend.services.automations.model.CreateAutomationOptions;
> import com.resend.services.automations.model.CreateAutomationResponseSuccess;
>
> public class Main {
>     public static void main(String[] args) throws ResendException {
>         Resend resend = new Resend(
>                 System.getenv("RESEND_API_KEY"));
>
>         CreateAutomationOptions options = CreateAutomationOptions.builder()
>                 .name("Welcome series")
>                 .steps(
>                     AutomationStep.trigger("start")
>                         .eventName("user.created")
>                         .build()
>                 )
>                 .build();
>
>         CreateAutomationResponseSuccess data = resend.automations().create(options);
>     }
> }
> ```
>
> ```csharp .NET {8,15} theme={"theme":{"light":"github-light","dark":"vesper"}}
> using Resend;
> using System.Text.Json;
>
> var apiKey = Environment.GetEnvironmentVariable(
>     "RESEND_API_KEY" );
> IResend resend = ResendClient.Create( apiKey );
>
> var startConfig = JsonSerializer.SerializeToElement( new { event_name = "user.created" } );
>
> var resp = await resend.AutomationCreateAsync( new AutomationCreateData()
> {
>     Name = "Welcome series",
>     Steps = new List<AutomationStepData>
>     {
>         new AutomationStepData { Ref = "start", Type = "trigger", Config = startConfig },
>     },
>     Connections = new List<AutomationEdge>(),
> } );
> ```
>
> ```bash cURL {6-10} theme={"theme":{"light":"github-light","dark":"vesper"}}
> curl -X POST 'https://api.resend.com/automations' \
>      -H "Authorization: Bearer $RESEND_API_KEY" \
>      -H 'Content-Type: application/json' \
>      -d '{
>   "name": "Welcome series",
>   "steps": [{
>     "key": "start",
>     "type": "trigger",
>     "config": { "event_name": "user.created" }
>   }],
>   "connections": []
> }'
> ```
>
> ```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
> resend automations create --name "Welcome series" --file ./automation.json
> ```

> [!WARNING]
>
> Event names cannot start with the `resend:` prefix, which is reserved for
> system events.

## Identifying contacts

When sending an event to trigger an Automation, you must identify the contact using either a `contact_id` or an `email` address.

> [tab] Using contact ID
>
> Use a contact ID when you already have the [Contact](https://resend.com/docs/dashboard/contacts/introduction.md) stored:
>
> ```ts Node.js {7} theme={"theme":{"light":"github-light","dark":"vesper"}}
> import { Resend } from 'resend';
>
> const resend = new Resend(process.env.RESEND_API_KEY);
>
> const { data, error } = await resend.events.send({
>   event: 'user.created',
>   contactId: '26e2b838-bf6d-4515-b6a7-17525b12b05a',
>   payload: {
>     plan: 'pro',
>   },
> });
> ```
>
> ```php PHP {5} theme={"theme":{"light":"github-light","dark":"vesper"}}
> $resend = Resend::client(getenv('RESEND_API_KEY'));
>
> $resend->events->send([
>   'event' => 'user.created',
>   'contact_id' => '26e2b838-bf6d-4515-b6a7-17525b12b05a',
>   'payload' => ['plan' => 'pro'],
> ]);
> ```
>
> ```python Python {8} theme={"theme":{"light":"github-light","dark":"vesper"}}
> import os
> import resend
>
> resend.api_key = os.environ["RESEND_API_KEY"]
>
> params: resend.Events.SendParams = {
>   "event": "user.created",
>   "contact_id": "26e2b838-bf6d-4515-b6a7-17525b12b05a",
>   "payload": {"plan": "pro"},
> }
>
> resend.Events.send(params)
> ```
>
> ```ruby Ruby {7} theme={"theme":{"light":"github-light","dark":"vesper"}}
> require "resend"
>
> Resend.api_key = ENV.fetch("RESEND_API_KEY")
>
> params = {
>   event: "user.created",
>   contact_id: "26e2b838-bf6d-4515-b6a7-17525b12b05a",
>   payload: { plan: "pro" },
> }
>
> Resend::Events.send(params)
> ```
>
> ```go Go {14} theme={"theme":{"light":"github-light","dark":"vesper"}}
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
> 	client.Events.Send(&resend.SendEventRequest{
> 		Event:     "user.created",
> 		ContactId: "26e2b838-bf6d-4515-b6a7-17525b12b05a",
> 		Payload: map[string]any{
> 			"plan": "pro",
> 		},
> 	})
> }
> ```
>
> ```rust Rust {19-21} theme={"theme":{"light":"github-light","dark":"vesper"}}
> use resend_rs::{
>   json,
>   types::{ContactIdOrEmail, SendEventOptions},
>   Resend, Result,
> };
>
> #[tokio::main]
> async fn main() -> Result<()> {
>   let api_key = std::env::var("RESEND_API_KEY")
>     .ok()
>     .filter(|key| !key.trim().is_empty())
>     .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
>   let resend = Resend::new(api_key.trim());
>
>   let _event = resend
>     .events
>     .send(SendEventOptions {
>       event: "user.created".to_owned(),
>       contact_id_or_email: ContactIdOrEmail::ContactId(
>         "26e2b838-bf6d-4515-b6a7-17525b12b05a".to_owned(),
>       ),
>       payload: json!({ "plan": "pro" }),
>     })
>     .await?;
>
>   Ok(())
> }
> ```
>
> ```java Java {11} theme={"theme":{"light":"github-light","dark":"vesper"}}
> import com.resend.*;
> import com.resend.core.exception.ResendException;
> import com.resend.services.events.model.*;
>
> public class Main {
>     public static void main(String[] args) throws ResendException {
>         Resend resend = new Resend(
>                 System.getenv("RESEND_API_KEY"));
>
>         SendEventOptions params = SendEventOptions.builder()
>                 .event("user.created")
>                 .contactId("26e2b838-bf6d-4515-b6a7-17525b12b05a")
>                 .addPayload("plan", "pro")
>                 .build();
>
>         SendEventResponseSuccess data = resend.events().send(params);
>     }
> }
> ```
>
> ```csharp .NET {13} theme={"theme":{"light":"github-light","dark":"vesper"}}
> using Resend;
> using System.Text.Json;
>
> var apiKey = Environment.GetEnvironmentVariable(
>     "RESEND_API_KEY" );
> IResend resend = ResendClient.Create( apiKey );
>
> var payload = JsonSerializer.SerializeToElement( new { plan = "pro" } );
>
> var resp = await resend.EventSendAsync( new EventSendData()
> {
>     Event = "user.created",
>     ContactId = new Guid( "26e2b838-bf6d-4515-b6a7-17525b12b05a" ),
>     Payload = payload,
> } );
> ```
>
> ```bash cURL {6} theme={"theme":{"light":"github-light","dark":"vesper"}}
> curl -X POST 'https://api.resend.com/events/send' \
>      -H "Authorization: Bearer $RESEND_API_KEY" \
>      -H 'Content-Type: application/json' \
>      -d '{
>   "event": "user.created",
>   "contact_id": "26e2b838-bf6d-4515-b6a7-17525b12b05a",
>   "payload": {
>     "plan": "pro"
>   }
> }'
> ```
>
> ```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
> resend events send \
>   --event user.created \
>   --contact-id 26e2b838-bf6d-4515-b6a7-17525b12b05a \
>   --payload '{"plan":"pro"}'
> ```

> [tab] Using email address
>
> Use an email address to trigger the Automation. If no contact with the provided email exists in your Audience, Resend will automatically create one when the run starts.
>
> ```ts Node.js {7} theme={"theme":{"light":"github-light","dark":"vesper"}}
> import { Resend } from 'resend';
>
> const resend = new Resend(process.env.RESEND_API_KEY);
>
> const { data, error } = await resend.events.send({
>   event: 'user.created',
>   email: 'user@example.com',
>   payload: {
>     plan: 'pro',
>   },
> });
> ```
>
> ```php PHP {5} theme={"theme":{"light":"github-light","dark":"vesper"}}
> $resend = Resend::client(getenv('RESEND_API_KEY'));
>
> $resend->events->send([
>   'event' => 'user.created',
>   'email' => 'user@example.com',
>   'payload' => ['plan' => 'pro'],
> ]);
> ```
>
> ```python Python {8} theme={"theme":{"light":"github-light","dark":"vesper"}}
> import os
> import resend
>
> resend.api_key = os.environ["RESEND_API_KEY"]
>
> params: resend.Events.SendParams = {
>   "event": "user.created",
>   "email": "user@example.com",
>   "payload": {"plan": "pro"},
> }
>
> resend.Events.send(params)
> ```
>
> ```ruby Ruby {7} theme={"theme":{"light":"github-light","dark":"vesper"}}
> require "resend"
>
> Resend.api_key = ENV.fetch("RESEND_API_KEY")
>
> params = {
>   event: "user.created",
>   email: "user@example.com",
>   payload: { plan: "pro" },
> }
>
> Resend::Events.send(params)
> ```
>
> ```go Go {14} theme={"theme":{"light":"github-light","dark":"vesper"}}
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
> 	client.Events.Send(&resend.SendEventRequest{
> 		Event: "user.created",
> 		Email: "user@example.com",
> 		Payload: map[string]any{
> 			"plan": "pro",
> 		},
> 	})
> }
> ```
>
> ```rust Rust {19} theme={"theme":{"light":"github-light","dark":"vesper"}}
> use resend_rs::{
>   json,
>   types::{ContactIdOrEmail, SendEventOptions},
>   Resend, Result,
> };
>
> #[tokio::main]
> async fn main() -> Result<()> {
>   let api_key = std::env::var("RESEND_API_KEY")
>     .ok()
>     .filter(|key| !key.trim().is_empty())
>     .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
>   let resend = Resend::new(api_key.trim());
>
>   let _event = resend
>     .events
>     .send(SendEventOptions {
>       event: "user.created".to_owned(),
>       contact_id_or_email: ContactIdOrEmail::Email("user@example.com".to_owned()),
>       payload: json!({ "plan": "pro" }),
>     })
>     .await?;
>
>   Ok(())
> }
> ```
>
> ```java Java {11} theme={"theme":{"light":"github-light","dark":"vesper"}}
> import com.resend.*;
> import com.resend.core.exception.ResendException;
> import com.resend.services.events.model.*;
>
> public class Main {
>     public static void main(String[] args) throws ResendException {
>         Resend resend = new Resend(
>                 System.getenv("RESEND_API_KEY"));
>
>         SendEventOptions params = SendEventOptions.builder()
>                 .event("user.created")
>                 .email("user@example.com")
>                 .addPayload("plan", "pro")
>                 .build();
>
>         SendEventResponseSuccess data = resend.events().send(params);
>     }
> }
> ```
>
> ```csharp .NET {13} theme={"theme":{"light":"github-light","dark":"vesper"}}
> using Resend;
> using System.Text.Json;
>
> var apiKey = Environment.GetEnvironmentVariable(
>     "RESEND_API_KEY" );
> IResend resend = ResendClient.Create( apiKey );
>
> var payload = JsonSerializer.SerializeToElement( new { plan = "pro" } );
>
> var resp = await resend.EventSendAsync( new EventSendData()
> {
>     Event = "user.created",
>     Email = "user@example.com",
>     Payload = payload,
> } );
> ```
>
> ```bash cURL {6} theme={"theme":{"light":"github-light","dark":"vesper"}}
> curl -X POST 'https://api.resend.com/events/send' \
>      -H "Authorization: Bearer $RESEND_API_KEY" \
>      -H 'Content-Type: application/json' \
>      -d '{
>   "event": "user.created",
>   "email": "user@example.com",
>   "payload": {
>     "plan": "pro"
>   }
> }'
> ```
>
> ```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
> resend events send \
>   --event user.created \
>   --email user@example.com \
>   --payload '{"plan":"pro"}'
> ```

## Event payload

Include a `payload` object with your event to pass data into the Automation. Later steps read each field as `event.<field>`, with no `payload.` prefix. For example, `amount` below is `{ "var": "event.amount" }`.

```ts Node.js {8-12} theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.events.send({
  event: 'payment.failed',
  contactId: 'e169aa45-1ecf-4183-9955-b1499d5701d3',
  payload: {
    amount: 49.99,
    currency: 'USD',
    retryDate: '2026-11-01',
  },
});
```

```php PHP {6-10} theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$resend->events->send([
  'event' => 'payment.failed',
  'contact_id' => 'e169aa45-1ecf-4183-9955-b1499d5701d3',
  'payload' => [
    'amount' => 49.99,
    'currency' => 'USD',
    'retryDate' => '2026-11-01',
  ],
]);
```

```python Python {9-13} theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

params: resend.Events.SendParams = {
  "event": "payment.failed",
  "contact_id": "e169aa45-1ecf-4183-9955-b1499d5701d3",
  "payload": {
    "amount": 49.99,
    "currency": "USD",
    "retryDate": "2026-11-01",
  },
}

resend.Events.send(params)
```

```ruby Ruby {8-12} theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

params = {
  event: "payment.failed",
  contact_id: "e169aa45-1ecf-4183-9955-b1499d5701d3",
  payload: {
    amount: 49.99,
    currency: "USD",
    retryDate: "2026-11-01",
  },
}

Resend::Events.send(params)
```

```go Go {15-19} theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	client.Events.Send(&resend.SendEventRequest{
		Event:     "payment.failed",
		ContactId: "e169aa45-1ecf-4183-9955-b1499d5701d3",
		Payload: map[string]any{
			"amount":    49.99,
			"currency":  "USD",
			"retryDate": "2026-11-01",
		},
	})
}
```

```rust Rust {22-26} theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::{
  json,
  types::{ContactIdOrEmail, SendEventOptions},
  Resend, Result,
};

#[tokio::main]
async fn main() -> Result<()> {
  let api_key = std::env::var("RESEND_API_KEY")
    .ok()
    .filter(|key| !key.trim().is_empty())
    .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
  let resend = Resend::new(api_key.trim());

  let _event = resend
    .events
    .send(SendEventOptions {
      event: "payment.failed".to_owned(),
      contact_id_or_email: ContactIdOrEmail::ContactId(
        "e169aa45-1ecf-4183-9955-b1499d5701d3".to_owned(),
      ),
      payload: json!({
        "amount": 49.99,
        "currency": "USD",
        "retryDate": "2026-11-01"
      }),
    })
    .await?;

  Ok(())
}
```

```java Java {12-14} theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.*;
import com.resend.core.exception.ResendException;
import com.resend.services.events.model.*;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        SendEventOptions params = SendEventOptions.builder()
                .event("payment.failed")
                .contactId("e169aa45-1ecf-4183-9955-b1499d5701d3")
                .addPayload("amount", 49.99)
                .addPayload("currency", "USD")
                .addPayload("retryDate", "2026-11-01")
                .build();

        SendEventResponseSuccess data = resend.events().send(params);
    }
}
```

```csharp .NET {8-13} theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;
using System.Text.Json;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

var payload = JsonSerializer.SerializeToElement( new
{
    amount = 49.99,
    currency = "USD",
    retryDate = "2026-11-01",
} );

var resp = await resend.EventSendAsync( new EventSendData()
{
    Event = "payment.failed",
    ContactId = new Guid( "e169aa45-1ecf-4183-9955-b1499d5701d3" ),
    Payload = payload,
} );
```

```bash cURL {7-11} theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/events/send' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json' \
     -d '{
  "event": "payment.failed",
  "contact_id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "payload": {
    "amount": 49.99,
    "currency": "USD",
    "retryDate": "2026-11-01"
  }
}'
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend events send \
  --event payment.failed \
  --contact-id e169aa45-1ecf-4183-9955-b1499d5701d3 \
  --payload '{"amount":49.99,"currency":"USD","retryDate":"2026-11-01"}'
```

In this example, you can use `event.amount`, `event.currency`, and `event.retryDate` in other automation [conditions](https://resend.com/docs/dashboard/automations/condition.md) and steps, or in email templates.

View the [Send Event API reference](https://resend.com/docs/api-reference/events/send-event.md) for the full endpoint specification.

## Avoid duplicate runs

If your application sends the same event twice, each request starts a new run, and the contact can get the same email twice. A duplicate can come from a job that retries after a timeout, a queue that redelivers a message, or a webhook that arrives twice.

To prevent duplicate runs, send an `Idempotency-Key` header with the event. If Resend accepted a request with the same key, event name, and contact in the last 24 hours, it returns that response and starts no runs. A failed request isn't stored, so you can retry it with the same key.

```ts Node.js {12,16} theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error, headers } = await resend.events.send(
  {
    event: 'order.created',
    email: 'user@example.com',
    payload: { orderId: '123' },
  },
  {
    idempotencyKey: 'order/123',
  },
);

const replayed = headers?.['idempotent-replayed'] === 'true';
```

```bash cURL {4} theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/events/send' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json' \
     -H 'Idempotency-Key: order/123' \
     -d '{
  "event": "order.created",
  "email": "user@example.com",
  "payload": {
    "orderId": "123"
  }
}'
```

Build the key from the record behind the event, like an order ID. A random key per request catches only network retries of that request. If your application builds the request again, for example in a retried job, it creates a new key and the duplicate starts new runs.

Keys are scoped to the event name and the contact (`contact_id` or `email`). You can reuse `order/123` for `order.shipped`, or for another contact on the same order. Resend doesn't compare the `payload`, so a retry with a changed `payload` still returns the first response.

Resend compares the `email` and `contact_id` case-insensitively, so `User@example.com` and `user@example.com` are the same contact. The same contact sent once by `contact_id` and once by `email` counts as two requests, so identify the contact the same way when you retry.

The response includes an `Idempotent-Replayed` header. It's `true` when Resend returns the stored response of an earlier request, and `false` when it processes the request. Header names are case-insensitive, and the Node.js SDK returns them in lowercase.

To let each contact through once, or once per window, no matter how many events your application sends, add a [Skip repeats](https://resend.com/docs/dashboard/automations/skip-repeats.md) step.

## Configuration

**config.event\_name** `string` *required*

The name of the event that triggers the automation.

```json theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "key": "start",
  "type": "trigger",
  "config": {
    "event_name": "user.created"
  }
}
```
