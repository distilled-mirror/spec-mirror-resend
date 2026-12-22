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

# Create an API key

> Get started sending emails by creating an API key

## Resend API keys

Your app uses an API key to authenticate requests to Resend. Keep the key private. If you're connecting an AI agent, you can [use OAuth instead](https://resend.com/docs/ai-onboarding.md#set-up-access).

## Create an API Key

You can create API keys in four ways:

* in the [**API keys** Dashboard page](https://resend.com/docs/dashboard/api-keys/introduction.md)
* using the [Resend API](https://resend.com/docs/api-reference/api-keys/create-api-key.md)
* with a [Resend CLI command](https://resend.com/docs/cli.md#api-keys)
* with the [Resend MCP server](https://resend.com/docs/mcp-server.md)

To create a new API Key from the Resend Dashboard:

**1. In your Resend Dashboard, navigate to the API keys page.**

**2. Click the Create API Key button.**

**3. Provide a name for your API Key.**

Choose a name (maximum 50 characters) to identify your key.

**4. Select a permission for your API key.**

Choose **"Sending access"** to grant access to only sending emails unless your key needs full access to Resend’s API to create, delete, get, and update any resource. See the [difference in API key permissions](https://resend.com/docs/dashboard/api-keys/permissions.md).

This [API key permission](https://resend.com/docs/api-reference/api-keys/create-api-key.md#param-permission) can be updated at any time [in the Dashboard](https://resend.com/docs/dashboard/api-keys/introduction.md#edit-api-key-details).

**5. (Optional) Restrict sending to a specific domain**

If you selected **"Sending access"**, you can further choose the domain you want to restrict access to.

![Add API Key modal in the Resend Dashboard](https://mintcdn.com/resend/ABWmVTZIHGIFNTFD/images/dashboard-api-keys-add.png?fit=max\&auto=format\&n=ABWmVTZIHGIFNTFD\&q=85\&s=1ecfaf7a2d2a780b826f941078e427b5)

> [!NOTE]
>
> For security reasons, you can only view the API Key once. Learn more about
> [API key best practices](https://resend.com/docs/knowledge-base/how-to-handle-api-keys.md).

## Use the API key in your code

Set `RESEND_API_KEY` as a server-side environment variable before you start your app.

* **In production:** Add the key to your hosting provider's secret settings or configure your secrets manager to supply it at startup.
* **Locally:** Set the variable in your terminal or your editor's run configuration. If you use a `.env` file, add it to `.gitignore` and make sure your framework or runtime loads it.

Never put the key in source code, expose it to the browser, or paste it into chat.

See the [quickstart for your language or framework](https://resend.com/docs/introduction.md#quickstart) or the [AI builder guides](https://resend.com/docs/ai-onboarding.md#ai-builder-guides) for setup instructions.

## Learn more

> [card] [Manage API keys](https://resend.com/docs/dashboard/api-keys/introduction.md)
>
> View, create, edit, delete, and manage your API keys.

> [card] [API key best practices](https://resend.com/docs/knowledge-base/how-to-handle-api-keys.md)
>
> Learn about best practices for managing your API keys.

## Next steps

> [card] [Add a domain](https://resend.com/docs/add-a-domain.md)
>
> Add and verify a domain you own to start sending emails.

> [card] [Quickstart tutorials](https://resend.com/docs/introduction.md)
>
> Send your first transactional email with a quick tutorial for your language
> or framework.
