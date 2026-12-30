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

# Retrieve metrics

> Retrieve account-level email metrics.

> [!NOTE]
>
> Metrics are retained according to your plan's data retention window.
> Requesting a `start_date` older than your retention window returns data
> clamped to the oldest date your plan retains. This doesn't apply when
> `broadcast_id` is set.

> [!NOTE]
>
> Responses are cached for up to 15 minutes, so a request for the same range may
> return slightly stale data within that window.

All parameters are optional. With none, the response covers the last 7 days
(today plus the 6 previous days), includes every metric, and returns only
`totals`.

## Query Parameters

List-type query parameters below accept a comma-separated value, the
parameter repeated (`domain_id=a&domain_id=b`), or a mix of
both.

**start\_date** `string`

The start of the date range, as an ISO 8601 date (`2026-07-01`) or datetime
(`2026-07-01T00:00:00Z`). Must be on or before `end_date`, and can equal it to
query a single day. Defaults to 6 days before `end_date`.

**end\_date** `string`

The end of the date range, as an ISO 8601 date or datetime. Values in the
future are clamped to the current time. Defaults to now.

**timezone** `string` (default: UTC)

The IANA timezone (e.g. `America/New_York`) used to bucket periods when
`period` is in `dimensions`.

**granularity** `hourly | daily | weekly | monthly` (default: daily)

The bucket size used when `period` is in `dimensions`. Accepted but has no
effect otherwise. The date range can't produce more than 10,000 periods at the
chosen granularity. This limit only applies when `period` is in `dimensions`.

**metrics** `string[]`

