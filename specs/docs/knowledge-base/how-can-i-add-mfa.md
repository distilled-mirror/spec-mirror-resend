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

# How to add multi-factor authentication to your Resend account

> How to enable and disable multi-factor authentication (MFA) or two-factor authentication (2FA) on your Resend account, save your recovery code, and what to do if you lose your device.

Multi-factor authentication (MFA), also called two-factor authentication (2FA), adds an extra layer of security by requiring a second verification factor when you sign in.

## Enable MFA

To enable MFA on your Resend account:

1. Navigate to your [**Profile**](https://resend.com/profile) page.
2. Click **Enable MFA**.
3. If Resend asks you to verify it's you, enter the code it emails to the address you sign in with.
4. Scan the QR code with your preferred authenticator app.
5. Enter the code provided by the authenticator app.
6. Copy the recovery code Resend shows you, store it, and click **I've saved my recovery code**.

Once MFA is enabled, you'll be asked for a code from your authenticator app whenever you sign in. Actions that ask you to verify it's you, such as disabling MFA, also use your authenticator app instead of an emailed code.

### If the MFA setup verification email does not arrive

* Each code expires after 10 minutes, and only the code in the newest email works. Click **Send new code** and use the code from that email.
* If you created your account with GitHub or Google, the dialog may offer to sign in again with that account instead of entering a code.
* If the newest code still doesn't arrive, [contact support](https://resend.com/help).

### If MFA setup does not finish

Start MFA setup again from your [**Profile**](https://resend.com/profile/authentication) page. Resend discards the unfinished setup, along with its QR code and key, so a key you shared by mistake stops working. Finish every step without leaving the setup page, within 10 minutes of entering the emailed code. After that, Resend shows `Your verification expired. Start MFA setup again.`

## Save your recovery code

If you lose access to your authenticator app, your recovery code turns off MFA so you can sign in and set it up again. The code works once, and Resend shows it only when you turn on MFA. Store it somewhere other than the device that holds your authenticator app, such as a password manager.

If you turned on MFA before recovery codes were introduced on 8 October 2026, your account has no recovery code yet. Generate one from your [**Profile**](https://resend.com/profile) page while you can still sign in.

## Disable MFA

To disable MFA on your Resend account:

1. Navigate to your [**Profile**](https://resend.com/profile) page.
2. Click **Disable MFA** and type `DISABLE MFA` to confirm.
3. If Resend asks you to verify it's you, enter the code from your authenticator app.

After disabling MFA, you can sign in with your email and password without an authenticator code.

If any team you belong to requires MFA, Resend blocks disabling it on your account until an admin turns the requirement off or you leave that team.

## If you change or lose your device

* **Changing phones:** while you can still sign in, click **Disable MFA** on your [**Profile**](https://resend.com/profile) page, then click **Enable MFA**, scan the new QR code with the authenticator app on your new device, and save the new recovery code.
* **Codes rejected:** use the entry your authenticator app created for Resend, not an entry for another service, and set your phone's clock to update automatically.
* **Device lost:** enter your recovery code when Resend asks for your authenticator code. MFA is turned off, you are signed in, and you can turn MFA on again with your new device. Without a recovery code, a password reset does not remove MFA, and another team member, including an admin, cannot reset it for you. Resend support can remove MFA after verifying that you own a domain on the account. See [Locked out by MFA: lost authenticator device](https://resend.com/docs/guides/account/locked-out-by-mfa.md) for the steps.

## MFA for your team

Admins can require MFA for everyone on a team from [**Team Settings**](https://resend.com/settings/team). Each member still enables MFA on their own [**Profile page**](https://resend.com/profile).

### Require MFA for your team

1. Enable MFA on your own [**Profile**](https://resend.com/profile) page first. Only admins with MFA can enforce MFA for their team.
2. Navigate to [**Team Settings**](https://resend.com/settings/team).
3. Under **Multi-factor authentication (MFA)**, click **Enforce MFA**.

When enforcement is turned on, members without MFA get an email and a shared **7-day** deadline from that moment. Anyone who joins during those 7 days shares the same deadline (they don't get the original enable email). After the deadline, members without MFA can't access the team in the Dashboard until they enable it.

### Turn off the requirement

Admins can click **Stop enforcing MFA** in Team Settings, type `STOP ENFORCING MFA`, and confirm. Members no longer need MFA to access the team. Anyone who already uses MFA keeps it on their account.

### Check who has MFA

Every member can see the **Enabled MFA** column on the [**Team Settings**](https://resend.com/settings/team) page. See [Managing Teams](https://resend.com/docs/dashboard/settings/team.md) for details.
