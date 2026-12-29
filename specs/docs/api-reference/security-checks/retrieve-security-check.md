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

# Retrieve security check

> Retrieve one security check, with its status and number of findings.

Use a **Full access** API key.

## Path Parameters

**security\_check\_id** `string` *required*

The security check ID. An unknown ID returns `404`.

| ID | Check |
| - | - |
| `team.mfa_required` | [Team MFA enforcement](https://resend.com/docs/dashboard/settings/security.md#team-mfa-enforcement) |
| `team.owner_ratio` | [Admin count](https://resend.com/docs/dashboard/settings/security.md#admin-count) |
| `members.mfa_enabled` | [Member MFA](https://resend.com/docs/dashboard/settings/security.md#member-mfa) |
| `members.recently_signed_in` | [Member sign-ins](https://resend.com/docs/dashboard/settings/security.md#member-sign-ins) |
| `api_keys.least_privilege` | [API key permissions](https://resend.com/docs/dashboard/settings/security.md#api-key-permissions) |
| `api_keys.recently_used` | [API key usage](https://resend.com/docs/dashboard/settings/security.md#api-key-usage) |
| `oauth_grants.recently_used` | [Authorized app usage](https://resend.com/docs/dashboard/settings/security.md#authorized-app-usage) |
| `sdks.up_to_date` | [Resend client versions](https://resend.com/docs/dashboard/settings/security.md#resend-client-versions) |

## Response

**object** `string`

`security_check`.

**id** `string`

The security check ID.

**name** `string`

The check's name.

**severity** `string`

`high`, `medium` or `low`.

**status** `string`

`passed`, `failed` or `unknown`. A check returns `unknown` if it hasn't run
yet or Resend can't determine the result.

If everyone must use single sign-on (SSO) and the team doesn't enforce MFA
in Resend, `team.mfa_required` and `members.mfa_enabled` return `unknown`.
The Dashboard shows **Skipped**. The `description` explains why.

**description** `string`

What the current status means.

**criteria** `string`

How the check decides: what counts and what doesn't. The same for every
status.

**dashboard\_url** `string | null`

The Dashboard page where you can review the finding, or `null`.

**updated\_at** `string | null`

When the check last ran, or `null` if it hasn't run yet.

**status\_changed\_at** `string | null`

When the status last changed.

**finding\_count** `number`

How many API keys, apps, client versions, or members the check flags. To see
them, [list the check's
findings](https://resend.com/docs/api-reference/security-checks/list-security-check-findings.md).

A check can fail with a count of `0`:

* `team.mfa_required` and `team.owner_ratio` are about the whole team, so they
  never have findings.
* Checks about API keys and apps stop counting a key or app once it's fixed or
  used again. `status` stays `failed` until the next run.

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.securityChecks.get(
  'api_keys.recently_used',
);
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

resend.SecurityChecks.get("api_keys.recently_used")
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

Resend::SecurityChecks.get("api_keys.recently_used")
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	client.SecurityChecks.Get("api_keys.recently_used")
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

var resp = await resend.SecurityCheckRetrieveAsync( "api_keys.recently_used" );
Console.WriteLine( "Status={0}", resp.Content.Status );
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X GET 'https://api.resend.com/security-checks/api_keys.recently_used' \
     -H "Authorization: Bearer $RESEND_API_KEY"
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend security-checks get api_keys.recently_used
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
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
  "finding_count": 2
}
```
