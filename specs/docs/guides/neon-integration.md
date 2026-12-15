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

# Get Started with Resend and Neon

> Send Managed Better Auth and app emails from Neon, and store email events in Neon Postgres.

[Neon](https://neon.com) is a serverless Postgres platform that includes Managed Better Auth and Neon Functions. This guide shows you how to:

* [Set up Resend](#set-up-resend)
* [Send Managed Better Auth emails](#send-managed-better-auth-emails)
  * [Send with custom SMTP](#send-with-custom-smtp)
  * [Send with webhooks](#send-with-webhooks)
* [Send emails from Neon Functions](#send-emails-from-neon-functions)
* [Store email events in Neon](#store-email-events-in-neon)
* [Get more help](#get-more-help)

## Set up Resend

To send emails from your Neon project, first add and verify a domain in Resend.

1. Go to [the Domains page](https://resend.com/domains) and click **Add Domain**.
2. Add your domain name. Use [a subdomain](https://resend.com/docs/dashboard/domains/introduction.md#subdomains) like `auth.example.com` instead of the root domain, so auth emails build their own sending reputation.
3. Add the DNS records to your DNS provider ([learn more about these records](https://resend.com/docs/dashboard/domains/introduction.md)).

   ![Resend Domains page](https://mintcdn.com/resend/_kGPo-rF0-rO9nI4/images/resend-domain-records.png?fit=max\&auto=format\&n=_kGPo-rF0-rO9nI4\&q=85\&s=24107151c9a59db661aca80c64338bfe)
4. Click **Verify DNS Records** to begin the verification process.

Then [create an API key](https://resend.com/docs/create-an-api-key.md) with sending access. You use it in every section below.

> [!NOTE]
>
> For a full walkthrough, see [Add a domain](https://resend.com/docs/add-a-domain.md). If verification
> takes longer than expected, see [what to do if your domain is not
> verifying](https://resend.com/docs/knowledge-base/what-if-my-domain-is-not-verifying.md).

## Send Managed Better Auth emails

Managed Better Auth sends verification codes, magic links, and password reset emails. By default, it uses a shared provider (`auth@mail.myneon.app`) meant for development and testing. For production, send these emails with Resend in one of two ways:

1. [Custom SMTP](#send-with-custom-smtp): the simplest option. It changes the sender address and keeps Neon's default email templates.
2. [Webhooks](#send-with-webhooks): full control over the content and design of each email.

### Send with custom SMTP

In the Neon Console, open your project's **Settings** > **Better Auth** page and select **Custom SMTP provider**. Enter these values, then click **Save**:

* **Host:** `smtp.resend.com`
* **Port:** `465`
* **Username:** `resend`
* **Password:** your Resend API key
* **Sender email:** an address on your verified domain, such as `noreply@auth.example.com`
* **Sender name:** the name your users see, such as `Acme`

> [!NOTE]
>
> A custom SMTP provider uses your sender address but still sends Neon's default
> email templates. Neon also requires a custom email provider if you want to use
> verification links instead of verification codes. See Neon's [Auth production
> checklist](https://neon.com/docs/auth/production-checklist#email-provider).

For a standalone version of these steps, see [Send emails using Managed Better Auth with SMTP](https://resend.com/docs/send-with-neon-managed-better-auth-smtp.md). For other ports and SMTP options, see [Send emails with SMTP](https://resend.com/docs/send-with-smtp.md).

### Send with webhooks

Webhooks give you full control over each email. When you subscribe to the `send.otp` or `send.magic_link` events, Managed Better Auth skips its default email and sends the event to your endpoint instead. Your handler then renders the email with [React Email](https://resend.com/docs/knowledge-base/template-emails-with-react-email.md) and sends it with Resend.

> [card] [Managed Better Auth example](https://github.com/resend/resend-examples/tree/main/neon-resend-examples/managed-better-auth)
>
> Start from this Next.js app. It verifies Neon's webhook signature and sends
> each auth email with React Email and Resend.

**1. Set up the example**

Clone the examples repository and install the app's dependencies:

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
git clone https://github.com/resend/resend-examples.git
cd resend-examples/neon-resend-examples/managed-better-auth
npm install
cp .env.example .env.local
```

**2. Add your environment variables**

Edit `.env.local` with your Resend API key, sender, and Neon Auth URL:

```bash .env.local theme={"theme":{"light":"github-light","dark":"vesper"}}
# Your Resend API key (get it from https://resend.com/api-keys)
RESEND_API_KEY="re_xxxxxxxxx"

# An address on your verified domain
EMAIL_FROM="My App <auth@mail.yourdomain.com>"

# Auth URL from the Neon Console (Settings > Better Auth > Project Info)
NEON_AUTH_BASE_URL="https://ep-xxx.neon.tech/neondb/auth"
```

| Variable | Description |
| - | - |
| `RESEND_API_KEY` | Your Resend API key. |
| `EMAIL_FROM` | The sender for every auth email. Use an address on your verified domain. |
| `NEON_AUTH_BASE_URL` | The Auth URL from **Settings** > **Better Auth** > **Project Info**. The app fetches Neon's signing keys from here. |

**3. Run the app**

Start the app and expose it with a tunnel such as ngrok, since Managed Better Auth only calls public HTTPS URLs:

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
npm run dev
ngrok http 3000
```

**4. Register the webhook in Neon**

In the Neon Console, go to **Settings** > **Better Auth** > **Webhooks**. Enable webhook delivery, set the **Webhook URL** to `https://<your-app>/api/webhooks/neon`, and subscribe to the `send.otp` and `send.magic_link` events.

Sign in with an email code or magic link, or reset a password, and the email arrives from Resend.

#### How the webhook handler works

The webhook route verifies the signature against the raw request body, then hands email events to `sendAuthEmail`. The example only sends email, so it rejects `send.otp` events that ask for text message (SMS) delivery with a `400`, which tells Neon not to retry:

```ts app/api/webhooks/neon/route.ts theme={"theme":{"light":"github-light","dark":"vesper"}}
import { sendAuthEmail } from '@/lib/email';
import { verifyNeonWebhook } from '@/lib/neon-webhook';

export async function POST(request: Request) {
  try {
    // Verify against the raw body: the signature covers these exact bytes.
    const rawBody = await request.text();
    const payload = await verifyNeonWebhook(rawBody, request.headers);

    // This example only sends email. A 4xx tells Neon not to retry.
    if (
      payload.event_type === 'send.otp' &&
      payload.event_data?.delivery_preference === 'sms'
    ) {
      return Response.json(
        { error: 'SMS codes are not supported' },
        { status: 400 },
      );
    }

    if (
      payload.event_type === 'send.otp' ||
      payload.event_type === 'send.magic_link'
    ) {
      await sendAuthEmail(payload);
    }

    return Response.json({ success: true });
  } catch (error) {
    const message = (error as Error).message;
    // Messages can include values from the request, so strip line breaks.
    console.error('Webhook error:', message.replace(/\n|\r/g, ''));
    return Response.json(
      { error: 'Webhook failed' },
      { status: message.includes('signature') ? 400 : 500 },
    );
  }
}
```

`sendAuthEmail` picks a React Email component from `emails/auth-emails.tsx` for each event and code or link type: sign-in code, magic link, email verification, or password reset. It then sends the email:

```ts lib/email.ts theme={"theme":{"light":"github-light","dark":"vesper"}}
export async function sendAuthEmail({
  event_id,
  event_type,
  user,
  event_data,
}: AuthEmailEvent) {
  const isOtp = event_type === 'send.otp';
  const type = `${event_type}:${isOtp ? event_data.otp_type : event_data.link_type}`;
  const value = isOtp ? event_data.otp_code : event_data.link_url;
  const email = EMAILS[type];
  // Neon skips its default email for this event, so fail instead of dropping it.
  if (!email || !value) {
    throw new Error(`No Resend email for ${type}`);
  }

  const resend = new Resend(process.env.RESEND_API_KEY);
  const { error } = await resend.emails.send(
    {
      from: process.env.EMAIL_FROM as string,
      to: user.email,
      subject: email.subject,
      react: email.render(value),
    },
    // Neon retries a failed delivery with the same event_id.
    { idempotencyKey: `neon-auth/${event_id}` },
  );
  // Resend returns errors instead of throwing them.
  if (error) {
    throw new Error(`Resend: ${error.message}`);
  }
}
```

A few details keep delivery reliable:

* **Idempotency key:** Neon retries a failed delivery with the same `event_id`, so the [idempotency key](https://resend.com/docs/dashboard/emails/idempotency-keys.md) `neon-auth/<event_id>` stops a retry from sending a second email.
* **Throw on error:** Neon skips its own email once you subscribe, so the function throws when there's no matching email or Resend returns an error. The route then responds with a `500` and Neon retries, instead of the email getting dropped.
* **Signature verification:** `lib/neon-webhook.ts` checks the Ed25519 signature in the `neon-better-auth-signature` headers against the keys at `NEON_AUTH_BASE_URL`, and rejects events older than 5 minutes.

To change the design or copy, edit the components in `emails/auth-emails.tsx`. For payload fields, retries, and signature details, see Neon's [Webhooks reference](https://neon.com/docs/auth/guides/webhooks) and its [Customizing Managed Better Auth with webhooks](https://neon.com/guides/neon-auth-webhooks-nextjs) guide.

## Send emails from Neon Functions

Neon Functions are serverless functions that run on your Neon branch. The Functions example is Neon's [`resend-email`](https://neon.com/functions/templates/resend-email) function template: an HTTP function that sends transactional email with the Resend Node.js SDK.

> [card] [Neon Functions example](https://github.com/resend/resend-examples/tree/main/neon-resend-examples/functions)
>
> Start from this function. It accepts a `POST /send` request and sends the
> email with Resend.

For a shorter version of these steps, see [Send emails with Neon Functions](https://resend.com/docs/send-with-neon-functions.md).

You need the [Neon CLI](https://neon.com/docs/cli/install), a Neon project, and a Resend API key with a verified domain.

**1. Set up the example**

Clone the examples repository, install the function's dependencies, and link it to your Neon project:

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
git clone https://github.com/resend/resend-examples.git
cd resend-examples/neon-resend-examples/functions
npm install
neon link
cp .env.example .env.local
```

To add the function to your own project instead, run `neon link` in your project if it isn't linked yet. Then scaffold the function from the template and install its dependencies:

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
neon functions new resend-email
npm install @neon/config @neon/env
npm install resend
```

**2. Add your environment variables**

Edit `.env.local` with your Resend values. The function doesn't use the Neon variables `neon link` may have written there.

```bash .env.local theme={"theme":{"light":"github-light","dark":"vesper"}}
RESEND_API_KEY=re_your_api_key
RESEND_FROM="Acme <hello@mail.example.com>"
RESEND_FUNCTION_TOKEN=your_random_token
```

| Variable | Description |
| - | - |
| `RESEND_API_KEY` | A Resend API key with permission to send email. |
| `RESEND_FROM` | A sender address on your verified domain, for example `Acme <hello@mail.example.com>`. |
| `RESEND_FUNCTION_TOKEN` | A random token of at least 32 characters that callers send as `Authorization: Bearer <token>`. Neon Function URLs are public, so the function requires it. Generate one with `openssl rand -hex 32`. |

`neon.ts` declares the function and marks all three variables as required, so `neon deploy` fails if one is missing:

```ts neon.ts theme={"theme":{"light":"github-light","dark":"vesper"}}
import { defineConfig } from '@neon/config/v1';

export default defineConfig({
  functions: {
    resendemail: {
      name: 'Send email with Resend',
      source: './functions/resendemail/index.ts',
      env: {
        RESEND_API_KEY: { value: process.env.RESEND_API_KEY, required: true },
        RESEND_FROM: { value: process.env.RESEND_FROM, required: true },
        RESEND_FUNCTION_TOKEN: {
          value: process.env.RESEND_FUNCTION_TOKEN,
          required: true,
        },
      },
    },
  },
});
```

**3. Deploy**

Deploy the function with your environment variables and print its URL:

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
neon deploy --env .env.local
neon functions get resendemail
```

**4. Send an email**

Call the function URL that `neon functions get` printed:

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -s https://<function-url>/send \
  -H "Authorization: Bearer your_random_token" \
  -H 'Content-Type: application/json' \
  -d '{
    "to": "delivered@resend.dev",
    "subject": "Hello from Neon",
    "text": "This was sent by a Neon Function."
  }'
```

The body takes `html`, `text`, or both. `to` can be one address or up to 50, and `replyTo` is optional. The function returns the Resend email `id`.

To run it locally first, use `neon dev` and send the same request to `http://localhost:8787/send`.

#### How the function works

`functions/resendemail/index.ts` checks the bearer token, validates the request body, and sends with `RESEND_FROM` as the sender. Resend returns errors instead of throwing them, so the function checks `error` and responds with a `502` when Resend rejects the message:

```ts functions/resendemail/index.ts theme={"theme":{"light":"github-light","dark":"vesper"}}
const { data, error } = await getClient(apiKey).emails.send({
  from,
  to,
  subject: body.subject.trim(),
  ...content,
  ...(typeof body.replyTo === 'string' ? { replyTo: body.replyTo } : {}),
});

if (error) {
  console.error('[resend-email] Resend rejected the message:', error);
  return Response.json(
    { error: 'Resend rejected the message', name: error.name },
    { status: 502 },
  );
}

return Response.json({ id: data?.id ?? null }, { status: 200 });
```

> [!WARNING]
>
> Resend only delivers emails sent from `onboarding@resend.dev` to your own
> account email address. Use a sender on your verified domain to send to other
> recipients.

For the full list of routes and error codes, see Neon's [Send email with Resend](https://neon.com/functions/templates/resend-email) template page.

## Store email events in Neon

Resend [webhooks](https://resend.com/docs/webhooks/introduction.md) notify your app when emails are sent, delivered, bounced, opened, or clicked. To keep a history of these events, store them in Neon Postgres.

The open-source [Resend Webhook Ingester](https://resend.com/docs/webhooks/ingester.md) includes a `/neon` endpoint that verifies each webhook and stores it in your Neon database. To set it up:

1. Clone the ingester and install its dependencies:

   ```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
   git clone https://github.com/resend/resend-webhooks-ingester.git
   cd resend-webhooks-ingester
   pnpm install
   ```

2. Add your webhook signing secret and Neon connection string to `.env.local`:

   ```env .env.local theme={"theme":{"light":"github-light","dark":"vesper"}}
   RESEND_WEBHOOK_SECRET=whsec_xxxxxxxxxxxxxxxxxxxxx
   NEON_DATABASE_URL=postgresql://user:password@ep-xyz.us-east-1.aws.neon.tech/database?sslmode=require
   ```

3. Run `schemas/postgresql.sql` from the ingester repository in your Neon database to create the event tables.

4. Deploy the ingester, then [add a webhook](https://resend.com/webhooks) in Resend that points to `https://example.com/neon` and select the events you want to store.

For the table structure and example queries, see the [Webhook Ingester](https://resend.com/docs/webhooks/ingester.md) docs. To build your own handler instead, see [how to store webhook data](https://resend.com/docs/webhooks/how-to-store-webhooks-data.md).

## Get more help

If you have any questions, please let us know at [support@resend.com](mailto:support@resend.com).