List of metrics to include in the response. Omit for all. See
[Metrics](#metrics).

**dimensions** `string[]` (default: \[])

List of dimensions to break the response down by. Combine
any of `period`, `domain`, `email`, or `broadcast` to group the data by
more than one at once, except `email` can't be combined with `broadcast`.
Omit for a single `totals` row for the whole range, with no `data`.

Possible values:

* `period`: groups the data by `granularity` period, in chronological order.
* `domain`: groups the data by sending domain.
* `email`: groups the data by email. Can't be combined with `broadcast`.
* `broadcast`: groups the data by Broadcast. Can't be combined with `email`.

**domain\_id** `string[]`

List of sending domain IDs to restrict the response to, up to 100.

**email\_id** `string[]`

List of email IDs to restrict the response to, up to 100. Can't be combined
with the `broadcast` dimension or `broadcast_id`.

**broadcast\_id** `string[]`

List of Broadcast IDs to restrict the response to, up to 100. Can't be
combined with the `email` dimension or `email_id`.

> [!TIP]
>
> For a 24-hour breakdown of one day, set `start_date` and `end_date` to the
> same date, with `granularity=hourly` and `period` in `dimensions`.

## Metrics

| Metric | Description |
| - | - |
| `received` | Emails Resend accepted for processing. |
| `sent` | Emails sent to the recipient's mail server. |
| `delivered` | Emails the recipient's mail server accepted. |
| `delivery_delayed` | Delivery postponed by a temporary issue. Not final. |
| `failed` | Emails that never reached a mail server. |
| `suppressed` | Skipped because the recipient is [suppressed](https://resend.com/docs/dashboard/emails/email-suppressions.md). |
| `bounced` | All [bounces](https://resend.com/docs/dashboard/emails/email-bounces.md), summing the three below. |
| `bounced_transient` | Soft bounce. Temporary, so a later send can succeed. |
| `bounced_permanent` | Hard bounce. Permanent, and the address is suppressed. |
| `bounced_undetermined` | Bounce with no classifiable reason. |
| `opened` | Open events, including repeats. |
| `unique_opened` | Emails opened at least once. |
| `clicked` | Link click events, including repeats. |
| `unique_clicked` | Emails clicked at least once. |
| `complained` | Delivered emails marked as spam. |
| `unsubscribed` | Recipients who unsubscribed. |
| `delivery_rate` | `delivered` / `sent` |
| `open_rate` | `unique_opened` / `delivered` |
| `click_rate` | `unique_clicked` / `delivered` |
| `bounce_rate` | `bounced` / `sent` |
| `complaint_rate` | `complained` / `delivered` |
| `unsubscribe_rate` | `unsubscribed` / `delivered` |

> [!NOTE]
>
> Open and click metrics require [open and click
> tracking](https://resend.com/docs/dashboard/domains/tracking.md) on the sending domain.

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data } = await resend.emails.metrics({
  startDate: '2026-07-01',
  endDate: '2026-07-08',
  metrics: ['sent', 'delivered', 'open_rate'],
  dimensions: ['period', 'broadcast'],
  broadcastId: ['5a5a3b1e-3b1a-4b1a-8b1a-3b1a4b1a8b1a'],
});
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

params: resend.Emails.MetricsParams = {
  "start_date": "2026-07-01",
  "end_date": "2026-07-08",
  "metrics": ["sent", "delivered", "open_rate"],
  "dimensions": ["period", "broadcast"],
  "broadcast_id": ["5a5a3b1e-3b1a-4b1a-8b1a-3b1a4b1a8b1a"],
}

metrics = resend.Emails.metrics(params)
print(metrics)
```

```rb Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

params = {
  start_date: "2026-07-01",
  end_date: "2026-07-08",
  metrics: ["sent", "delivered", "open_rate"],
  dimensions: ["period", "broadcast"],
  broadcast_id: ["5a5a3b1e-3b1a-4b1a-8b1a-3b1a4b1a8b1a"]
}

metrics = Resend::Emails.metrics(params)
puts metrics
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"context"
	"fmt"
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
  ctx := context.TODO()
  client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

  startDate := "2026-07-01"
  endDate := "2026-07-08"

  metrics, err := client.Emails.MetricsWithOptions(ctx, &resend.MetricsOptions{
    StartDate: &startDate,
    EndDate:   &endDate,
    Metrics: []resend.MetricName{
      resend.MetricSent,
      resend.MetricDelivered,
      resend.MetricOpenRate,
    },
    Dimensions: []resend.MetricsDimension{
      resend.MetricsDimensionPeriod,
      resend.MetricsDimensionBroadcast,
    },
    BroadcastId: []string{"5a5a3b1e-3b1a-4b1a-8b1a-3b1a4b1a8b1a"},
  })

  if err != nil {
    panic(err)
  }
  fmt.Println(metrics.Totals)
}
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::types::{GetEmailMetricsOptions, Metric};
use resend_rs::{Resend, Result};

#[tokio::main]
async fn main() -> Result<()> {
  let api_key = std::env::var("RESEND_API_KEY")
    .ok()
    .filter(|key| !key.trim().is_empty())
    .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
  let resend = Resend::new(api_key.trim());

  let options = GetEmailMetricsOptions::default()
    .with_start_date("2026-07-01")
    .with_end_date("2026-07-08")
    .with_metrics([Metric::Sent, Metric::Delivered, Metric::OpenRate])
    .with_period_dimension()
    .with_broadcast_dimension()
    .with_broadcast_id("5a5a3b1e-3b1a-4b1a-8b1a-3b1a4b1a8b1a");

  let _metrics = resend.emails.metrics(options).await?;

  Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.core.exception.ResendException;
import com.resend.services.emails.model.*;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        GetEmailsMetricsOptions options = GetEmailsMetricsOptions.builder()
                .startDate("2026-07-01")
                .endDate("2026-07-08")
                .metrics(MetricName.SENT, MetricName.DELIVERED, MetricName.OPEN_RATE)
                .dimensions(MetricsDimension.PERIOD, MetricsDimension.BROADCAST)
                .broadcastIds("5a5a3b1e-3b1a-4b1a-8b1a-3b1a4b1a8b1a")
                .build();

        EmailsMetricsResponse metrics = resend.emails().metrics(options);
    }
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

var resp = await resend.EmailMetricsAsync( new EmailMetricsQuery()
{
    StartDate = new DateTime( 2026, 7, 1 ),
    EndDate = new DateTime( 2026, 7, 8 ),
    Metrics = new List<MetricType> { MetricType.Sent, MetricType.Delivered, MetricType.OpenRate },
    Dimensions = new List<MetricDimension> { MetricDimension.Period, MetricDimension.Broadcast },
    BroadcastId = new List<Guid> { Guid.Parse( "5a5a3b1e-3b1a-4b1a-8b1a-3b1a4b1a8b1a" ) },
} );
Console.WriteLine( "Totals={0}", resp.Content?.Totals );
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X GET 'https://api.resend.com/emails/metrics?start_date=2026-07-01&end_date=2026-07-08&metrics=sent,delivered,open_rate&dimensions=period,domain' \
     -H "Authorization: Bearer $RESEND_API_KEY"
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "metrics",
  "start_date": "2026-07-01T00:00:00.000Z",
  "end_date": "2026-07-08T00:00:00.000Z",
  "metrics": ["sent", "delivered", "open_rate"],
  "dimensions": ["period", "domain"],
  "granularity": "daily",
  "totals": {
    "sent": 1204,
    "delivered": 1180,
    "open_rate": 50.0
  },
  "data": [
    {
      "period": "2026-07-01",
      "domain_id": "d91cd9bd-1176-4f47-2a4b-fce2d5399cbf",
      "domain_name": "example.com",
      "sent": 172,
      "delivered": 169,
      "open_rate": 49.7
    }
  ]
}
```
