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

# Run security checks

> Run your team's security checks again.

Requests a new run of all your team's security checks. Checks run in the background. Results are usually ready within a minute.

The API returns `202` even if it doesn't queue a new run. If a recheck is already queued, your request joins it. If your team requested or completed a recheck in the last 15 seconds, the API doesn't queue another one.

Use a **Full access** API key.

## Check for new results

1. Before requesting a recheck, [list security checks](https://resend.com/docs/api-reference/security-checks/list-security-checks.md) and save `updated_at` for each check ID.
2. Request a recheck, then list the checks every 30 seconds.
3. Stop when every check's `updated_at` has changed or after 5 minutes, whichever comes first.

If a timestamp hasn't changed, you can't confirm a new result for that check. A check that couldn't run keeps its previous result and timestamp.

## Limits

Each team can queue up to 10 rechecks per hour and 50 per day across the Dashboard, API, and MCP server. Scheduled checks and requests that don't queue a new run don't count.

If you reach either limit, the API returns `429` with `rate_limit_exceeded`. The `retry-after` header tells you how many seconds to wait.

## Response

**object** `string`

Always `security_check_recheck`. The response doesn't indicate whether a new
run started.

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.securityChecks.recheck();
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

resend.SecurityChecks.recheck()
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

Resend::SecurityChecks.recheck
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	client.SecurityChecks.Recheck()
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

var resp = await resend.SecurityCheckRecheckAsync();
Console.WriteLine( "Requested={0}", resp.Content.Object );
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/security-checks/recheck' \
     -H "Authorization: Bearer $RESEND_API_KEY"
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend security-checks recheck
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "security_check_recheck"
}
```
