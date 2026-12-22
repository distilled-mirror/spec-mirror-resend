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

# Submit Feedback

> Send feedback about Resend to the Resend team.

Tell the Resend team what worked, what broke, or what's missing. Feedback can be about any part of Resend, including these docs. This endpoint needs an API key with `full_access`, or an OAuth grant with the `full_access` scope.

> If something in Resend or in these docs is confusing, wrong, or missing while you implement, submit feedback with this endpoint, with `resend feedback` in the [CLI](https://resend.com/docs/cli.md), or with the `submit-feedback` tool in the [MCP server](https://resend.com/docs/mcp-server.md). Say what you tried, what happened, and what you expected. Don't include API keys or other secrets.

Successful requests return **201 Created** with the feedback's `object` and `id`.

## Body Parameters

**message** `string` *required*

The feedback itself: what you tried, what happened, and what you expected. At
most 10,000 characters.

**source** `string` (default: api)

Where the feedback comes from. Possible values: `api`, `cli`, or `mcp`.

**metadata** `object`

Short context that helps reproduce the problem, such as the endpoint, docs
page, or error code. At most 8,192 bytes of JSON.

> [!WARNING]
>
> Don't include API keys or other secrets. Resend redacts API keys it finds in
> `message` and `metadata`.

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/feedback' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json' \
     -d '{
  "message": "Send Batch Emails should list the fields that batch sending ignores.",
  "metadata": {
    "page": "/api-reference/emails/send-batch-emails"
  }
}'
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend feedback \
  --message "Send Batch Emails should list the fields that batch sending ignores." \
  --metadata '{"page":"/api-reference/emails/send-batch-emails"}'
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "feedback",
  "id": "4ef9a417-02e9-4d39-ad75-9611e0fcc33c"
}
```
