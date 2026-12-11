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

# Send emails with Bolt.new and Resend

> Learn how to add the Resend integration to your Bolt.new project.

[Bolt.new](https://bolt.new) is a platform for building full-stack web and mobile apps via chat. You can add Resend in a Bolt.new project by asking the chat to add email sending with Resend.

![adding the Resend integration to a Bolt.new chat](https://mintcdn.com/resend/ABWmVTZIHGIFNTFD/images/bolt-new-integration.png?fit=max\&auto=format\&n=ABWmVTZIHGIFNTFD\&q=85\&s=702a20abddc5efbf7b7d0b3e25c431ed)

## Guide

**1. Add your Resend API key**

To use Resend with Bolt.new, you'll need to add a Resend API key, which you can create in the [Resend Dashboard](https://resend.com/api-keys). Do not share your API key with others or expose it in the browser or other client-side code.

> [!NOTE]
>
> To safely store your Resend API key, use a `.env` file. You may need to
> include this instruction in your prompt to bolt.new. Learn more about
> [handling API keys](https://resend.com/docs/knowledge-base/how-to-handle-api-keys.md).

**2. Add a custom domain to your Resend account**

By default, you can only send emails to your own email address.

To send emails to other email addresses:

1. Add a [custom domain to your Resend account](https://resend.com/docs/add-a-domain.md).
2. Add the custom domain to the `from` field in the `resend` function in Bolt.new (or ask the chat to update these fields).

Get more help adding a custom domain in [Resend's documentation](https://resend.com/docs/dashboard/domains/introduction.md).
