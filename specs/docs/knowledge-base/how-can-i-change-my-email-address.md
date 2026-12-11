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

# How to change your Resend email address

> How to change the email address associated with your Resend account.

> [!NOTE]
>
> If you signed up with Google or GitHub, you can't change your account's email
> address on the Profile page. Instead, [invite the new email address as a team
> member](https://resend.com/docs/dashboard/settings/team.md) with the Admin role. Once the new user can
> sign in, you can remove the old user from the team. Your API keys, domains,
> and settings stay with the team.

To change the email address associated with your Resend account:

1. Navigate to your [**Profile**](https://resend.com/profile) page.
2. Under **Your email**, enter your new email address in the **Email address** field.
3. Click the **Update email** button.

After clicking **Update email**, you will be signed out and two confirmation emails will be sent:

* **To your new email address**: An email with the subject "Confirm email change for Resend" asking you to confirm the update.
* **To your current email address**: An email with the subject "Request to change your email" asking you to confirm the request.

Click the confirmation link in both emails to complete the email change. Once both confirmations are complete, you can log in with your new email address.
