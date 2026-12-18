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

# How to set up end-to-end testing with e2e

> e2e is a framework that helps you test your whole app flow.

This is a guide for setting up end-to-end testing with Next.js, Resend and [e2e](https://e2e.com/).

The application you will build sends verification codes over email. The tests will drive a browser, use a real email address connected to your Resend account, and test that emails are really sent and received.

Note that these tests will use your Resend account to send and receive emails which count towards your Resend quota. You should use a testing [subdomain](https://resend.com/docs/dashboard/domains/introduction.md#subdomains) to isolate these emails from your main sending domains.

## Guide

You will need two email addresses for these tests. One email is used by the application to send out emails, the second is your test email that will be used to receive inbound emails so that the full application can be tested from end to end.

The full example application is available in the [Resend examples GitHub repository](https://github.com/resend/resend-examples/tree/main/e2e-resend-examples/typescript).

The key steps are set out below.

**1. Create an action to send an email**

This action will be called by a form in the front-end. It reads an email address from the body of the request, generates a 6-digit code, and uses the Resend API to [send the code in an email](https://resend.com/docs/api-reference/emails/send-email.md) from an address you specify in your environment.

```ts app/actions.ts theme={"theme":{"light":"github-light","dark":"vesper"}}
'use server';

import { Resend } from 'resend';
import { randomInt } from 'node:crypto';

export type FormState = { error?: string };

const resend = new Resend(process.env.RESEND_API_KEY);

export async function sendCode(
  _prev: FormState,
  formData: FormData,
): Promise<FormState> {
  const email = String(formData.get('email') ?? '')
    .trim()
    .toLowerCase();

  const code = randomInt(0, 1_000_000).toString().padStart(6, '0');

  const { error } = await resend.emails.send({
    from: process.env.RESEND_FROM_EMAIL ?? '',
    to: email,
    subject: `Your verification code is ${code}`,
    text: `Your verification code is ${code}. It expires in 10 minutes.\n\nIf you didn't request this, you can ignore this email.`,
    html: `<div style="font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;max-width:480px;margin:0 auto;padding:32px 24px;color:#111">
      <h1 style="font-size:20px;font-weight:600;margin:0 0 16px">Verify your email</h1>
      <p style="font-size:14px;line-height:24px;margin:0 0 24px">Enter this code to verify your email address. It expires in 10 minutes.</p>
      <p style="font-family:ui-monospace,Menlo,monospace;font-size:32px;font-weight:600;letter-spacing:8px;background:#f4f4f5;border-radius:8px;padding:16px;text-align:center;margin:0 0 24px">${code}</p>
      <p style="font-size:12px;color:#71717a;margin:0">If you didn't request this, you can ignore this email.</p>
    </div>`,
  });

  if (error) {
    console.error('Failed to send verification email', error);
    return { error: "We couldn't send the email. Try again." };
  }

  await storeCodeInSession(code);

  return {};
}
```

**2. Create an action to check the code**

Once the user receives the code in their email inbox they need to copy it into a form and submit that back to the server to check. This action performs that check.

```ts app/actions.ts theme={"theme":{"light":"github-light","dark":"vesper"}}
import { timingSafeEqual } from 'node:crypto';

export async function verifyCode(
  _prev: FormState,
  formData: FormData,
): Promise<FormState> {
  const input = String(formData.get('code') ?? '').replace(/\s/g, '');
  const code = await getCodeFromSession();

  if (!/^\d{6}$/.test(input)) {
    return { error: 'Enter the 6 digit code from the email.' };
  }

  const matches = timingSafeEqual(Buffer.from(input), Buffer.from(code));

  if (!matches) {
    return { error: `That code is incorrect.` };
  }

  await setSessionToVerified();

  return {};
}
```

**3. Call the action from a form**

You need a form for the user to enter their email address for verification. Set the action of the form to the `sendCode` action from above.

```tsx app/forms.tsx theme={"theme":{"light":"github-light","dark":"vesper"}}
'use client';

import { type FormState, sendCode } from './actions';
import { useActionState } from 'react';

const initialState: FormState = {};

export function EmailForm({ notice }: { notice?: string | undefined }) {
  const [state, action, pending] = useActionState(sendCode, initialState);
  const error = state.error ?? notice;

  return (
    <form action={action} className="form">
      <label htmlFor="email" className="label">
        Email address
      </label>
      <input
        id="email"
        name="email"
        type="email"
        autoComplete="email"
        placeholder="you@example.com"
        required
        className="input"
      />
      {error && (
        <p role="alert" className="error">
          {error}
        </p>
      )}
      <button type="submit" className="button" disabled={pending}>
        {pending ? 'Sending…' : 'Send code'}
      </button>
    </form>
  );
}
```

**4. Verify the code in another form**

Once the user receives the code, they need to enter it back into a form in the application. Create this form with the `verifyCode` action from above.

```tsx app/forms.tsx theme={"theme":{"light":"github-light","dark":"vesper"}}
'use client';

import { type FormState, verifyCode } from './actions';
import { useActionState } from 'react';

const initialState: FormState = {};

export function CodeForm() {
  const [state, action, pending] = useActionState(verifyCode, initialState);

  return (
    <form action={action} className="form">
      <label htmlFor="code" className="label">
        Verification code
      </label>
      <input
        id="code"
        name="code"
        type="text"
        inputMode="numeric"
        autoComplete="one-time-code"
        pattern="\d{6}"
        maxLength={6}
        placeholder="000000"
        required
        className="input code-input"
      />
      {state.error && (
        <p role="alert" className="error">
          {state.error}
        </p>
      )}
      <button type="submit" className="button" disabled={pending}>
        {pending ? 'Verifying…' : 'Verify'}
      </button>
    </form>
  );
}
```

**5. Initialize e2e**

In your app's directory run:

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
npx e2e init
```

Choose **Web**, and skip the AI provider for now. (These tests don't require an LLM, but e2e supports interacting with the app through an agent. You can delete the example test in `tests/example.e2e.ts`.)

Open `e2e.config.ts` and add some additional config.

Outside of the config, register your Resend API key in the environment as a secret. This ensures that the key is replaced in test logs with `<secret:resend>`.

```ts e2e.config.ts theme={"theme":{"light":"github-light","dark":"vesper"}}
import { registerProviderKey } from 'e2e/agent';

registerProviderKey('resend', process.env.RESEND_API_KEY);
```

In the app config, add the environment variables that need to appear in the app's environment:

```ts e2e.config.ts theme={"theme":{"light":"github-light","dark":"vesper"}}
export default {
  targets: [
    {
      engine: web(),
      app: {
        url: 'http://localhost:3000',
        command: ci
          ? { executable: 'pnpm', args: ['run', 'start'] }
          : {
              executable: 'pnpm',
              args: ['run', 'dev'],
              reuseExisting: true,
              inheritEnv: [
                'RESEND_API_KEY',
                'RESEND_FROM_EMAIL',
                'SESSION_SECRET',
              ],
            },
      },
    },
  ],
} satisfies E2EConfig;
```

**6. Write some test helpers**

To help test this project with e2e, write some test helpers that will provide an inbox to your tests. The `Inbox` type will provide a property and two functions:

* `address` a unique email address, based on one you provide in the environment, that the test will send emails to
* `waitForEmail` polls your inbound emails waiting for the one the app sent to arrive
* `readCode` opens the email content and extracts the code

```ts tests/support/inbox.ts theme={"theme":{"light":"github-light","dark":"vesper"}}
export type Inbox = {
  /** The address to type into the app. */
  address: string;
  /** Waits until an email to `address` has been received. */
  waitForEmail: () => Promise<void>;
  /** Reads the 6 digit code from the email received at `address`. */
  readCode: () => Promise<string>;
};
```

To generate the unique email address, provide an email address, using a test domain, in the environment as the `E2E_INBOX_ADDRESS`. This function will add a random tag to the email address to make it easier to filter later.

```ts tests/support/inbox.ts theme={"theme":{"light":"github-light","dark":"vesper"}}
import { randomUUID } from 'node:crypto';

function uniqueAddress() {
  const [local, domain] = process.env
    .E2E_INBOX_ADDRESS!.toLowerCase()
    .split('@');
  if (!local || !domain) {
    throw new Error('E2E_INBOX_ADDRESS must be a full email address');
  }
  return `${local}+${randomUUID().slice(0, 8)}@${domain}`;
}
```

You need a function that can try to find a received email using the [list received emails endpoint](https://resend.com/docs/api-reference/emails/list-received-emails.md). You can filter the emails returned by the endpoint using the [`to` parameter](https://resend.com/docs/api-reference/emails/list-received-emails#param-to), in this case we filter by our uniquely generated email address.

```ts tests/support/inbox.ts theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

async function findReceivedEmailId(resend: Resend, address: string) {
  const { data, error } = await resend.emails.receiving.list({
    to: [address],
    limit: 1,
  });
  if (error) {
    throw new Error(`Listing received emails failed: ${error.message}`);
  }
  return data.data[0]?.id;
}
```

With these ingredients, you can extend an e2e test with a new object of type `Inbox`. When this is extended test is used, each test will have access to an `inbox` object within the test.

The `inbox` object generates a new unique test email address using the function from above. The test is extended through the use of the `use` function that is passed in when the test is run.

```ts tests/support/inbox.ts theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';
import { test } from '@e2e-dev/web';
import { expect } from 'e2e';

export const inboxTest = test.extend<{ inbox: Inbox }>({
  inbox: async ({}, use) => {
    const resend = new Resend(process.env.RESEND_API_KEY);
    const address = uniqueAddress();

    await use({
      address,
      waitForEmail: async () => {
        await expect
          .poll(() => findReceivedEmailId(resend, address), {
            timeout: 60_000,
            interval: 2_000,
            message: `No email arrived at ${address}`,
          })
          .toBeDefined();
      },
      readCode: async () => {
        const id = await findReceivedEmailId(resend, address);
        if (!id) {
          throw new Error(`No email has been received at ${address}`);
        }

        const { data: email, error } = await resend.emails.receiving.get(id);
        if (error) {
          throw new Error(`Fetching received email failed: ${error.message}`);
        }

        const code = (email.text ?? email.subject).match(/\b(\d{6})\b/)?.[1];
        if (!code) {
          throw new Error(`The email to ${address} holds no 6 digit code`);
        }
        return code;
      },
    });
  },
});
```

The `waitForEmail` function uses [e2e's `expect.poll`](https://e2e.com/docs/reference/expect#polling-a-value) to keep checking until the email has arrived.

The `readCode` function fetches the email and extracts the 6-digit code from the contents.

**7. Write the tests**

This example test uses the extended test object that we defined above. It opens the app, fills in the form with the email address of the test inbox, and submits the form. Then it waits for the email to arrive at the email address, extracts the code, and fills in the form to verify the email.

```ts tests/email-verification.e2e.ts theme={"theme":{"light":"github-light","dark":"vesper"}}
import { beforeEach, describe } from '@e2e-dev/web';
import { expect } from 'e2e';
import { inboxTest as test } from './support/inbox';

describe('email verification', { tags: ['verification'] }, () => {
  beforeEach(async ({ app }) => {
    await app.open('/');
  });

  test('verifies the email with the code from the inbox', async ({
    screen,
    inbox,
  }) => {
    await screen.getByLabel('Email address').fill(inbox.address);
    await screen.getByRole('button', 'Send code').tap();
    await screen.getByRole('heading', 'Check your inbox').waitFor();
    await inbox.waitForEmail();
    const code = await inbox.readCode();

    await screen.getByLabel('Verification code').fill(code);
    await screen.getByRole('button', 'Verify').tap();
    await screen.getByRole('heading', 'Email verified').waitFor();

    await expect(screen.getByRole('main')).toContainText(
      `${inbox.address} has been verified.`,
    );
  });
});
```

See the e2e API reference for more on the [test object](https://e2e.com/docs/reference/test), [expectations](https://e2e.com/docs/reference/expect), and how to use the [screen](https://e2e.com/docs/reference/screen).

**8. Run the tests**

Execute the tests with:

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
pnpm test:e2e
```

## Full Example

> [card] [Example repo](https://github.com/resend/resend-examples/tree/main/e2e-resend-examples/typescript)
>
> See the full source code.
