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

# Send emails with Neon Functions

> Learn how to send your first email using Neon Functions.

## Prerequisites

Before you start, you'll need:

* A Resend [API key](https://resend.com/docs/create-an-api-key.md)
* A [verified domain](https://resend.com/docs/add-a-domain.md)

Make sure you have the [Neon CLI](https://neon.com/docs/cli/install) installed and a Neon project.

## Guide

**1. Create the function**

Log in, link your directory to your Neon project, then scaffold the function from Neon's `resend-email` template and install its dependencies:

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
neon login
neon link
neon functions new resend-email
npm install @neon/config @neon/env
npm install resend
```

**2. Set up environment variables**

Add your Resend values to `.env.local`:

```bash .env.local theme={"theme":{"light":"github-light","dark":"vesper"}}
RESEND_API_KEY=re_your_api_key
RESEND_FROM="Acme <hello@mail.example.com>"
RESEND_FUNCTION_TOKEN=your_random_token
```

`RESEND_FROM` must be an address on your verified domain. Callers send `RESEND_FUNCTION_TOKEN` as `Authorization: Bearer <token>`, because Neon Function URLs are public. It must be at least 32 characters, so generate one with `openssl rand -hex 32`.

**3. Deploy and send email**

Deploy the function with your environment variables and print its URL:

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
neon deploy --env .env.local
neon functions get resendemail
```

Call the function URL to send an email:

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -s https://<function-url>/send \
  -H "Authorization: Bearer your_random_token" \
  -H 'Content-Type: application/json' \
  -d '{
    "to": "delivered@resend.dev",
    "subject": "Hello from Neon",
    "text": "This was sent by a Neon Function."
  }'
```

To run it locally first, use `neon dev` and send the same request to `http://localhost:8787/send`.

> [!NOTE]
>
> For the full walkthrough, see the [Neon integration
> guide](https://resend.com/docs/guides/neon-integration.md) and Neon's [Resend
> guide](https://neon.com/docs/guides/resend).

## Examples

> [card] [Neon Functions Example](https://github.com/resend/resend-examples/tree/main/neon-resend-examples/functions)
>
> See the full source code.
