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

# Security checks

> Review your team's security in the Dashboard, with the API, or with your AI agent.

Security checks review your team's members, multi-factor authentication (MFA), API keys, authorized apps, and SDK and CLI versions. Each check that fails explains the risk and how to fix it.

> [!WARNING]
>
> **Suspect unauthorized access?** [Sign out of other
> sessions](https://resend.com/docs/dashboard/settings/profile.md#sign-out-of-other-devices) and [review
> your API keys](https://resend.com/api-keys). Security checks can't confirm or
> rule out an account takeover.

## Use your AI agent

Connect your agent to the [remote MCP server](https://resend.com/docs/mcp-server.md#remote-mcp-server) and ask:

```text wrap theme={"theme":{"light":"github-light","dark":"vesper"}}
Review my team's security checks. Show when each check last ran.
Explain failures by severity. List unknown results separately.
Suggest fixes. Wait for my approval before making changes.
```

## Use the API

With a **Full access** API key, you can [list security checks](https://resend.com/docs/api-reference/security-checks/list-security-checks.md), [retrieve one check](https://resend.com/docs/api-reference/security-checks/retrieve-security-check.md), [list what a check flags and how to fix it](https://resend.com/docs/api-reference/security-checks/list-security-check-findings.md), and [run all checks again](https://resend.com/docs/api-reference/security-checks/run-security-checks.md).

* Use `status`, not [`finding_count`](https://resend.com/docs/api-reference/security-checks/retrieve-security-check#response). Alert on `failed` checks with `high` severity even when the count is `0`.
* `unknown` doesn't mean `passed`. See `description` for the reason.
* After a fix, [rerun checks](https://resend.com/docs/api-reference/security-checks/run-security-checks.md#check-for-new-results) and confirm each check's `updated_at` changed.

The API and MCP server return individual results, not the Dashboard score.

## Use the Dashboard

Open [**Settings → Security**](https://resend.com/settings/security) for your [score](#security-score). Select a failure under **Needs action** for fixes. **Done** lists passed and skipped checks. Click **API** for examples.

![Security tab showing a score of 81 out of 100 with API key permissions and API key usage under Needs action](https://mintcdn.com/resend/Caju-buMW8p5pkxI/images/security-checks-overview.png?fit=max\&auto=format\&n=Caju-buMW8p5pkxI\&q=85\&s=bd8fccf6796801587201ac3b87cab860)

## Checks

* **High**: [Team MFA enforcement](#team-mfa-enforcement), [Admin count](#admin-count), [Member MFA](#member-mfa)
* **Medium**: [API key permissions](#api-key-permissions), [Resend client versions](#resend-client-versions)
* **Low**: [Member sign-ins](#member-sign-ins), [API key usage](#api-key-usage), [Authorized app usage](#authorized-app-usage)

### Team MFA enforcement

Admins signed in with MFA can click **Enforce MFA** or [require MFA in Team Settings](https://resend.com/docs/dashboard/settings/team.md#require-mfa-for-your-team).

Everyone, including new members, shares one deadline: 7 days after enforcement starts. Afterward, team access requires MFA in Resend.

With team MFA off:

* If anyone can sign in without [single sign-on (SSO)](https://resend.com/docs/dashboard/settings/sso.md#enforce-sso), this check fails.
* If everyone must use SSO, both MFA checks appear under **Done** as **Skipped**. Neither affects your score. Resend can't verify MFA at your identity provider.

### Admin count

Teams of up to 10 members always pass. For 11 to 20 members, at most half can be admins. For larger teams, the limit is 30%.

Click **View admins** to see how many roles to change. Admins can [change other admins' roles](https://resend.com/docs/dashboard/settings/team.md#change-team-member-roles) to **Member** individually or in bulk.

### Member MFA

With team MFA on, Resend checks everyone. Otherwise, it skips only members marked **SSO required**.

If any of your teams has an active Vercel Marketplace or Stripe Projects integration, Resend checks your MFA on every team.

[Enable MFA](https://resend.com/docs/knowledge-base/how-can-i-add-mfa.md) in your [**Profile**](https://resend.com/profile). A registered passkey also counts.

Admins can click **Review members** to remove anyone who no longer needs access.

### API key permissions

This check flags **Full access** keys older than 30 days that only sent emails in the last 30 days. It needs 30 days of activity and skips keys managed by integrations.

In [**API Keys**](https://resend.com/api-keys), [change the permission](https://resend.com/docs/dashboard/api-keys/introduction.md#edit-api-key-details) to **Sending access** for keys that only need to send email.

### Resend client versions

This check fails if, over the last 7 days:

* At least 20% of [SDK](https://resend.com/docs/sdks.md) and [CLI](https://resend.com/docs/cli.md) requests came from versions a major release or more behind, or
* Any request came from a version with a known security issue.

Rust and .NET SDKs appear in the report but don't count. If you use only those SDKs, the check appears under **Not scored**.

The drawer shows which keys use each version. Select **Fix with AI → Copy prompt** for help upgrading.

![Node.js SDK versions, API keys using each version, and request counts for the last 7 days](https://mintcdn.com/resend/t0Wj8cgl0hZ8E5rB/images/security-checks-client-versions.png?fit=max\&auto=format\&n=t0Wj8cgl0hZ8E5rB\&q=85\&s=4eb2ccaa197b0d481a4dba5d5b03b436)

### Member sign-ins

Review members who joined over 90 days ago and haven't signed in within the last 90 days. Remove anyone who no longer needs access.

### API key usage

> [!WARNING]
>
> **Leaked key?** [Delete it
> immediately](https://resend.com/docs/knowledge-base/how-to-handle-a-leaked-api-key.md#delete-the-key-first).
> Don't wait for a security check.

Resend flags active keys older than 30 days with no activity in the last 30 days, excluding integration-managed keys.

For routine cleanup, check where each key is used before [deleting it](https://resend.com/docs/knowledge-base/how-to-handle-api-keys.md) individually or in bulk from the drawer.

**Fix with AI → Copy prompt** asks your agent to search your project and delete only keys you approve.

![API key usage drawer showing three inactive keys with two selected for deletion](https://mintcdn.com/resend/t0Wj8cgl0hZ8E5rB/images/security-checks-api-key-usage.png?fit=max\&auto=format\&n=t0Wj8cgl0hZ8E5rB\&q=85\&s=178a61e2b9e73deaec8fe88e6c43fa98)

### Authorized app usage

This check flags apps authorized over 30 days ago with no activity in the last 30 days, except those managed by Stripe Projects.

Revoke unused apps in the drawer or under **Authorized apps** in [**Team Settings**](https://resend.com/settings/team).

## Security score

High checks are worth 3 points, Medium 2, and Low 1. Your score is the percentage of points earned, rounded to a whole number.

The bar shows the highest severity among scored failures: **red** for High, **yellow** for Medium, **blue** for Low. **Green** means all scored checks passed.

Checks without results don't count. If none count, the Dashboard shows a dash.

In the screenshot, one Medium and one Low check fail. That's 13 of 16 points: **81** with a **yellow** bar.

### New checks

For 14 days, a **New** check counts only if it passes. Failures still appear under **Needs action**.

## Who can see the details

All team members see results. Only admins see affected members and authorized apps in the drawers. The API and MCP server return member counts, not names.

## How often checks run

On paid plans, checks run weekly by default. Only admins can change **Frequency**.

On the Free plan, **Frequency** is **Off**. Checks run once, for your [first report](#security-alerts). Click **Run checks** whenever you want new results.

| Frequency | Available on |
| - | - |
| Monthly or weekly | Pro, Scale, and Enterprise |
| Daily | Scale and Enterprise |
| Hourly | Enterprise |

If a downgrade removes the frequency you chose, checks run at the fastest one your plan includes, or stop on Free. Your choice applies again if you upgrade.

Click **Run checks** for fresh results, usually within a minute.

The Dashboard, API, and MCP server share [limits of 10 rechecks per hour and 50 per day](https://resend.com/docs/api-reference/security-checks/run-security-checks.md#limits) per team. Only newly queued rechecks count, including drawer fixes.

## Security alerts

Manage **Security alerts** in [**Profile → Email preferences**](https://resend.com/profile#email-preferences). Unsubscribing from all Resend emails also turns off alerts.

Admins who signed in within the last 90 days can receive:

* **First report**: Failing checks once your team is over 7 days old. No failures means no email.
* **New failures**: After the initial review, a previously passing or skipped check fails.

Each email lists up to three checks, highest severity first.

![First report email listing two failing checks and a Review security checks button](https://mintcdn.com/resend/h6LNHlQPuX8YnynI/images/security-checks-email.png?fit=max\&auto=format\&n=h6LNHlQPuX8YnynI\&q=85\&s=8253aefd70b91e910c61bcc529158bac)
