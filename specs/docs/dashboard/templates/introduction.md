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

# Using Templates

> Learn how to use Templates to send transactional emails.

## Email Templates

With Templates, you can define the structure and layout of a message once, then reuse it for multiple emails.

Use Templates for [transactional emails](https://resend.com/docs/email-types.md#send-transactional-emails) you send often, like:

* Login/Auth
* Onboarding
* Ecommerce
* Notifications
* Automations

## Template Features

With Resend's Template features, you can:

* Compose with Resend's [no-code Template editor](https://resend.com/docs/dashboard/templates/template-editor.md).
* Edit and update Templates with access to full [version history](https://resend.com/docs/dashboard/templates/version-history.md).
* Include [custom variables](https://resend.com/docs/dashboard/templates/template-variables.md) to personalize content.

You can even [embed the React Email editor](https://resend.com/docs/knowledge-base/embed-react-email-editor.md) in your own application to let your users create their own transactional emails from Templates and ship HTML-ready email content directly to Resend.

## Choose your infrastructure

To [create transactional email Templates](https://resend.com/docs/dashboard/templates/create-template.md), you can use a variety of tools:

* [Editor](https://resend.com/docs/dashboard/templates/template-editor.md): create using Resend's no-code editor
* [SDKs](https://resend.com/docs/sdks.md): create with an SDK built for your language
* [Integrations](https://resend.com/docs/integrations.md): create with a framework or tool you already use
* [API](https://resend.com/docs/api-reference/templates/create-template.md): create with raw cURL calls
* [CLI](https://resend.com/docs/cli.md#emails): create templates from the terminal
* [MCP](https://resend.com/docs/mcp-server.md): create through your agent with MCP
* [React Email](https://resend.com/docs/knowledge-base/template-emails-with-react-email.md): create from a React Email Template file
* [HTML](https://resend.com/docs/dashboard/templates/create-template.md#add-a-template-from-an-existing-file): create from an HTML file

## Send Emails with Templates

When you send a transactional email from your application, you can reference a [published Template](https://resend.com/docs/dashboard/templates/create-template.md#publish-a-template) to use as your content instead of passing the HTML directly.

Specify the Template ID and include any [Template variables](https://resend.com/docs/dashboard/templates/template-variables.md) in your API endpoint or CLI command. Resend will replace the Template variables with the actual variables specified in your code.

```ts Node.js {8-14} theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

await resend.emails.send({
  from: 'Acme <onboarding@resend.dev>',
  to: 'delivered@resend.dev',
  template: {
    id: 'order-confirmation',
    variables: {
      PRODUCT: 'Vintage Macintosh',
      PRICE: 499,
    },
  },
});
```

```php PHP {7-12} theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$resend->emails->send([
  'from' => 'Acme <onboarding@resend.dev>',
  'to' => ['delivered@resend.dev'],
  'subject' => 'hello world',
  'template'=> [
    'id' => 'f3b9756c-f4f4-44da-bc00-9f7903c8a83f',
    'variables' => [
      'PRODUCT' => 'Vintage Macintosh',
      'PRICE' => 499,
    ]
  ]
]);
```

```python Python {9-15} theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

resend.Emails.send({
  "from": "Acme <onboarding@resend.dev>",
  "to": "delivered@resend.dev",
  "template": {
    "id": "order-confirmation",
    "variables": {
      "PRODUCT": "Vintage Macintosh",
      "PRICE": 499
    }
  }
})
```

```ruby Ruby {8-14} theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

Resend::Emails.send({
  from: "Acme <onboarding@resend.dev>",
  to: "delivered@resend.dev",
  template: {
    id: "order-confirmation",
    variables: {
      PRODUCT: "Vintage Macintosh",
      PRICE: 499
    }
  }
})
```

```go Go {15-21} theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	params := &resend.SendEmailRequest{
		From: "Acme <onboarding@resend.dev>",
		To:   []string{"delivered@resend.dev"},
		Template: &resend.EmailTemplate{
			Id: "order-confirmation",
			Variables: map[string]interface{}{
				"PRODUCT": "Vintage Macintosh",
				"PRICE":   499,
			},
		},
	}

	client.Emails.Send(params)
}
```

```rust Rust {15-17,24} theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::{
  json,
  types::{CreateEmailBaseOptions, EmailTemplate},
  Resend, Result,
};

#[tokio::main]
async fn main() -> Result<()> {
  let api_key = std::env::var("RESEND_API_KEY")
    .ok()
    .filter(|key| !key.trim().is_empty())
    .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
  let resend = Resend::new(api_key.trim());

  let template = EmailTemplate::new("order-confirmation")
    .with_variable("PRODUCT", json!("Vintage Macintosh"))
    .with_variable("PRICE", json!(499));

  let email = CreateEmailBaseOptions::new(
    "Acme <onboarding@resend.dev>",
    ["delivered@resend.dev"],
    "hello world",
  )
  .with_template(template);

  let _email = resend.emails.send(email).await?;

  Ok(())
}
```

```java Java {12-14,19-22} theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.*;
import com.resend.services.emails.model.CreateEmailOptions;
import com.resend.services.emails.model.CreateEmailResponse;
import com.resend.services.emails.model.Template;
import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;

Resend resend = new Resend(
        System.getenv("RESEND_API_KEY"));

Map<String, Object> variables = new HashMap<>();
variables.put("PRODUCT", "Vintage Macintosh");
variables.put("PRICE", 499);

CreateEmailOptions params = CreateEmailOptions.builder()
  .from("Acme <onboarding@resend.dev>")
  .to(Arrays.asList("customer@email.com"))
  .template(Template.builder()
    .id("order-confirmation")
    .variables(variables)
    .build())
  .build();

CreateEmailResponse data = resend.emails().send(params);
```

```csharp .NET {7-11,19-22} theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

var variables = new Dictionary<string, object>
{
  { "PRODUCT", "Vintage Macintosh" },
  { "PRICE", 499 }
};

var resp = await resend.EmailSendAsync(
  new EmailMessage()
  {
    From = "Acme <onboarding@resend.dev>",
    To = new[] { "delivered@resend.dev" },
    Template = new EmailMessageTemplate()
    {
      TemplateId = "b6d24b8e-af0b-4c3c-be0c-359bbd97381e",
      Variables = variables
    }
  }
);

Console.WriteLine($"Email Id={resp.Content}");
```

```bash cURL {7-13} theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/emails' \
  -H "Authorization: Bearer $RESEND_API_KEY" \
  -H 'Content-Type: application/json' \
  -d $'{
    "from": "Acme <onboarding@resend.dev>",
    "to": "delivered@resend.dev",
    "template": {
      "id": "order-confirmation",
      "variables": {
        "PRODUCT": "Vintage Macintosh",
        "PRICE": 499
      }
    }
}'
```

## Related Guides

See how to use Resend's email Template features.

> [card] [Create Templates](https://resend.com/docs/dashboard/templates/create-template.md)

> [card] [Editor](https://resend.com/docs/dashboard/templates/template-editor.md)

> [card] [Template variables](https://resend.com/docs/dashboard/templates/template-variables.md)

> [card] [Version history](https://resend.com/docs/dashboard/templates/version-history.md)

> [card] [React Email Templates](https://resend.com/docs/knowledge-base/template-emails-with-react-email.md)

> [card] [Embed Email Editor](https://resend.com/docs/knowledge-base/embed-react-email-editor.md)
