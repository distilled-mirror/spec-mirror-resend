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

# Update event

> Update an existing event schema.

## Path Parameters

The event ID or name.

## Body Parameters

**schema** `object` *required*

The updated schema definition for the event payload. Must be an object with
flat key/type pairs, or `null` to clear the schema. Supported types: `string`,
`number`, `boolean`, `date`.

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.events.update('user.created', {
  schema: {
    plan: 'string',
    trial: 'boolean',
  },
});
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$resend->events->update('user.created', [
  'schema' => [
    'plan' => 'string',
    'trial' => 'boolean',
  ],
]);
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

params: resend.Events.UpdateParams = {
  "identifier": "user.created",
  "schema": {
    "plan": "string",
    "trial": "boolean",
  },
}

resend.Events.update(params)
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

params = {
  identifier: "user.created",
  schema: {
    plan: "string",
    trial: "boolean",
  },
}

Resend::Events.update(params)
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	params := &resend.UpdateEventRequest{
		Schema: map[string]string{
			"plan":  resend.EventSchemaTypeString,
			"trial": resend.EventSchemaTypeBoolean,
		},
	}

	client.Events.Update("user.created", params)
}
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::{json, types::UpdateEventOptions, Resend, Result};

#[tokio::main]
async fn main() -> Result<()> {
  let api_key = std::env::var("RESEND_API_KEY")
    .ok()
    .filter(|key| !key.trim().is_empty())
    .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
  let resend = Resend::new(api_key.trim());

  let opts = UpdateEventOptions {
    schema: json!({
      "plan": "string",
      "trial": "boolean",
    }),
  };

  let _event = resend.events.update("user.created", opts).await?;

  Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.core.exception.ResendException;
import com.resend.services.events.model.UpdateEventOptions;
import com.resend.services.events.model.UpdateEventResponseSuccess;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        UpdateEventOptions params = UpdateEventOptions.builder()
                .identifier("user.created")
                .addSchema("plan", "string")
                .addSchema("trial", "boolean")
                .build();

        UpdateEventResponseSuccess data = resend.events().update(params);
    }
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;
using System.Text.Json;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

var schema = JsonSerializer.SerializeToElement( new { plan = "string", trial = "boolean" } );

var resp = await resend.EventUpdateAsync( "user.created", new EventUpdateData { Schema = schema } );
Console.WriteLine( "EventId={0}", resp.Content );
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X PATCH 'https://api.resend.com/events/user.created' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json' \
     -d '{
  "schema": {
    "plan": "string",
    "trial": "boolean"
  }
}'
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend events update user.created --schema '{"plan":"string","trial":"boolean"}'
```

> [!NOTE]
>
> Successful updates return **200 OK** with the JSON body below.

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "event",
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```
