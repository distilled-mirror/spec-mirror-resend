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

When you create a Resend account, you are automatically the administrator of a default team. You can rename your team, add a custom team avatar, and more.

Your Resend account can belong to multiple teams. You can create new teams (with a pro plan), or accept an invitation from a team administrator to join an existing team. Each team is distinct, with its own API keys, billing, and usage.

## Invite new members to a team

**1. Navigate to your Team Settings**

Visit the [**Team Settings** Dashboard
page](https://resend.com/settings/team).

**2. Click **Invite****

**3. Input an email address and select a role for the new member.**

**Members** have access to manage emails, domains and webhooks.

**Admins** have all Member permissions plus the ability to invite users, update
payments, and delete the team.

**4. Click **Invite**.**

The new member will receive an email invitation to join the team.

## Switch between teams in the Resend Dashboard

Users who belong to multiple teams can see which team they are currently viewing in the top left corner of the Resend dashboard.

To switch between teams:

**1. Click on the name of the current team in the top left corner of any Resend Dashboard page.**

A dropdown menu will appear, listing all the teams you belong to.

**2. Select a team**

Select a team to switch to it.

## Add a team avatar

**1. Navigate to your Team Settings**

Visit the [**Team Settings** Dashboard page](https://resend.com/settings/team).

**2. Click **Upload Image** next to the avatar placeholder.**

**3. Upload Image**

Upload an image file to use as the team avatar.

<video autoPlay muted loop playsinline src="https://mintcdn.com/resend/OWNnQaVDyqcGyhhN/images/team-avatars.mp4?fit=max&auto=format&n=OWNnQaVDyqcGyhhN&q=85&s=65055e2c2d2652e8791f2aa997f4cb1e" />

## Change team member roles

As an admin of your team, you can change the role of members in your team.

**1. Navigate to your Team Settings**

Visit the [**Team Settings** Dashboard page](https://resend.com/settings/team).

**2. Find the user you want to change.**

**3. Change the user's role**

Select the more options button  and choose **Change role**.

![Change role popover visible for team member](https://mintcdn.com/resend/OWNnQaVDyqcGyhhN/images/how-can-i-change-team-roles-1.png?fit=max\&auto=format\&n=OWNnQaVDyqcGyhhN\&q=85\&s=656430ad540c2b6143998583b2a71c97)

Upon confirmation, your team member will be given the new role.

## Check team members' MFA status

The **Enabled MFA** column on your [**Team Settings**](https://resend.com/settings/team) page shows a checkmark next to each member who has multi-factor authentication (MFA) enabled. Every member of the team can see this column, not just admins.

Admins can [require MFA for every member of the team](https://resend.com/docs/knowledge-base/how-can-i-add-mfa.md#mfa-for-your-team), or allow individual members to choose to [enable MFA for their own account](https://resend.com/docs/knowledge-base/how-can-i-add-mfa.md).

Admins can use the [**Member MFA**](https://resend.com/docs/dashboard/settings/security.md#member-mfa) check to see who still needs MFA in Resend. If your team enforces MFA, the check includes everyone, even members who [must use single sign-on (SSO)](https://resend.com/docs/dashboard/settings/sso.md#enforce-sso).

## Require MFA for your team

Admins can require MFA for the whole team from [**Team Settings**](https://resend.com/settings/team):

1. Enable MFA on your own [**Profile**](https://resend.com/profile) page first.
2. Under **Multi-factor authentication (MFA)**, click **Enforce MFA**.

When enforcement is turned on, members without MFA get an email and a shared 7-day deadline from that moment. After the deadline, members without MFA can't access the team until they enable MFA. For more information, see [how to add MFA](https://resend.com/docs/knowledge-base/how-can-i-add-mfa.md).

Admins can click **Stop enforcing MFA**, type `STOP ENFORCING MFA`, and confirm to turn the requirement off. Members no longer need MFA to access the team. Anyone who already uses MFA keeps it on their account.

## Use a separate team for staging or another product

A separate team keeps one environment, brand, or client apart from another. Teams don't share resources or billing: everything you create in a team, from API keys and domains to contacts and Broadcasts, stays in that team.

A domain can be active on only one team at a time. To move one, see [Transfer a domain between teams](https://resend.com/docs/dashboard/domains/manage-domains.md#transfer-a-domain-between-teams). A subdomain, such as `staging.example.com`, counts as its own domain, so you can verify it on a different team.

Every team you create after your first one needs a paid plan. See [Create a new team](#create-a-new-team).

If you send email on behalf of your own customers, see [Multi-tenant setup](https://resend.com/docs/knowledge-base/setting-up-resend-for-multi-tenants.md) to choose between one account for every tenant and a separate account for each.

## Create a new team

Creating a new team for your existing account is a paid feature.

When you create a new team, you can choose the transactional email or marketing plan that best fits your needs.

**1. Click on the **team name** in the top left corner of any Resend page.**

A dropdown menu will appear, listing all the teams you belong to and the
option to create a new team.

**2. Click **Create Team**.**

**3. Input a team name and click **Continue**.**

**4. Select a plan for your team and click **Checkout**.**

## Leave a Resend team

You can leave a team by following these steps:

**1. Navigate to your Team Settings**

Visit the [**Team Settings** Dashboard
page](https://resend.com/settings/team).

**2. Find your name in the list of members.**

Under members, click on&#x20;

&#x20;

next to your name for more options.

**3. Select **Leave Team**.**

Upon confirmation, you will leave your team.

> [!NOTE]
>
> If you are the last member of the team, leaving will permanently delete the
> team and all its data. You will be prompted to confirm this action by typing
> **DELETE**. If the team still has other members, but you are the only admin,
> you will be prompted to promote another member to admin before leaving.

## Delete a Team

To delete a Resend team and all team data:

**1. Navigate to your Team Settings**

Visit the [**Team Settings** Dashboard
page](https://resend.com/settings/team).

**2. Click **Delete Team**.**

Upon confirmation, Resend will delete your team and all your team data.

> [!WARNING]
>
> Please note that this action is not reversible, so please proceed with
> caution.
