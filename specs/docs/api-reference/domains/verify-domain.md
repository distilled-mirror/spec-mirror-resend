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

# Verify domain

> Verify an existing domain.

> [!NOTE]
>
> Calling this API endpoint triggers an **asynchronous domain verification
> process**. Records that are already verified stay `verified` while the
> verification is in progress, so sending and receiving aren't interrupted.
> Records that aren't verified are marked as `pending`. If a verified record is
> no longer found, it's marked as `failed` once the verification times out.
> Since this request initiates the complete domain verification cycle, it will
> trigger `domain.updated` webhook events as the domain status changes during
> the verification process.

> [!NOTE]
>
> **Claimed a domain?** A [domain claim](https://resend.com/docs/dashboard/domains/claim.md) transfers the
> domain into your account as a brand-new domain with its own DKIM keys, so the
> previous account's DNS records can't be reused. After the claim is
> `completed`, fetch the domain with [Retrieve
> Domain](https://resend.com/docs/api-reference/domains/get-domain.md), update your DNS with the new DKIM
> record(s) it returns, then call this endpoint to verify it before sending or
> receiving email. See [DKIM
> records](https://resend.com/docs/dashboard/domains/manage-domains.md#what-are-dkim-records) for details.

## Path Parameters

The Domain ID.

## Body Parameters

Limit the check to specific records. The only supported value is `forge`: only
the Forge record is checked, and the other records keep their current status.
Requires [Forge](https://resend.com/docs/forge.md) to be enabled on the domain, otherwise the endpoint
responds with a `forge_not_enabled` error. When omitted, all records are
checked.

When verifying a Forge record, always pass `["forge"]` to verify only
its record and sending is never interrupted.

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.domains.verify(
  'd91cd9bd-1176-453e-8fc1-35364d380206',
  // Optional: verify only the Forge record
  // { scope: ['forge'] },
);
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$resend->domains->verify('d91cd9bd-1176-453e-8fc1-35364d380206');
// Optional: verify only the Forge record
// $resend->domains->verify('d91cd9bd-1176-453e-8fc1-35364d380206', ['scope' => ['forge']]);
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]
resend.Domains.verify(domain_id="d91cd9bd-1176-453e-8fc1-35364d380206")
# Optional: verify only the Forge record
# resend.Domains.verify(domain_id="d91cd9bd-1176-453e-8fc1-35364d380206", params={"scope": ["forge"]})
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

Resend::Domains.verify("d91cd9bd-1176-453e-8fc1-35364d380206")
# Optional: verify only the Forge record
# Resend::Domains.verify("d91cd9bd-1176-453e-8fc1-35364d380206", scope: ["forge"])
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	client.Domains.Verify("d91cd9bd-1176-453e-8fc1-35364d380206")
	// Optional: verify only the Forge record (also import "context")
	// client.Domains.VerifyWithOptions(context.Background(), "d91cd9bd-1176-453e-8fc1-35364d380206", &resend.VerifyDomainOptions{Scope: []resend.VerifyDomainScope{"forge"}})
}
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::{
  types::{VerifyDomainOptions, VerifyDomainScope},
  Resend, Result,
};

#[tokio::main]
async fn main() -> Result<()> {
  let api_key = std::env::var("RESEND_API_KEY")
    .ok()
    .filter(|key| !key.trim().is_empty())
    .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
  let resend = Resend::new(api_key.trim());

  let options = VerifyDomainOptions::new();
  // Optional: verify only the Forge record
  // let options = VerifyDomainOptions::new().with_scope([VerifyDomainScope::Forge]);

  resend
    .domains
    .verify("d91cd9bd-1176-453e-8fc1-35364d380206", options)
    .await?;

  Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.core.exception.ResendException;
import com.resend.services.domains.model.VerifyDomainOptions;
import com.resend.services.domains.model.VerifyDomainResponse;
import com.resend.services.domains.model.VerifyDomainScope;
import java.util.List;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        VerifyDomainResponse verified = resend.domains().verify("d91cd9bd-1176-453e-8fc1-35364d380206");
        // Optional: verify only the Forge record
        // resend.domains().verify("d91cd9bd-1176-453e-8fc1-35364d380206", VerifyDomainOptions.builder().scope(List.of(VerifyDomainScope.FORGE)).build());
    }
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

var resp = await resend.DomainVerifyAsync( new Guid( "d91cd9bd-1176-453e-8fc1-35364d380206" ) );
// Optional: verify only the Forge record
// await resend.DomainVerifyAsync( new Guid( "d91cd9bd-1176-453e-8fc1-35364d380206" ), new[] { DomainVerificationScope.Forge } );
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/domains/d91cd9bd-1176-453e-8fc1-35364d380206/verify' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json'
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend domains verify d91cd9bd-1176-453e-8fc1-35364d380206

# Optional: verify only the Forge record
# resend domains verify d91cd9bd-1176-453e-8fc1-35364d380206 --scope forge
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "domain",
  "id": "d91cd9bd-1176-453e-8fc1-35364d380206"
}
```
