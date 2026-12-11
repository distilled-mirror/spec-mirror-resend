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

# Managing unsubscribed Contacts

> Learn how to check and remove recipients who have unsubscribed from your marketing emails.

## Managing unsubscribes

A Contact's [**Subscribed** status](#subscription-statuses) is a global setting that enables or disables sending [Broadcasts](https://resend.com/docs/dashboard/broadcasts/introduction.md).

When you include [Resend's unsubscribe link placeholder](https://resend.com/docs/dashboard/broadcasts/editor.md#broadcast-unsubscribe-link) in your Broadcasts or Automations, Resend will automatically handle your Contact's unsubscribe flow for you and ensure that your Contact subscription statuses are up to date.

However, unsubscribed Contacts will not be removed from your account. Manually or programmatically deleting Contacts who no longer want to receive your emails is a key part of [maintaining audience hygiene](https://resend.com/docs/knowledge-base/audience-hygiene.md) and keeping your Contact list clean, valid, and engaged.

It's essential to update your Contact list when someone unsubscribes to maintain a good sender reputation.

Benefits of managing your unsubscribe list:

* reduces the likelihood of your emails being marked as spam
* improves deliverability for any other marketing or transactional emails you send

> [!TIP]
>
> Whenever possible, [add a Topic to your
> Broadcast](https://resend.com/docs/dashboard/contacts/introduction.md#topics). This allows your Contact
> to unsubscribe from only specific types of emails (instead of unsubscribing
> from all Broadcasts and Automation emails from your team).

You can also [include an unsubscribe link in transactional emails](https://resend.com/docs/dashboard/emails/add-unsubscribe-to-transactional-emails.md) where Resend does not manage your Contacts.

## Subscription Statuses

The [**Contacts** Dashboard view](https://resend.com/audience) shows the global subscription status of each Contact. This status determines whether or not Resend will send email to the Contact.

![Unsubscribe Statuses](https://mintcdn.com/resend/2SHIfycCcJlAJEpt/images/audiences-contacts-intro.png?fit=max\&auto=format\&n=2SHIfycCcJlAJEpt\&q=85\&s=82101b2b495815ad50f8b7eb823876bd)

* **Subscribed**: The Contact will receive Broadcasts sent to any Segment they belong to, and to any Topics they are subscribed to.
* **Unsubscribed**: The Contact will not receive Broadcasts or Automation emails, even if they are subscribed to individual Topics. Transactional emails sent through the API or SMTP are still delivered, unless the request includes a `topic_id` the Contact has opted out of.

## Delete unsubscribed Contacts

To delete your unsubscribed Contacts using the Dashboard:

**1. View your list of Contacts**

Navigate to the [**Contacts** Dashboard view](https://resend.com/audience).

**2. Filter by unsubscribed status**

Click on the **All subscriptions** filter next to the search bar, then
select **Unsubscribed**.

**3. Bulk delete**

Select all Contacts then click the **Delete** button in the bulk actions
bar.

You can also retrieve a list of unsubscribed Contacts to delete via the [Contacts API](https://resend.com/docs/api-reference/contacts/list-contacts.md) or with a [Contacts CLI command](https://resend.com/docs/cli.md#contacts).

## API Reference

For complete API documentation, see the [Contacts API reference](https://resend.com/docs/api-reference/contacts/list-contacts.md).
