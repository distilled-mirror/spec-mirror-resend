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

# Create API key

> Add a new API key to authenticate communications with Resend.

## Body Parameters

**name** `string` *required*

The API key name. Maximum 50 characters.

**permission** `full_access | sending_access`

The API key can have full access to Resend's API or be only restricted to send emails.

* `full_access`: Can create, delete, get, and update any resource.
* `sending_access`: Can only send emails. For Inboxes, it can call only [Reply to Thread Email](https://resend.com/docs/api-reference/inboxes/reply-thread-email.md), [Create Draft](https://resend.com/docs/api-reference/inboxes/create-draft.md) and [Send Draft](https://resend.com/docs/api-reference/inboxes/send-draft.md). [Forward Thread Email](https://resend.com/docs/api-reference/inboxes/forward-thread-email.md) needs `full_access`, because it must read a stored email and its attachments before it can send them to new recipients. A key restricted to a domain can use only the inboxes on that domain.

See more about the [difference in API key permissions](https://resend.com/docs/dashboard/api-keys/permissions.md).

Restrict an API key to send emails only from a specific domain. This is only
used when the `permission` is set to `sending_access`.

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.apiKeys.create({ name: 'Production' });
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$resend->apiKeys->create([
  'name' => 'Production'
]);
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

params: resend.ApiKeys.CreateParams = {
  "name": "Production",
}

resend.ApiKeys.create(params)
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

params = {
  name: "Production"
}
Resend::ApiKeys.create(params)
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))
	params := &resend.CreateApiKeyRequest{
		Name: "Production",
	}
	client.ApiKeys.Create(params)
}
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::{types::CreateApiKeyOptions, Resend, Result};

#[tokio::main]
async fn main() -> Result<()> {
  let api_key = std::env::var("RESEND_API_KEY")
    .ok()
    .filter(|key| !key.trim().is_empty())
    .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
  let resend = Resend::new(api_key.trim());

  let _api_key = resend
    .api_keys
    .create(CreateApiKeyOptions::new("Production"))
    .await?;

  Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.core.exception.ResendException;
import com.resend.services.apikeys.model.CreateApiKeyOptions;
import com.resend.services.apikeys.model.CreateApiKeyResponse;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        CreateApiKeyOptions params = CreateApiKeyOptions
                .builder()
                .name("Production").build();

        CreateApiKeyResponse apiKey = resend.apiKeys().create(params);
    }
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

var resp = await resend.ApiKeyCreateAsync( "Production" );
Console.WriteLine( "Token={0}", resp.Content.Token );
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/api-keys' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json' \
     -d $'{
  "name": "Production"
}'
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend api-keys create --name Production
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "id": "dacf4072-4119-4d88-932f-6202748ac7c8",
  "object": "api_key",
  "token": "re_c1tpEyD8_NKFusih9vKVQknRAQfmFcWCv"
}
```
