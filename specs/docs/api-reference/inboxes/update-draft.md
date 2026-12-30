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

# Update draft

> Update an unsent draft.

Updates the content of an unsent draft. A draft that was already sent returns
a `409`.

## Path Parameters

The Inbox ID or the inbox email address, such as `support@example.com`.

The Draft ID.

## Body Parameters

Send at least one field. Omitted fields keep their current value. A request
with `html` or `text` replaces both, and the one you leave out is saved as
`null`. After the update, the draft must still have at least one non-empty
field, and `to`, `cc`, and `bcc` combined can't exceed 50 recipients.

**to** `string | string[] | null`

Recipients. Send `null` or `[]` to clear them.

**cc** `string | string[] | null`

CC recipients. Send `null` or `[]` to clear them.

**bcc** `string | string[] | null`

BCC recipients. Send `null` or `[]` to clear them.

**subject** `string | null`

The subject. 1 to 2000 characters, with no line breaks. Send `null` to clear
it.

**html** `string | null`

The HTML body. Send `null` to clear it.

**text** `string | null`

The plain-text body. Send `null` to clear it.

**attachments** `array | null`

Files to store on the draft, up to 25 MB in total, downloaded files
included. All `path` downloads must finish within 20 seconds together.
Sending the field replaces every attachment on the draft. Send `null` or `[]`
to remove them all. Drafts do not accept `content_id`.

**properties**

**content** `buffer | string`

Content of an attached file, passed as a buffer or Base64 string. Either
`content` or `path` must be provided.

**path** `string`

Path where the attachment file is hosted. Resend downloads it when the
draft is saved, so a URL that cannot be downloaded returns an error. When
both `content` and `path` are sent, `content` is used.

**filename** `string` *required*

Name of attached file.

Content type for the attachment. Must be a valid MIME type, such as
`application/pdf`. Required with `content`. With `path`, it defaults to
the type of the downloaded file.

## Response Fields

**object** `string`

Always `inbox_draft`.

**id** `string`

The ID of the draft.

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.inboxes.drafts.update({
  inboxId: 'b3e2b2b6-3f0e-4c8e-9ad3-2f43a1e2c7f1',
  draftId: 'c3a1e8b4-2d5f-4a7c-9e10-6b8d7f5a4c32',
  subject: 'Refund issued for order 1041',
});
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$resend->inboxes->drafts->update(
  'b3e2b2b6-3f0e-4c8e-9ad3-2f43a1e2c7f1',
  'c3a1e8b4-2d5f-4a7c-9e10-6b8d7f5a4c32',
  ['subject' => 'Refund issued for order 1041']
);
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

params: resend.Inboxes.Drafts.UpdateParams = {
    "inbox_id": "b3e2b2b6-3f0e-4c8e-9ad3-2f43a1e2c7f1",
    "id": "c3a1e8b4-2d5f-4a7c-9e10-6b8d7f5a4c32",
    "subject": "Refund issued for order 1041",
}

resend.Inboxes.Drafts.update(params)
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

params = {
  inbox_id: "b3e2b2b6-3f0e-4c8e-9ad3-2f43a1e2c7f1",
  draft_id: "c3a1e8b4-2d5f-4a7c-9e10-6b8d7f5a4c32",
  subject: "Refund issued for order 1041"
}

Resend::Inboxes::Drafts.update(params)
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	subject := "Refund issued for order 1041"
	params := &resend.UpdateInboxDraftRequest{
		Subject: &subject,
	}

	client.Inboxes.Drafts.Update(
		"b3e2b2b6-3f0e-4c8e-9ad3-2f43a1e2c7f1",
		"c3a1e8b4-2d5f-4a7c-9e10-6b8d7f5a4c32",
		params,
	)
}
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::{
  types::{UpdateInboxDraftOptions},
  Resend, Result,
};

#[tokio::main]
async fn main() -> Result<()> {
  let api_key = std::env::var("RESEND_API_KEY")
    .ok()
    .filter(|key| !key.trim().is_empty())
    .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
  let resend = Resend::new(api_key.trim());

  let opts = UpdateInboxDraftOptions::new().with_subject("Refund issued for order 1041");

  let _draft = resend
    .inboxes
    .update_draft(
      "b3e2b2b6-3f0e-4c8e-9ad3-2f43a1e2c7f1",
      "c3a1e8b4-2d5f-4a7c-9e10-6b8d7f5a4c32",
      opts,
    )
    .await?;

  Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.core.exception.ResendException;
import com.resend.services.inboxes.model.UpdateInboxDraftOptions;
import com.resend.services.inboxes.model.UpdateInboxDraftResponseSuccess;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        UpdateInboxDraftOptions params = UpdateInboxDraftOptions.builder()
                .subject("Refund issued for order 1041")
                .build();

        UpdateInboxDraftResponseSuccess data = resend.inboxes().drafts().update(
                "b3e2b2b6-3f0e-4c8e-9ad3-2f43a1e2c7f1",
                "c3a1e8b4-2d5f-4a7c-9e10-6b8d7f5a4c32",
                params);
    }
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

var resp = await resend.InboxDraftUpdateAsync(
    new Guid( "b3e2b2b6-3f0e-4c8e-9ad3-2f43a1e2c7f1" ),
    new Guid( "c3a1e8b4-2d5f-4a7c-9e10-6b8d7f5a4c32" ),
    new InboxDraftUpdateData()
    {
        Subject = "Refund issued for order 1041",
    }
);
Console.WriteLine( "Draft Id={0}", resp.Content );
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X PATCH 'https://api.resend.com/inboxes/b3e2b2b6-3f0e-4c8e-9ad3-2f43a1e2c7f1/drafts/c3a1e8b4-2d5f-4a7c-9e10-6b8d7f5a4c32' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json' \
     -d $'{
  "subject": "Refund issued for order 1041"
}'
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend inboxes drafts update b3e2b2b6-3f0e-4c8e-9ad3-2f43a1e2c7f1 c3a1e8b4-2d5f-4a7c-9e10-6b8d7f5a4c32 \
  --subject "Refund issued for order 1041"
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "inbox_draft",
  "id": "c3a1e8b4-2d5f-4a7c-9e10-6b8d7f5a4c32"
}
```
