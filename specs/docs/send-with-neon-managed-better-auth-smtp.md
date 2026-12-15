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

# Send emails using Managed Better Auth with SMTP

> Learn how to send Neon Managed Better Auth emails through Resend SMTP.

[Neon Managed Better Auth](https://neon.com/docs/auth/overview) sends verification codes, magic links, and password reset emails. By default, it uses a shared provider meant for development and testing. Set Resend as its custom SMTP provider to send these emails from your own domain.

## Prerequisites

Before you start, you'll need:

* A Resend [API key](https://resend.com/docs/create-an-api-key.md)
* A [verified domain](https://resend.com/docs/add-a-domain.md)

## Set up Resend SMTP in Neon

In the Neon Console, open your project's **Settings** > **Better Auth** page and select **Custom SMTP provider**. Enter these values, then click **Save**:

* **Host:** `smtp.resend.com`
* **Port:** `465`
* **Username:** `resend`
* **Password:** your Resend API key
* **Sender email:** an address on your verified domain, such as `noreply@auth.example.com`
* **Sender name:** the name your users see, such as `Acme`

> [!NOTE]
>
> For the full setup guide, see Neon's [Resend
> guide](https://neon.com/docs/guides/resend) and the [Neon integration
> guide](https://resend.com/docs/guides/neon-integration.md).

## Customize email templates

A custom SMTP provider uses your sender address but still sends Neon's default email templates. To send your own content, use Managed Better Auth webhooks with React Email instead. See [Send with webhooks](https://resend.com/docs/guides/neon-integration.md#send-with-webhooks) in the Neon integration guide.

## Debugging email delivery

[Resend Logs](https://resend.com/logs) show delivery events for each auth email, such as delivered or bounced. Open events require [open tracking](https://resend.com/docs/dashboard/domains/tracking.md), which is disabled by default. For other ports and SMTP options, see [Send emails with SMTP](https://resend.com/docs/send-with-smtp.md).
