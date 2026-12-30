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

# Retrieve Domain Connect link

> Retrieve one-click DNS setup links for a domain.

Returns a [Domain Connect](https://www.domainconnect.org) link for a domain.
The link opens the domain's DNS provider, where the domain owner signs in and
approves the records Resend needs, so nobody copies DNS records by hand.

## Path Parameters

The Domain ID.

## Response

When Domain Connect can't set up the domain at its DNS provider, the response
has `supported: false` and no links.

When it does, `links` holds one link per purpose:

| Purpose | Description |
| - | - |
| `mail` | Adds the domain's DNS records. |
| `tracking` | Allows the SSL certificate for the domain's [tracking subdomain](https://resend.com/docs/dashboard/domains/tracking.md). Returned only when the domain has a tracking subdomain. |

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.domains.getConnectLink(
  'd91cd9bd-1176-453e-8fc1-35364d380206',
);
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$resend->domains->getConnectLink('d91cd9bd-1176-453e-8fc1-35364d380206');
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

resend.Domains.get_connect_link(domain_id="d91cd9bd-1176-453e-8fc1-35364d380206")
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

Resend::Domains.get_connect_link("d91cd9bd-1176-453e-8fc1-35364d380206")
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	client.Domains.GetConnectLink("d91cd9bd-1176-453e-8fc1-35364d380206")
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

  let _connect_link = resend
    .domains
    .get_connect_link("d91cd9bd-1176-453e-8fc1-35364d380206")
    .await?;

  Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.core.exception.ResendException;
import com.resend.services.domains.model.GetDomainConnectLinkResponse;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        GetDomainConnectLinkResponse connectLink = resend.domains().getConnectLink("d91cd9bd-1176-453e-8fc1-35364d380206");
    }
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

var resp = await resend.DomainConnectLinkRetrieveAsync( new Guid( "d91cd9bd-1176-453e-8fc1-35364d380206" ) );
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X GET 'https://api.resend.com/domains/d91cd9bd-1176-453e-8fc1-35364d380206/connect-link' \
     -H "Authorization: Bearer $RESEND_API_KEY"
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend domains connect-link d91cd9bd-1176-453e-8fc1-35364d380206
```

```json Supported theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "connect_link",
  "supported": true,
  "dns_provider": "cloudflare",
  "links": [
    {
      "purpose": "mail",
      "url": "https://dash.cloudflare.com/domainconnect/v2/domainTemplates/providers/resend.com/services/mail-send-and-receive-hybrid/apply?domain=example.com&..."
    }
  ]
}
```

```json Not supported theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "connect_link",
  "supported": false
}
```
