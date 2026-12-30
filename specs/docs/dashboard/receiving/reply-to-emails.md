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

# Reply to Receiving Emails

> Reply to Receiving emails in the same thread.

Email clients thread emails by using the `message_id` metadata.

If you want to reply to an email, add the `In-Reply-To` header set to the `message_id` of the received email. To signal the threading, set the subject to start with `Re:` so that email clients can group the replies together.

## Get the message ID

The `message_id` is included in the [webhook event](https://resend.com/docs/webhooks/emails/received.md) payload when an email is received:

```json {5} theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "type": "email.received",
  "data": {
    "email_id": "56761188-7520-42d8-8898-ff6fc54ce618",
    "message_id": "<111-222-333@email.example.com>",
    "subject": "Sending this example",
    "from": "Acme <onboarding@resend.dev>",
    "to": ["delivered@resend.dev"]
  }
}
```

Use the `message_id` value from `event.data.message_id` as the `In-Reply-To` header when sending your reply.

## Send a reply in thread

To run the cURL examples, [set `RESEND_API_KEY` in your shell](https://resend.com/docs/api-reference/introduction#authentication) first.

```ts Node.js {14} theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend, type EmailReceivedEvent } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

export async function replyToEmail(event: EmailReceivedEvent) {
  const messageId = event.data.message_id;

  const { data, error } = await resend.emails.send({
    from: 'Acme <onboarding@resend.dev>',
    to: ['delivered@resend.dev'],
    subject: `Re: ${event.data.subject}`,
    html: '<p>Thanks for your email!</p>',
    headers: {
      'In-Reply-To': messageId,
    },
  });
}
```

```php PHP {13} theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$event = json_decode(file_get_contents('php://input'), true);

$messageId = $event['data']['message_id'];

$data = $resend->emails->send([
    'from' => 'Acme <onboarding@resend.dev>',
    'to' => ['delivered@resend.dev'],
    'subject' => "Re: {$event['data']['subject']}",
    'html' => '<p>Thanks for your email!</p>',
    'headers' => [
        'In-Reply-To' => $messageId,
    ],
]);
```

```python Python {15} theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

def handle_email_received(event: resend.EmailReceivedEvent):
    message_id = event["data"]["message_id"]

    params: resend.Emails.SendParams = {
        "from": "Acme <onboarding@resend.dev>",
        "to": ["delivered@resend.dev"],
        "subject": f"Re: {event['data']['subject']}",
        "html": "<p>Thanks for your email!</p>",
        "headers": {
            "In-Reply-To": message_id,
        },
    }

    email = resend.Emails.send(params)
```

```rb Ruby {13} theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

message_id = event["data"]["message_id"]

params = {
    from: "Acme <onboarding@resend.dev>",
    to: ["delivered@resend.dev"],
    subject: "Re: #{event['data']['subject']}",
    html: "<p>Thanks for your email!</p>",
    headers: {
        "In-Reply-To": message_id,
    },
}

sent = Resend::Emails.send(params)
```

```go Go {30} theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"fmt"
	"context"
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
    ctx := context.TODO()
    client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

    var event struct {
        Data struct {
            MessageId string `json:"message_id"`
            Subject   string `json:"subject"`
        } `json:"data"`
    }

    messageId := event.Data.MessageId

    params := &resend.SendEmailRequest{
        From:    "Acme <onboarding@resend.dev>",
        To:      []string{"delivered@resend.dev"},
        Subject: fmt.Sprintf("Re: %s", event.Data.Subject),
        Html:    "<p>Thanks for your email!</p>",
        Headers: map[string]string{
            "In-Reply-To": messageId,
        },
    }

    sent, err := client.Emails.SendWithContext(ctx, params)

    if err != nil {
        panic(err)
    }
    fmt.Println(sent.Id)
}
```

```rust Rust {21} theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::events::EmailEvent;
use resend_rs::types::CreateEmailBaseOptions;
use resend_rs::{Resend, Result};

async fn reply(event: EmailEvent) -> Result<()> {
    let api_key = std::env::var("RESEND_API_KEY")
        .ok()
        .filter(|key| !key.trim().is_empty())
        .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
    let resend = Resend::new(api_key.trim());

    let message_id = &event.data.message_id;
    let subject = format!("Re: {}", event.data.subject);

    let email = CreateEmailBaseOptions::new(
        "Acme <onboarding@resend.dev>",
        ["delivered@resend.dev"],
        &subject,
    )
    .with_html("<p>Thanks for your email!</p>")
    .with_header("In-Reply-To", message_id);

    let _email = resend.emails.send(email).await?;

    Ok(())
}
```

```java Java {21} theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.*;
import com.resend.core.exception.ResendException;
import com.resend.services.emails.model.CreateEmailOptions;
import com.resend.services.emails.model.CreateEmailResponse;
import com.resend.services.receiving.model.ReceivedEmail;
import java.util.Map;

public class Main {
    public static void reply(ReceivedEmail event) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        String messageId = event.getMessageId();

        CreateEmailOptions params = CreateEmailOptions.builder()
                .from("Acme <onboarding@resend.dev>")
                .to("delivered@resend.dev")
                .subject("Re: " + event.getSubject())
                .html("<p>Thanks for your email!</p>")
                .headers(Map.of(
                    "In-Reply-To", messageId
                ))
                .build();

        CreateEmailResponse data = resend.emails().send(params);
    }
}
```

```csharp .NET {20} theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;
using System.Collections.Generic;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

async Task ReplyAsync(ReceivedEmail eventData)
{
    var messageId = eventData.MessageId;

    var message = new EmailMessage()
    {
        From = "Acme <onboarding@resend.dev>",
        To = "delivered@resend.dev",
        Subject = $"Re: {eventData.Subject}",
        HtmlBody = "<p>Thanks for your email!</p>",
        Headers = new Dictionary<string, string>()
        {
            { "In-Reply-To", messageId },
        },
    };

    var resp = await resend.EmailSendAsync(message);
}
```

```bash cURL {10} theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/emails' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json' \
     -d $'{
  "from": "Acme <onboarding@resend.dev>",
  "to": ["delivered@resend.dev"],
  "subject": "Re: Sending this example",
  "html": "<p>Thanks for your email!</p>",
  "headers": {
    "In-Reply-To": "<111-222-333@email.example.com>"
  }
}'
```

```bash CLI {6} theme={"theme":{"light":"github-light","dark":"vesper"}}
resend emails send \
  --from "Acme <onboarding@resend.dev>" \
  --to delivered@resend.dev \
  --subject "Re: Sending this example" \
  --html "<p>Thanks for your email!</p>" \
  --headers "In-Reply-To=<111-222-333@email.example.com>"
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use axum::{
    extract::State,
    response::{IntoResponse, Json, Response},
};
use resend_rs::{types::CreateEmailBaseOptions, Resend};
use serde::Serialize;
use std::sync::Arc;

struct AppState {
    resend: Resend,
}

#[derive(Serialize)]
struct Empty {}

async fn example(
    State(state): State<Arc<AppState>>,
    Json(event): Json<resend_rs::events::EmailEvent>,
) -> Response {
    if matches!(
        event.r#type,
        resend_rs::events::EmailEventType::EmailReceived
    ) {
        let email = CreateEmailBaseOptions::new(
            "Acme <onboarding@resend.dev>",
            vec!["delivered@resend.dev"],
            format!("Re: {}", event.data.subject),
        )
        .with_html("<p>Thanks for your email!</p>")
        .with_header("In-Reply-To", &event.data.message_id);

        let data = state.resend.emails.send(email).await.unwrap();
        Json(data).into_response()
    } else {
        Json(Empty {}).into_response()
    }
}
```

## Replying multiple times in a thread

If you're replying multiple times within the same thread, make sure to also append
the previous `message_id`s to the `References` header, separated by spaces.
This helps email clients maintain the correct threading structure.

```ts Node.js {14-15} theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend, type EmailReceivedEvent } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

export async function replyInThread(event: EmailReceivedEvent) {
  const previousReferences = ['<msg_id1@domain.com>', '<msg_id2@domain.com>'];

  const { data, error } = await resend.emails.send({
    from: 'Acme <onboarding@resend.dev>',
    to: ['delivered@resend.dev'],
    subject: `Re: ${event.data.subject}`,
    html: '<p>Thanks for your email!</p>',
    headers: {
      'In-Reply-To': event.data.message_id,
      'References': [...previousReferences, event.data.message_id].join(' '),
    },
  });
}
```

```php PHP {13-14} theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$event = json_decode(file_get_contents('php://input'), true);

$previousReferences = ['<msg_id1@domain.com>', '<msg_id2@domain.com>'];

$data = $resend->emails->send([
    'from' => 'Acme <onboarding@resend.dev>',
    'to' => ['delivered@resend.dev'],
    'subject' => "Re: {$event['data']['subject']}",
    'html' => '<p>Thanks for your email!</p>',
    'headers' => [
        'In-Reply-To' => $event['data']['message_id'],
        'References' => implode(' ', [...$previousReferences, $event['data']['message_id']]),
    ],
]);
```

```python Python {15-16} theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

def handle_email_received(event: resend.EmailReceivedEvent):
    previous_references = ["<msg_id1@domain.com>", "<msg_id2@domain.com>"]

    params: resend.Emails.SendParams = {
        "from": "Acme <onboarding@resend.dev>",
        "to": ["delivered@resend.dev"],
        "subject": f"Re: {event['data']['subject']}",
        "html": "<p>Thanks for your email!</p>",
        "headers": {
            "In-Reply-To": event["data"]["message_id"],
            "References": " ".join([*previous_references, event["data"]["message_id"]]),
        },
    }

    email = resend.Emails.send(params)
```

```rb Ruby {13-14} theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

previous_references = ["<msg_id1@domain.com>", "<msg_id2@domain.com>"]

params = {
    from: "Acme <onboarding@resend.dev>",
    to: ["delivered@resend.dev"],
    subject: "Re: #{event['data']['subject']}",
    html: "<p>Thanks for your email!</p>",
    headers: {
        "In-Reply-To": event["data"]["message_id"],
        "References": [*previous_references, event["data"]["message_id"]].join(" "),
    },
}

sent = Resend::Emails.send(params)
```

```go Go {33-34} theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"context"
	"fmt"
	"os"
	"strings"

	"github.com/resend/resend-go/v4"
)

func main() {
    ctx := context.TODO()
    client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

    var event struct {
        Data struct {
            MessageId string `json:"message_id"`
            Subject   string `json:"subject"`
        } `json:"data"`
    }

    previousReferences := []string{"<msg_id1@domain.com>", "<msg_id2@domain.com>"}

    allReferences := append(previousReferences, event.Data.MessageId)

    params := &resend.SendEmailRequest{
        From:    "Acme <onboarding@resend.dev>",
        To:      []string{"delivered@resend.dev"},
        Subject: fmt.Sprintf("Re: %s", event.Data.Subject),
        Html:    "<p>Thanks for your email!</p>",
        Headers: map[string]string{
            "In-Reply-To": event.Data.MessageId,
            "References":  strings.Join(allReferences, " "),
        },
    }

    sent, err := client.Emails.SendWithContext(ctx, params)

    if err != nil {
        panic(err)
    }
    fmt.Println(sent.Id)
}
```

```rust Rust {19-20} theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::events::EmailEvent;
use resend_rs::types::CreateEmailBaseOptions;
use resend_rs::{Resend, Result};

async fn reply(resend: &Resend, event: EmailEvent) -> Result<()> {
    let subject = format!("Re: {}", event.data.subject);
    let previous_references = vec!["<msg_id1@domain.com>", "<msg_id2@domain.com>"];

    let all_references = [previous_references, vec![event.data.message_id.as_str()]]
        .concat()
        .join(" ");

    let email = CreateEmailBaseOptions::new(
        "Acme <onboarding@resend.dev>",
        ["delivered@resend.dev"],
        &subject,
    )
    .with_html("<p>Thanks for your email!</p>")
    .with_header("In-Reply-To", &event.data.message_id)
    .with_header("References", &all_references);

    let _email = resend.emails.send(email).await?;

    Ok(())
}
```

```java Java {26-27} theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.*;
import com.resend.core.exception.ResendException;
import com.resend.services.emails.model.CreateEmailOptions;
import com.resend.services.emails.model.CreateEmailResponse;
import com.resend.services.receiving.model.ReceivedEmail;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

public class Main {
    public static void reply(ReceivedEmail event) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        List<String> previousReferences = List.of("<msg_id1@domain.com>", "<msg_id2@domain.com>");

        List<String> allReferences = new ArrayList<>(previousReferences);
        allReferences.add(event.getMessageId());

        CreateEmailOptions params = CreateEmailOptions.builder()
                .from("Acme <onboarding@resend.dev>")
                .to("delivered@resend.dev")
                .subject("Re: " + event.getSubject())
                .html("<p>Thanks for your email!</p>")
                .headers(Map.of(
                    "In-Reply-To", event.getMessageId(),
                    "References", String.join(" ", allReferences)
                ))
                .build();

        CreateEmailResponse data = resend.emails().send(params);
    }
}
```

```csharp .NET {20-21} theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

async Task ReplyAsync(ReceivedEmail eventData)
{
    var previousReferences = new List<string> { "<msg_id1@domain.com>", "<msg_id2@domain.com>" };
    previousReferences.Add(eventData.MessageId);

    var message = new EmailMessage()
    {
        From = "Acme <onboarding@resend.dev>",
        To = "delivered@resend.dev",
        Subject = $"Re: {eventData.Subject}",
        HtmlBody = "<p>Thanks for your email!</p>",
        Headers = new Dictionary<string, string>()
        {
            { "In-Reply-To", eventData.MessageId },
            { "References", string.Join(" ", previousReferences) },
        },
    };

    var resp = await resend.EmailSendAsync(message);
}
```

```bash cURL {10-11} theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/emails' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json' \
     -d $'{
  "from": "Acme <onboarding@resend.dev>",
  "to": ["delivered@resend.dev"],
  "subject": "Re: Sending this example",
  "html": "<p>Thanks for your email!</p>",
  "headers": {
    "In-Reply-To": "<111-222-333@email.example.com>",
    "References": "<msg_id1@domain.com> <msg_id2@domain.com> <111-222-333@email.example.com>"
  }
}'
```

```bash CLI {6-7} theme={"theme":{"light":"github-light","dark":"vesper"}}
resend emails send \
  --from "Acme <onboarding@resend.dev>" \
  --to delivered@resend.dev \
  --subject "Re: Sending this example" \
  --html "<p>Thanks for your email!</p>" \
  --headers "In-Reply-To=<111-222-333@email.example.com>" \
    "References=<msg_id1@domain.com> <msg_id2@domain.com> <111-222-333@email.example.com>"
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::{events::EmailEvent, types::CreateEmailBaseOptions, Resend};

async fn reply(resend: &Resend, event: EmailEvent) {
    let previous_references = [
        "<msg_id1@domain.com>",
        "<msg_id2@domain.com>",
        &event.data.message_id,
    ];

    let email = CreateEmailBaseOptions::new(
        "Acme <onboarding@resend.dev>",
        vec!["delivered@resend.dev"],
        format!("Re: {}", event.data.subject),
    )
    .with_html("<p>Thanks for your email!</p>")
    .with_header("In-Reply-To", &event.data.message_id)
    .with_header("References", &previous_references.join(" "));

    let data = resend.emails.send(email).await.unwrap();
}
```
