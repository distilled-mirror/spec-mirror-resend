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

# How to delete your Resend account

> How to request your Resend account and data to be deleted.

To delete your Resend account, navigate to your [Profile Settings](https://resend.com/profile) and scroll to the **Delete account** section.

If you're associated with any teams, you'll be automatically prompted to leave or delete them before you can delete your account. Once all teams are removed, you can proceed with account deletion.

After confirmation, your account and all associated data will be queued for permanent deletion.

> [!WARNING]
>
> This action is not reversible, so please proceed with caution.

## Understanding Accounts vs Teams

A **Resend Account** is your login method (email address) used to access Resend. A **Resend Team** is the environment where your API keys, domains, and email data are stored.

* You can only have one Account, but you can be part of multiple Teams
* To delete your Account, you must first leave or delete all Teams you're associated with

## Deleting a Team

If you want to delete a team (rather than leaving it), see [How to delete your Resend team](https://resend.com/docs/knowledge-base/how-can-i-delete-my-team).
