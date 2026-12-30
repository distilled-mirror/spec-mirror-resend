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

# Remove suppression

> Remove a single suppression by ID or email.

## Path Parameters

**suppression** `email | id` *required*

The Suppression ID or email address.

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.suppressions.remove(
  'e169aa45-1ecf-4183-9955-b1499d5701d3', // or: 'steve.wozniak@example.com'
);
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

// Remove by suppression id
$resend->suppressions->remove(
  'e169aa45-1ecf-4183-9955-b1499d5701d3'
);

// Remove by email
$resend->suppressions->remove(
  'steve.wozniak@example.com'
);
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

# Remove by suppression id
resend.Suppressions.remove("e169aa45-1ecf-4183-9955-b1499d5701d3")

# Remove by email
resend.Suppressions.remove("steve.wozniak@example.com")
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

# Remove by suppression id
Resend::Suppressions.remove("e169aa45-1ecf-4183-9955-b1499d5701d3")

# Remove by email
Resend::Suppressions.remove("steve.wozniak@example.com")
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	// Remove by suppression id
	client.Suppressions.Remove("e169aa45-1ecf-4183-9955-b1499d5701d3")

	// Remove by email
	client.Suppressions.Remove("steve.wozniak@example.com")
}
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::{Resend, Result};

#[tokio::main]
async fn main() -> Result<()> {
  let api_key = std::env::var("RESEND_API_KEY")
    .ok()
    .filter(|key| !key.trim().is_empty())
    .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
  let resend = Resend::new(api_key.trim());

  // Remove by suppression id
  let _data = resend
    .suppressions
    .remove("e169aa45-1ecf-4183-9955-b1499d5701d3")
    .await?;

  // Remove by email
  let _data = resend
    .suppressions
    .remove("steve.wozniak@example.com")
    .await?;

  Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.core.exception.ResendException;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        // Remove by suppression id
        resend.suppressions().remove("e169aa45-1ecf-4183-9955-b1499d5701d3");

        // Remove by email
        resend.suppressions().remove("steve.wozniak@example.com");
    }
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

// Remove by suppression id
await resend.SuppressionRemoveAsync( "e169aa45-1ecf-4183-9955-b1499d5701d3" );

// Remove by email
await resend.SuppressionRemoveAsync( "steve.wozniak@example.com" );
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
# Remove by suppression id
curl -X DELETE 'https://api.resend.com/suppressions/e169aa45-1ecf-4183-9955-b1499d5701d3' \
     -H "Authorization: Bearer $RESEND_API_KEY"

# Remove by email
curl -X DELETE 'https://api.resend.com/suppressions/steve.wozniak@example.com' \
     -H "Authorization: Bearer $RESEND_API_KEY"
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
# Remove by suppression id
resend suppressions delete e169aa45-1ecf-4183-9955-b1499d5701d3

# Remove by email
resend suppressions delete steve.wozniak@example.com
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "suppression",
  "id": "e169aa45-1ecf-4183-9955-b1499d5701d3",
  "deleted": true
}
```
