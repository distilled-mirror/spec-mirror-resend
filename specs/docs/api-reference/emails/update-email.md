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

# Update email

> Update a scheduled email.

## Path Parameters

**id** `string` *required*

The Email ID.

## Body Parameters

Schedule email to be sent later. Use natural language (e.g.: `in 1 min`) or
ISO 8601 format (e.g: `2026-08-05T11:52:01.858Z`).

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const oneMinuteFromNow = new Date(Date.now() + 1000 * 60).toISOString();

const { data, error } = await resend.emails.update({
  id: '49a3999c-0ce1-4ea6-ab68-afcd6dc2e794',
  scheduledAt: oneMinuteFromNow,
});
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$oneMinuteFromNow = (new DateTime())->modify('+1 minute')->format(DateTime::ISO8601);

$resend->emails->update('49a3999c-0ce1-4ea6-ab68-afcd6dc2e794', [
  'scheduled_at' => $oneMinuteFromNow
]);
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend
from datetime import datetime, timedelta

resend.api_key = os.environ["RESEND_API_KEY"]

one_minute_from_now = (datetime.now() + timedelta(minutes=1)).isoformat()

update_params: resend.Emails.UpdateParams = {
  "id": "49a3999c-0ce1-4ea6-ab68-afcd6dc2e794",
  "scheduled_at": one_minute_from_now
}

resend.Emails.update(params=update_params)
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

one_minute_from_now = (Time.now + 1 * 60).strftime("%Y-%m-%dT%H:%M:%S.%L%z")

update_params = {
  "email_id": "49a3999c-0ce1-4ea6-ab68-afcd6dc2e794",
  "scheduled_at": one_minute_from_now
}

Resend::Emails.update(update_params)
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"
	"time"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	oneMinuteFromNow := time.Now().Add(time.Minute * time.Duration(1))
	oneMinuteFromNowIso := oneMinuteFromNow.Format("2006-01-02T15:04:05-0700")

	updateParams := &resend.UpdateEmailRequest{
		Id:          "49a3999c-0ce1-4ea6-ab68-afcd6dc2e794",
		ScheduledAt: oneMinuteFromNowIso,
	}

	client.Emails.Update(updateParams)
}
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use chrono::{Local, TimeDelta};
use resend_rs::types::UpdateEmailOptions;
use resend_rs::{Resend, Result};

#[tokio::main]
async fn main() -> Result<()> {
  let api_key = std::env::var("RESEND_API_KEY")
    .ok()
    .filter(|key| !key.trim().is_empty())
    .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
  let resend = Resend::new(api_key.trim());

  let one_minute_from_now = Local::now()
    .checked_add_signed(TimeDelta::minutes(1))
    .unwrap()
    .to_rfc3339();

  let update = UpdateEmailOptions::new()
    .with_scheduled_at(&one_minute_from_now);

  let _email = resend
    .emails
    .update("49a3999c-0ce1-4ea6-ab68-afcd6dc2e794", update)
    .await?;

  Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.core.exception.ResendException;
import com.resend.services.emails.model.UpdateEmailOptions;
import com.resend.services.emails.model.UpdateEmailResponse;
import java.time.Instant;
import java.time.temporal.ChronoUnit;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        String oneMinuteFromNow = Instant
          .now()
          .plus(1, ChronoUnit.MINUTES)
          .toString();

        UpdateEmailOptions updateParams = UpdateEmailOptions.builder()
                .scheduledAt(oneMinuteFromNow)
                .build();

        UpdateEmailResponse data = resend.emails().update("49a3999c-0ce1-4ea6-ab68-afcd6dc2e794", updateParams);
    }
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

await resend.EmailRescheduleAsync(
    new Guid( "49a3999c-0ce1-4ea6-ab68-afcd6dc2e794" ),
    DateTime.UtcNow.AddMinutes( 1 ) );
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X PATCH 'https://api.resend.com/emails/49a3999c-0ce1-4ea6-ab68-afcd6dc2e794' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json' \
     -d $'{
  "scheduled_at": "2026-08-05T11:52:01.858Z"
}'
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend emails update 49a3999c-0ce1-4ea6-ab68-afcd6dc2e794 \
  --scheduled-at "2026-08-05T11:52:01.858Z"
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "email",
  "id": "49a3999c-0ce1-4ea6-ab68-afcd6dc2e794"
}
```
