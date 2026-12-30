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

# Send emails with PHP

> Learn how to send your first email using the Resend PHP SDK.

## Prerequisites

Before you start, you'll need:

* A Resend [API key](https://resend.com/docs/create-an-api-key.md)
* A [verified domain](https://resend.com/docs/add-a-domain.md)

Prefer watching a video? Check out this video walkthrough below.

[YouTube video player](https://www.youtube.com/embed/vJRJ7b4QJHw)

## Guide

**1. Install**

Get the Resend PHP SDK.

```bash Composer theme={"theme":{"light":"github-light","dark":"vesper"}}
composer require resend/resend-php
```

**2. Set your API key**

Set `RESEND_API_KEY` in your [server environment](https://resend.com/docs/create-an-api-key.md#use-the-api-key-in-your-code) before running your app. The examples read it with `getenv('RESEND_API_KEY')`.

**3. Send email using HTML**

The easiest way to send an email is by using the `html` parameter.

```php index.php theme={"theme":{"light":"github-light","dark":"vesper"}}
<?php

require __DIR__ . '/vendor/autoload.php';

$resend = Resend::client(getenv('RESEND_API_KEY'));

$resend->emails->send([
  'from' => 'Acme <onboarding@resend.dev>',
  'to' => ['delivered@resend.dev'],
  'subject' => 'hello world',
  'html' => '<strong>it works!</strong>',
]);
```

## Examples

> [card] [Basic Send](https://github.com/resend/resend-examples/tree/main/php-resend-examples/src/send)
>
> Basic, batch, and prevent-threading send

> [card] [Attachments](https://github.com/resend/resend-examples/tree/main/php-resend-examples/src/attachments)
>
> File attachments and inline images (CID)

> [card] [Scheduling](https://github.com/resend/resend-examples/tree/main/php-resend-examples/src/scheduling)
>
> Schedule emails for future delivery

> [card] [Templates](https://github.com/resend/resend-examples/tree/main/php-resend-examples/src/templates)
>
> Send emails using Resend hosted templates

> [card] [Double Opt-in](https://github.com/resend/resend-examples/tree/main/php-resend-examples/src/double-optin)
>
> Double opt-in subscription flow

> [card] [Inbound Webhooks](https://github.com/resend/resend-examples/tree/main/php-resend-examples/src/inbound)
>
> Receive and process inbound emails

> [card] [Audiences](https://github.com/resend/resend-examples/tree/main/php-resend-examples/src/audiences)
>
> Manage contacts and audiences

> [card] [Domains](https://github.com/resend/resend-examples/tree/main/php-resend-examples/src/domains)
>
> Create and manage sending domains

> [card] [Symfony App](https://github.com/resend/resend-examples/tree/main/php-resend-examples/symfony_app)
>
> Full Symfony web application
