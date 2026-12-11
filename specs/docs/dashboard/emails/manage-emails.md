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

# View and manage emails

> An introduction to managing your sent emails with Resend.

## Manage your sent emails

After you've sent or scheduled your first email, your emails appear in the [**Emails** Dashboard page](https://resend.com/emails). You can [view email details](#view-email-details), [share a public version](#share-email-link), [view email logs](#see-associated-logs), and more.

You can also manage your scheduled and sent emails using Resend's code tools including the [MCP server](https://resend.com/docs/mcp-server.md), [API endpoints](https://resend.com/docs/api-reference/emails/send-email.md) and [CLI commands](https://resend.com/docs/cli.md#emails) for tasks such as listing, sending, updating, and canceling emails.

## View email details

See all the metadata associated with a sent or scheduled email, including the sender address, recipient address, subject, and more from the [**Emails** Dashboard page](https://resend.com/emails). Select any email to view its details.

![Email Details](https://mintcdn.com/resend/JHWt09hsc7E33HK2/images/dashboard-emails-item.png?fit=max\&auto=format\&n=JHWt09hsc7E33HK2\&q=85\&s=406e90f545d6b4f4289cd86311a2642a)

Each email contains a **Preview**, **Plain Text**, and **HTML** version to visualize the content of your sent email in its various formats.

## Understand email events

Here are all the events that can be associated with an email:

* `bounced` - The recipient's mail server rejected the email. ([Learn more about bounced emails](https://resend.com/docs/dashboard/emails/email-bounces.md))
* `canceled` - The scheduled email was canceled (by user).
* `clicked` - The recipient clicked on a link in the email.
* `complained` - The email was successfully delivered to the recipient's mail server, but the recipient marked it as spam.
* `delivered` - Resend successfully delivered the email to the recipient's mail server.
* `delivery_delayed` - The email couldn't be delivered to the recipient's mail server because a temporary issue occurred. Delivery delays can occur, for example, when the recipient's inbox is full, or when the receiving email server experiences a transient issue. Resend keeps retrying automatically for up to 14 hours. If the recipient's mail server still hasn't accepted the email by then, it's marked as `bounced`.
* `failed` - The email failed to be sent.
* `opened` - The recipient opened the email. ([Open rates are not always accurate](https://resend.com/docs/knowledge-base/why-are-my-open-rates-not-accurate.md))
* `queued` - The email created from Broadcasts or Batches is queued for delivery.
* `scheduled` - The email is scheduled for delivery.
* `sent` - The email was sent successfully.
* `suppressed` - The email was not sent because the recipient is on the suppression list. ([Learn more about the suppression list](https://resend.com/docs/knowledge-base/why-are-my-emails-landing-on-the-suppression-list.md))

## Share email link

You can share a public link of a sent email, which is valid for 48 hours. Anyone with the link can view the email.

To share a link, click on the **dropdown menu** , and select **Share email**.

![Email - Share Link Option](https://mintcdn.com/resend/JHWt09hsc7E33HK2/images/dashboard-emails-share-option.png?fit=max\&auto=format\&n=JHWt09hsc7E33HK2\&q=85\&s=1e3019a33d90161bc41a77817e2a54c5)

Copy the URL and share it with your team members.

![Email - Share Link Modal](https://mintcdn.com/resend/X9PImr4lu4mKo3Cs/images/dashboard-emails-share-modal.png?fit=max\&auto=format\&n=X9PImr4lu4mKo3Cs\&q=85\&s=26ec7bc493175030c8f99a2022774de3)

Anyone with the link can view the email without authenticating for 48 hours.

![Email - Share Link Item](https://mintcdn.com/resend/JHWt09hsc7E33HK2/images/dashboard-emails-share-item.png?fit=max\&auto=format\&n=JHWt09hsc7E33HK2\&q=85\&s=05c438ac1b5e0721475b3f028a6f6934)

You can also create share links programmatically using the [Share Email API](https://resend.com/docs/api-reference/emails/share-email.md).

## See associated logs

Check all the logs associated with an email to help you troubleshoot any issues with the request itself.

To view the logs, click on the dropdown menu, and select "View log".

![Email - View Logs Option](https://mintcdn.com/resend/JHWt09hsc7E33HK2/images/dashboard-emails-log-option.png?fit=max\&auto=format\&n=JHWt09hsc7E33HK2\&q=85\&s=ad69ba9d638fe43f62974a0d76b1e01e)

This will take you to logs, where you can see all the logs associated with the email.

![Email - View Logs Item](https://mintcdn.com/resend/JHWt09hsc7E33HK2/images/dashboard-emails-log-item.png?fit=max\&auto=format\&n=JHWt09hsc7E33HK2\&q=85\&s=936f066559e1ae477523be37aa959f90)

## Export your data

Admins can download your data in CSV format for the following resources:

* Emails
* Broadcasts
* Contacts
* Segments
* Domains
* Logs
* API keys

> [!NOTE]
>
> Currently, exports are limited to admin users of your team.

To start, apply filters to your data and click on the "Export" button. Confirm your filters before exporting your data.

<video autoPlay muted loop playsinline src="https://mintcdn.com/resend/OWNnQaVDyqcGyhhN/images/exports.mp4?fit=max&auto=format&n=OWNnQaVDyqcGyhhN&q=85&s=1149ee4e83b4414e75a0ecaa92774c38" />

If your exported data includes 1,000 items or less, the export will download immediately. For larger exports, you'll receive an email with a link to download your data.

All admins on your team can securely access the export for 7 days. Unavailable exports are marked as "Expired."

> [!NOTE]
>
> All exports your team creates are listed in the
> [Exports](https://resend.com/exports) page under **Settings** > **Team** >
> **Exports**. Select any export to view its details page. All members of your
> team can view your exports, but only admins can download the data.

## API Reference

For complete API documentation, see the [Sending API reference](https://resend.com/docs/api-reference/emails/send-email.md).
