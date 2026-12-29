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

# List security checks

> Retrieve your team's security checks, with each check's status and number of findings.

Returns all 8 [security checks](https://resend.com/docs/dashboard/settings/security.md) for your team. Each check has the same fields as [Retrieve security check](https://resend.com/docs/api-reference/security-checks/retrieve-security-check.md). The example below shows 3 of them.

To see which API keys, apps, or client versions a check flags, [list its findings](https://resend.com/docs/api-reference/security-checks/list-security-check-findings.md).

Use a **Full access** API key.

## Response

**object** `string`

Always `list`.

**data** `array`

Every security check, with the fields described in [Retrieve security
check](https://resend.com/docs/api-reference/security-checks/retrieve-security-check.md#response).

**has\_more** `boolean`

Always `false`. The list isn't paginated.

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.securityChecks.list();
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

resend.SecurityChecks.list()
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

Resend::SecurityChecks.list
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	client.SecurityChecks.List()
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

var resp = await resend.SecurityCheckListAsync();
Console.WriteLine( "Nr checks={0}", resp.Content.Count );
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X GET 'https://api.resend.com/security-checks' \
     -H "Authorization: Bearer $RESEND_API_KEY"
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend security-checks list
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "list",
  "has_more": false,
  "data": [
    {
      "object": "security_check",
      "id": "members.mfa_enabled",
      "severity": "high",
      "status": "failed",
      "name": "Member MFA",
      "description": "These members haven't enabled MFA in Resend.",
      "criteria": "Members should have MFA enabled, unless they must sign in with SSO and your team doesn't enforce MFA.",
      "dashboard_url": "https://resend.com/settings/team",
      "updated_at": "2026-12-10 03:00:00+00",
      "status_changed_at": "2026-11-28 03:00:00+00",
      "finding_count": 2
    },
    {
      "object": "security_check",
      "id": "api_keys.recently_used",
      "severity": "low",
      "status": "failed",
      "name": "API key usage",
      "description": "Nobody used these keys in the last 30 days. Delete the ones you don't need.",
      "criteria": "API keys should have been used in the last 30 days, unless they were created in that time or the Vercel or Stripe Projects integration manages them.",
      "dashboard_url": "https://resend.com/api-keys",
      "updated_at": "2026-12-10 03:00:00+00",
      "status_changed_at": "2026-12-03 03:00:00+00",
      "finding_count": 1
    },
    {
      "object": "security_check",
      "id": "sdks.up_to_date",
      "severity": "medium",
      "status": "failed",
      "name": "Resend client versions",
      "description": "20% or more of scored client requests in the last 7 days came from versions at least one major release behind. Upgrade them.",
      "criteria": "In the last 7 days, fewer than 20% of scored requests should come from clients at least one major version behind, and none from versions with known security issues. Rust and .NET don't count.",
      "dashboard_url": "https://resend.com/logs",
      "updated_at": "2026-12-18 03:00:00+00",
      "status_changed_at": "2026-12-10 03:00:00+00",
      "finding_count": 1
    }
  ]
}
```
