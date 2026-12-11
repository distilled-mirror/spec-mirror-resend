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

# Send emails with Resend CLI

> Learn how to send your first email using the Resend CLI.

## Prerequisites

Before you start, you'll need:

* A Resend [API key](https://resend.com/docs/create-an-api-key.md)
* A [verified domain](https://resend.com/docs/add-a-domain.md)

## Guide

**1. Install**

> [tab] cURL
>
> ```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
> curl -fsSL https://resend.com/install.sh | bash
> ```

> [tab] npm
>
> ```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
> npm install -g resend-cli
> ```

> [tab] Homebrew
>
> ```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
> brew install resend/cli/resend
> ```

> [tab] PowerShell (Windows)
>
> ```powershell theme={"theme":{"light":"github-light","dark":"vesper"}}
> irm https://resend.com/install.ps1 | iex
> ```

**2. Authenticate**

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
resend login
```

**3. Send email**

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
resend emails send \
  --from "Acme <onboarding@resend.dev>" \
  --to delivered@resend.dev \
  --subject "Hello World" \
  --text "Sent from my terminal."
```

## Next steps

> [card] [CLI Reference](https://resend.com/docs/cli.md)
>
> Explore the full command reference, authentication options, and CI/CD
> examples.
