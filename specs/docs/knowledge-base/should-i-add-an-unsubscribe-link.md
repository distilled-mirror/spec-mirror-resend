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

# Do you need to add an unsubscribe link to all of your emails sent with Resend?

> When an unsubscribe link is required, and how to add one.

Transactional emails are generally exempt from including an unsubscribe link. Unlike marketing emails, transactional emails serve a functional purpose, such as account confirmation, password resets, and order confirmations.

If an email is more about nurturing your relationship with customers than a specific action they took, treat it as marketing and include the link. See [what counts as transactional or marketing email](https://resend.com/docs/email-types.md) for examples.

Marketing and other bulk email must include an unsubscribe link. Resend's [Acceptable Use Policy](https://resend.com/legal/acceptable-use#appropriate-mailing-lists) requires every bulk send to:

* Include a valid address and company name
* Explicitly disclose why you are contacting the recipient
* Provide a frictionless way to opt out (unsubscribe), and honor the request within 7 days

You may send an email that is marketing in nature through Resend's Transactional API. Sending through the Transactional API still requires compliance with email marketing regulations.

Laws enforced by the FTC and GDPR prioritize giving recipients a clear way to give and withdraw their consent to receiving email marketing content. Additionally, not having an option for opting out of emails risks recipients complaining or marking the email as spam, which can hurt your reputation as a sender.

Here is more on how to [manually add and manage unsubscribe links](https://resend.com/docs/dashboard/emails/add-unsubscribe-to-transactional-emails.md).

If you're using [Resend Broadcasts or Automations](https://resend.com/docs/dashboard/audiences/managing-unsubscribe-list.md), Resend will automatically handle unsubscribe requests once you include `{{{RESEND_UNSUBSCRIBE_URL}}}` in your email. You can include the Unsubscribe Footer in your Broadcasts, which will be automatically replaced with the correct link for each contact, or use `{{{RESEND_UNSUBSCRIBE_URL}}}` as a link target if you want to customize the unsubscribe footer.
