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

# Verify domain claim

> Trigger DNS verification for a domain claim.

> [!NOTE]
>
> Calling this endpoint starts an **asynchronous verification process**. Resend
> checks the claim's TXT record and runs ownership-safety checks before
> transferring the domain to your team. Add the TXT record returned by [Claim
> Domain](https://resend.com/docs/api-reference/domains/claim-domain.md) before calling this, then poll
> [Retrieve Domain Claim](https://resend.com/docs/api-reference/domains/get-domain-claim.md) to follow the
> `status`.

> [!NOTE]
>
> **After the claim completes:** the domain is transferred to your account as a
> brand-new domain with its own DomainKeys Identified Mail (DKIM) keys, so the
> previous account's DNS records can't be reused. Fetch it with [Retrieve
> Domain](https://resend.com/docs/api-reference/domains/get-domain.md), update your DNS with the new DKIM
> record(s), then run [Verify Domain](https://resend.com/docs/api-reference/domains/verify-domain.md) to
> finish setup before sending or receiving email. See [DKIM
> records](https://resend.com/docs/dashboard/domains/manage-domains.md#what-are-dkim-records) for details.

## Path Parameters

The placeholder Domain ID returned when the claim was created.

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.domains.claims.verify(
  'd91cd9bd-1176-453e-8fc1-35364d380206',
);
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$resend->domains->claims->verify(
  'd91cd9bd-1176-453e-8fc1-35364d380206'
);
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

resend.Domains.Claims.verify(domain_id="d91cd9bd-1176-453e-8fc1-35364d380206")
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

claim = Resend::Domains::Claims.verify("d91cd9bd-1176-453e-8fc1-35364d380206")
puts claim
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	client.DomainClaims.Verify("d91cd9bd-1176-453e-8fc1-35364d380206")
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

  let _data = resend
    .domains
    .verify_claim("d91cd9bd-1176-453e-8fc1-35364d380206")
    .await?;

  Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.core.exception.ResendException;
import com.resend.services.domains.model.DomainClaimResponseSuccess;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        DomainClaimResponseSuccess claim = resend.domains().claims()
                .verify("d91cd9bd-1176-453e-8fc1-35364d380206");
    }
}
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/domains/d91cd9bd-1176-453e-8fc1-35364d380206/claim/verify' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json'
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend domains claim verify d91cd9bd-1176-453e-8fc1-35364d380206
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "domain_claim",
  "id": "dacf4072-4119-4d88-932f-6c6126d3a9d1",
  "name": "example.com",
  "status": "pending",
  "domain_id": "d91cd9bd-1176-453e-8fc1-35364d380206",
  "region": "us-east-1",
  "record": {
    "type": "TXT",
    "name": "example.com",
    "value": "resend-domain-verification=3f8a1c2d4e5b6a7f8091a2b3c4d5e6f7",
    "ttl": "Auto"
  },
  "blocked_reason": null,
  "failure_reason": null,
  "created_at": "2026-06-16 17:12:02.059593+00",
  "expires_at": "2026-06-23 17:12:02.059593+00"
}
```
