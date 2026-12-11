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

# How to cancel a Broadcast

> Cancel a scheduled Broadcast or stop one that is still sending.

You can cancel a Broadcast that is scheduled or still sending. When you cancel a Broadcast, here's what happens based on its status:

* `scheduled` → `draft`: no emails are sent. You can update the Broadcast and reschedule it to be sent.
* `queued` → `canceled`: emails that have already been sent are not affected, but any emails still in the queue will no longer be sent.

## Cancel a Broadcast

1. Go to [Broadcasts](https://resend.com/broadcasts) and open the scheduled or sending Broadcast.
2. Click **Cancel** on the Broadcast page.

Resend then returns a scheduled Broadcast to `draft`, or halts delivery to the remaining recipients if the Broadcast is sending.

You can also [cancel a Broadcast via the API](https://resend.com/docs/api-reference/broadcasts/cancel-broadcast.md).

> [!NOTE]
>
> Canceling is only available while a Broadcast is `scheduled` or `queued`.
> Emails that have already been sent cannot be recalled.

## Related pages

* [Managing Broadcasts](https://resend.com/docs/dashboard/broadcasts/introduction.md)
* [Broadcast statuses](https://resend.com/docs/dashboard/broadcasts/manage-broadcasts.md#understand-broadcast-statuses)
