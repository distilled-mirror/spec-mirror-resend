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

# Send emails with Go

> Learn how to send your first email using the Resend Go SDK.

## Prerequisites

Before you start, you'll need:

* A Resend [API key](https://resend.com/docs/create-an-api-key.md)
* A [verified domain](https://resend.com/docs/add-a-domain.md)

## Guide

**1. Install**

Get the Resend Go SDK.

```bash bash theme={"theme":{"light":"github-light","dark":"vesper"}}
go get github.com/resend/resend-go/v4
```

**2. Set your API key**

Set `RESEND_API_KEY` in your [server environment](https://resend.com/docs/create-an-api-key.md#use-the-api-key-in-your-code) before running your app. The examples read it with `os.Getenv("RESEND_API_KEY")`.

**3. Send email using HTML**

The easiest way to send an email is by using the `html` parameter.

```Go main.go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"fmt"
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
    client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

    params := &resend.SendEmailRequest{
        From:    "Acme <onboarding@resend.dev>",
        To:      []string{"delivered@resend.dev"},
        Html:    "<strong>hello world</strong>",
        Subject: "Hello from Golang",
    }

    sent, err := client.Emails.Send(params)
    if err != nil {
        fmt.Println(err.Error())
        return
    }
    fmt.Println(sent.Id)
}
```

## Examples

> [card] [Basic Send](https://github.com/resend/resend-examples/tree/main/go-resend-examples/examples/basic_send)
>
> Basic email sending

> [card] [Attachments](https://github.com/resend/resend-examples/tree/main/go-resend-examples/examples/with_attachments)
>
> Send emails with file attachments

> [card] [Inline Images (CID)](https://github.com/resend/resend-examples/tree/main/go-resend-examples/examples/with_cid_attachments)
>
> Embed inline images using CID

> [card] [Templates](https://github.com/resend/resend-examples/tree/main/go-resend-examples/examples/with_template)
>
> Send emails using Resend hosted templates

> [card] [Scheduling](https://github.com/resend/resend-examples/tree/main/go-resend-examples/examples/scheduled_send)
>
> Schedule emails for future delivery

> [card] [Prevent Threading](https://github.com/resend/resend-examples/tree/main/go-resend-examples/examples/prevent_threading)
>
> Prevent email threading on Gmail

> [card] [Audiences](https://github.com/resend/resend-examples/tree/main/go-resend-examples/examples/audiences)
>
> Manage contacts and audiences

> [card] [Domains](https://github.com/resend/resend-examples/tree/main/go-resend-examples/examples/domains)
>
> Create and manage sending domains

> [card] [Inbound Webhooks](https://github.com/resend/resend-examples/tree/main/go-resend-examples/examples/inbound)
>
> Receive and process inbound emails

> [card] [Double Opt-in](https://github.com/resend/resend-examples/tree/main/go-resend-examples/examples/double_optin)
>
> Double opt-in subscription flow

> [card] [Chi App](https://github.com/resend/resend-examples/tree/main/go-resend-examples/chi_app)
>
> Full Chi web framework application

> [card] [Gin App](https://github.com/resend/resend-examples/tree/main/go-resend-examples/gin_app)
>
> Full Gin web framework application
