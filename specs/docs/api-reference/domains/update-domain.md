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

# Update domain

> Update an existing domain.

## Path Parameters

The Domain ID.

## Body Parameters

Track clicks within the body of each HTML email.

> [!NOTE]
>
> This setting is only applied if a `tracking_subdomain` is configured and verified.

Track the open rate of each email.

> [!NOTE]
>
> This setting is only applied if a `tracking_subdomain` is configured and verified.

Configure a custom subdomain for click and open tracking. For example, setting
`"links"` on domain `example.com` will produce a CNAME record for
`links.example.com`. Avoid setting values that have a negative connotation (e.g. `tracking`).

This value can only be changed after it has been specified, never removed. This is to preserve any email links that
may already be sent with the current tracking subdomain.

After changing the tracking subdomain, a new DNS record must be verified, until then, the previous value is used.
Don't remove old tracking DNS records, all previously used records remain active and are included in the response.

Learn more about [custom tracking subdomains](https://resend.com/docs/dashboard/domains/tracking.md).

**tls** `string` (default: opportunistic)

<ul>
  <li>
    `opportunistic`: Opportunistic Transport Layer Security (TLS) means that
    it always attempts to make a secure connection to the receiving mail
    server. If it can't establish a secure connection, it sends the message
    unencrypted.
  </li>

  <li>
    `enforced`: Enforced TLS, on the other hand, requires that the email
    communication must be encrypted no matter what. If the receiving server
    doesn't support it, the email won't be sent.
  </li>
</ul>

**capabilities** `object`

Update the domain capabilities for sending and receiving emails. You can specify one or both fields. Omitted fields will keep their current value. At least one capability must remain enabled.

**properties**

**sending** `string`

Enable or disable sending emails from this domain. Possible values: `'enabled' | 'disabled'`

**receiving** `string`

Enable or disable receiving emails to this domain. Possible values: `'enabled' | 'disabled'`

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.domains.update({
  id: 'b8617ad3-b712-41d9-81a0-f7c3d879314e',
  openTracking: false,
  clickTracking: true,
  trackingSubdomain: 'links',
  tls: 'enforced',
});
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$resend->domains->update(
  'b8617ad3-b712-41d9-81a0-f7c3d879314e',
  [
    'open_tracking' => false,
    'click_tracking' => true,
    'tracking_subdomain' => 'links',
    'tls' => 'enforced',
  ]
);
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

params: resend.Domains.UpdateParams = {
  "id": "b8617ad3-b712-41d9-81a0-f7c3d879314e",
  "open_tracking": False,
  "click_tracking": True,
  "tracking_subdomain": "links",
  "tls": "enforced",
}

resend.Domains.update(params)
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

Resend::Domains.update({
  id: "b8617ad3-b712-41d9-81a0-f7c3d879314e",
  open_tracking: false,
  click_tracking: true,
  tracking_subdomain: "links",
  tls: "enforced",
})
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	updateDomainParams := &resend.UpdateDomainRequest{
		OpenTracking:      false,
		ClickTracking:     true,
		TrackingSubdomain: "links",
		Tls:               resend.Enforced,
	}

	client.Domains.Update("b8617ad3-b712-41d9-81a0-f7c3d879314e", updateDomainParams)
}
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::{types::{DomainChanges, Tls}, Resend, Result};

#[tokio::main]
async fn main() -> Result<()> {
  let api_key = std::env::var("RESEND_API_KEY")
    .ok()
    .filter(|key| !key.trim().is_empty())
    .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
  let resend = Resend::new(api_key.trim());

  let changes = DomainChanges::new()
    .with_open_tracking(false)
    .with_click_tracking(true)
    .with_tracking_subdomain("links")
    .with_tls(Tls::Enforced);

  let _domain = resend
    .domains
    .update("b8617ad3-b712-41d9-81a0-f7c3d879314e", changes)
    .await?;

  Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.services.domains.model.Tls;
import com.resend.services.domains.model.UpdateDomainOptions;

Resend resend = new Resend(
        System.getenv("RESEND_API_KEY"));

UpdateDomainOptions params = UpdateDomainOptions.builder()
                .id("b8617ad3-b712-41d9-81a0-f7c3d879314e")
                .openTracking(false)
                .clickTracking(true)
                .trackingSubdomain("links")
                .tls(Tls.ENFORCED)
                .build();

resend.domains().update(params);
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

await resend.DomainUpdateAsync(
    new Guid( "b8617ad3-b712-41d9-81a0-f7c3d879314e" ),
    new DomainUpdateData()
    {
        TrackOpen = false,
        TrackClicks = true,
        TrackingSubdomain = "links",
        TlsMode = TlsMode.Enforced,
    }
);
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X PATCH 'https://api.resend.com/domains/b8617ad3-b712-41d9-81a0-f7c3d879314e' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json' \
     -d $'{
  "open_tracking": false,
  "click_tracking": true,
  "tracking_subdomain": "links",
  "tls": "enforced"
}'
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend domains update b8617ad3-b712-41d9-81a0-f7c3d879314e \
  --no-open-tracking \
  --click-tracking \
  --tracking-subdomain links \
  --tls enforced
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "domain",
  "id": "b8617ad3-b712-41d9-81a0-f7c3d879314e"
}
```
