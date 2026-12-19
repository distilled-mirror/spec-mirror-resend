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

# API key permissions

> Learn what Full access and Sending access API keys can do, and which endpoints each one can call.

Every API key has one of two permissions. You choose the permission when you [create the key](https://resend.com/docs/create-an-api-key.md), and change it later [in the Dashboard](https://resend.com/docs/dashboard/api-keys/introduction.md#edit-api-key-details).

## Full access

A **Full access** key (`full_access` in the API) can create, read, update, and delete any resource on your account, and it can send email from any verified domain.

Use it for code that manages Resend itself, such as creating domains, managing contacts, or creating other API keys.

## Sending access

A **Sending access** key (`sending_access` in the API) can only send email. It can't read the emails you've sent or received, your contacts, or any other resource on your account.

You can also restrict a Sending access key to a single domain. The key can then send only from that domain, and use only the inboxes on that domain.

Most applications only need to send, so use Sending access unless your code needs more. If a Sending access key leaks, it can't be used to read your data. See more on [how to keep API keys secure](https://resend.com/docs/knowledge-base/how-to-handle-api-keys.md) and [how to handle a leaked API key](https://resend.com/docs/knowledge-base/how-to-handle-a-leaked-api-key.md).

## OAuth scopes

There are two equivalent [scopes available for OAuth clients](https://resend.com/docs/guides/building-a-resend-oauth-client.md#scopes). An OAuth token with the `emails:send` scope has the same permissions as an API key with the `sending_access` permission. A token with the `full_access` scope is equivalent to an API key with the `full_access` permission.

## Endpoint access

A Sending access key can call only the endpoints below. A Full access key can call every endpoint.

| Endpoint | Full access | Sending access |
| - | - | - |
| [Send Email](https://resend.com/docs/api-reference/emails/send-email.md) | | |
| [Send Batch Emails](https://resend.com/docs/api-reference/emails/send-batch-emails.md) | | |
| [Send Broadcast](https://resend.com/docs/api-reference/broadcasts/send-broadcast.md) | | |
| [Reply to Thread Email](https://resend.com/docs/api-reference/inboxes/reply-thread-email.md) | | |
| [Create Draft](https://resend.com/docs/api-reference/inboxes/create-draft.md) | | |
| [Send Draft](https://resend.com/docs/api-reference/inboxes/send-draft.md) | | |
| All other endpoints | | |

When a Sending access key calls any other endpoint, the API returns a `401` [`restricted_api_key`](https://resend.com/docs/api-reference/errors#restricted_api_key) error.

That includes [Forward Thread Email](https://resend.com/docs/api-reference/inboxes/forward-thread-email.md). Forwarding sends email, but it needs Full access because it must read a stored email and its attachments before it can send them to new recipients.

> [!TIP]
>
> OAuth scopes match these permissions: the `emails:send` scope works like
> Sending access, and the `full_access` scope works like Full access. See
> [Building a Resend OAuth
> client](https://resend.com/docs/guides/building-a-resend-oauth-client.md#scopes).
