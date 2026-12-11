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

# Managing Teams

> Manage your account across multiple teams

Resend allows multiple teams to be managed under a single email address. Each team is distinct, with its own API keys, billing, and usage.

## Inviting new members to a team

1. Navigate to your [**Team Settings**](https://resend.com/settings/team).
2. Click **Invite**. Input an email address and select a role (**Admin** or **Member**).
   * **Members** have access to manage emails, domains and webhooks.
   * **Admins** have all Member permissions plus the ability to invite users, update payments, and delete the team.
3. The new member will receive an email invitation to join the team.

## Add a team avatar

1. Navigate to your [**Team Settings**](https://resend.com/settings/team).
2. Click **Upload Image** next to the avatar placeholders.
3. Upload an image file to use as the team avatar.

<video autoPlay muted loop playsinline src="https://mintcdn.com/resend/OWNnQaVDyqcGyhhN/images/team-avatars.mp4?fit=max&auto=format&n=OWNnQaVDyqcGyhhN&q=85&s=65055e2c2d2652e8791f2aa997f4cb1e" />

## Switching between teams

After accepting an invite from the account owner, users can switch between teams:

1. Click on the **team name** in the top left corner of any Resend page.
2. A dropdown menu will appear, listing all the teams you belong to.
3. Select a team to switch between them.

![image](https://mintcdn.com/resend/OWNnQaVDyqcGyhhN/images/teams-toggle.png?fit=max\&auto=format\&n=OWNnQaVDyqcGyhhN\&q=85\&s=d873d8c43f65af895d4fb025648f59d9)

## Change the team member roles

As an admin of your team, you can change the role of members in your team.

1. Navigate to your [**Team Settings**](https://resend.com/settings/team).
2. Find the user you want to change.
3. Select the more options button  and choose **Change role**.

![Change role popover visible for team member](https://mintcdn.com/resend/OWNnQaVDyqcGyhhN/images/how-can-i-change-team-roles-1.png?fit=max\&auto=format\&n=OWNnQaVDyqcGyhhN\&q=85\&s=656430ad540c2b6143998583b2a71c97)

Upon confirmation, your team member will be given the new role.

## Check team members' MFA status

Any team member can view the MFA enabled state for everyone in [**Team Settings**](https://resend.com/settings/team).

In the **Enabled MFA** column, a checkmark identifies each member with multi-factor authentication (MFA) enabled.

## Require MFA for your team

Admins can require MFA for the whole team from [**Team Settings**](https://resend.com/settings/team):

1. Enable MFA on your own [**Profile**](https://resend.com/profile) page first.
2. Under **Multi-factor authentication (MFA)**, click **Enable MFA**.

When enforcement is turned on, members without MFA get an email and a shared 7-day deadline from that moment. After the deadline, members without MFA can't access the team until they enable MFA. For more information, see [how to add MFA](https://resend.com/docs/knowledge-base/how-can-i-add-mfa.md).

Admins can click **Disable MFA** to turn the requirement off. Members no longer need MFA to access the team. Anyone who already uses MFA keeps it on their account.

## Leave your Resend team

You can leave your team by following these steps:

1. Navigate to your [**Team Settings**](https://resend.com/settings/team).
2. Under members, click on  next to your name for more options.
3. Select the **Leave Team** button.

Upon confirmation, you will leave your team.

> [!NOTE]
>
> If you are the last member of the team, leaving will permanently delete the
> team and all its data. You will be prompted to confirm this action by typing
> **DELETE**. If the team still has other members, but you are the only admin,
> you will be prompted to promote another member to admin before leaving.
