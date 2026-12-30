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

# Send email

> Start sending emails through the Resend Email API.

## Body Parameters

**from** `string` *required*

Sender email address.

To include a friendly name, pass the sender as `Name <email@example.com>`, for example `Acme <onboarding@example.dev>`.

**to** `string | string[]` *required*

Recipient email address. For multiple addresses, send as an array of strings.
Max 50.

**subject** `string` *required*

Email subject.

**bcc** `string | string[]`

Bcc recipient email address. For multiple addresses, send as an array of
strings.

**cc** `string | string[]`

Cc recipient email address. For multiple addresses, send as an array of
strings.

Schedule email to be sent later. Use natural language (e.g.: `in 1 min`) or ISO 8601 format (e.g: `2026-08-05T11:52:01.858Z`).

[See examples](https://resend.com/docs/dashboard/emails/schedule-email.md)

Reply-to email address. For multiple addresses, send as an array of strings.

**html** `string`

The HTML version of the message.

**text** `string`

The plain text version of the message.

> [!NOTE]
>
> If not provided, the HTML will be used to generate a plain text version. You
> can opt out of this behavior by setting value to an empty string.

**react** `React.ReactNode`

The React component used to write the message. *Only available in the Node.js
SDK.*

**headers** `object`

Custom headers to add to the email.

The topic ID to receive the email.

* If the recipient is a contact and has opted-in to the topic, the email is sent.
* If the recipient is a contact and has opted-out of the topic, the email isn't sent and will be marked as failed.
* If the recipient isn't a contact, the email is sent if the topic default subscription value is set to `opt-in`.

> [!NOTE]
>
> Each email address (to, cc, bcc) is checked and handled separately.

**attachments** `array`

Filename and content of attachments (max 40MB per email, after Base64 encoding of the attachments).

[See examples](https://resend.com/docs/dashboard/emails/attachments.md)

**properties**

**content** `buffer | string`

Content of an attached file, passed as a buffer or Base64 string.

**filename** `string`

Name of attached file.

**path** `string`

Path where the attachment file is hosted

Content type for the attachment, if not set will be derived from the filename property

You can embed images using the content id parameter for the attachment. To show the image, you need to include the ID in the `src` attribute of the `img` tag (e.g., `<img src="cid:...">`) of your HTML. [Learn about inline images](https://resend.com/docs/dashboard/emails/embed-inline-images.md).

**tags** `array`

Custom data passed in key/value pairs.

[See examples](https://resend.com/docs/dashboard/emails/tags.md).

**properties**

**name** `string` *required*

The name of the email tag.

It can only contain ASCII letters (a–z, A–Z), numbers (0–9), underscores (\_), or dashes (-).

It can contain no more than 256 characters.

**value** `string` *required*

The value of the email tag.

It can only contain ASCII letters (a–z, A–Z), numbers (0–9), underscores (\_), or dashes (-).

It can contain no more than 256 characters.

**template** `object`

To send using a template, provide a `template` object with:

* `id`: the id *or* the alias of the published template
* `variables`: an object with a key for each variable (if applicable)

> [!NOTE]
>
> If a `template` is provided, you cannot send `html`, `text`, or `react` in the payload, otherwise the API will return a validation error.
>
> When sending a template, the payload for `from`, `subject`, and `reply_to` take precedence over the template's defaults for these fields. If the template does not provide a default value for these fields, you must provide them in the payload.

**id** `string` *required*

The id of the published email template. Required if `template` is provided. Only published templates can be used when sending emails.

**variables** `object`

Template variables object with key/value pairs.

```ts theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}}
variables: {
	CTA: 'Sign up now',
	CTA_LINK: 'https://example.com/signup'
}
```

When sending the template, the HTML will be parsed. If all the variables used in the template were provided, the email will be sent. If not, the call will throw a validation error.

See the [errors reference](https://resend.com/docs/api-reference/errors.md) for more details or [learn more about templates](https://resend.com/docs/dashboard/templates/introduction.md).

**properties**

**key** `string` *required*

The key of the variable.

May only contain ASCII letters (a–z, A–Z), numbers (0–9), and underscores (\_). The following variable names are reserved and cannot be used: `FIRST_NAME`, `LAST_NAME`, `EMAIL`, `UNSUBSCRIBE_URL`. Contact placeholders like `{{{contact.first_name}}}` don't work in Templates, so pass the value as a variable instead.

It can contain no more than 50 characters.

**value** `string | number` *required*

The value of the variable.

Observe these technical limitations:

* `string`: maximum length of 2,000 characters
* `number`: not greater than 2^53 - 1

## Headers

**Idempotency-Key** `string`

Add an idempotency key to prevent duplicated emails.

* Use a **unique key per API request**
* Idempotency keys expire after **24 hours**
* Have a maximum length of **256 characters**

[Learn more](https://resend.com/docs/dashboard/emails/idempotency-keys.md)

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.emails.send({
  from: 'Acme <onboarding@resend.dev>',
  to: ['delivered@resend.dev'],
  subject: 'hello world',
  html: '<p>it works!</p>',
});
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$resend->emails->send([
  'from' => 'Acme <onboarding@resend.dev>',
  'to' => ['delivered@resend.dev'],
  'subject' => 'hello world',
  'html' => '<p>it works!</p>'
]);
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

params: resend.Emails.SendParams = {
  "from": "Acme <onboarding@resend.dev>",
  "to": ["delivered@resend.dev"],
  "subject": "hello world",
  "html": "<p>it works!</p>"
}

email = resend.Emails.send(params)
print(email)
```

```rb Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

params = {
  "from": "Acme <onboarding@resend.dev>",
  "to": ["delivered@resend.dev"],
  "subject": "hello world",
  "html": "<p>it works!</p>"
}

sent = Resend::Emails.send(params)
puts sent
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

  params := &resend.SendEmailRequest{
      From:        "Acme <onboarding@resend.dev>",
      To:          []string{"delivered@resend.dev"},
      Subject:     "hello world",
      Html:        "<p>it works!</p>",
  }

  sent, err := client.Emails.SendWithContext(ctx, params)

  if err != nil {
    panic(err)
  }
  fmt.Println(sent.Id)
}
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::types::{CreateEmailBaseOptions};
use resend_rs::{Resend, Result};

#[tokio::main]
async fn main() -> Result<()> {
  let api_key = std::env::var("RESEND_API_KEY")
    .ok()
    .filter(|key| !key.trim().is_empty())
    .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
  let resend = Resend::new(api_key.trim());

  let from = "Acme <onboarding@resend.dev>";
  let to = ["delivered@resend.dev"];
  let subject = "hello world";
  let html = "<p>it works!</p>";

  let email = CreateEmailBaseOptions::new(from, to, subject)
    .with_html(html);

  let _email = resend.emails.send(email).await?;

  Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.core.exception.ResendException;
import com.resend.services.emails.model.CreateEmailOptions;
import com.resend.services.emails.model.CreateEmailResponse;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        CreateEmailOptions params = CreateEmailOptions.builder()
                .from("Acme <onboarding@resend.dev>")
                .to("delivered@resend.dev")
                .subject("hello world")
                .html("<p>it works!</p>")
                .build();

        CreateEmailResponse data = resend.emails().send(params);
    }
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

var resp = await resend.EmailSendAsync( new EmailMessage()
{
    From = "Acme <onboarding@resend.dev>",
    To = "delivered@resend.dev",
    Subject = "hello world",
    HtmlBody = "<p>it works!</p>",
} );
Console.WriteLine( "Email Id={0}", resp.Content );
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/emails' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json' \
     -d $'{
  "from": "Acme <onboarding@resend.dev>",
  "to": ["delivered@resend.dev"],
  "subject": "hello world",
  "html": "<p>it works!</p>"
}'
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend emails send \
  --from "Acme <onboarding@resend.dev>" \
  --to delivered@resend.dev \
  --subject "hello world" \
  --html "<p>it works!</p>"
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "id": "49a3999c-0ce1-4ea6-ab68-afcd6dc2e794"
}
```
