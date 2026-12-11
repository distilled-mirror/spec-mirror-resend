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

# What counts as email consent?

> Learn what valid email permission looks like and why it matters.

Resend's [Acceptable Use Policy](https://resend.com/legal/acceptable-use) requires that every recipient has explicitly opted in to receive email from you. This applies on every plan and in every country, even where local law allows sending without consent.

This guide explains what valid email permission looks like, why it matters, and how to set it up properly.

## Why consent matters

Having someone's email address is not the same as having their permission to email them. Sending to people who didn't ask to hear from you causes deliverability problems, especially for marketing or bulk messages.

Mailbox providers like Gmail and Outlook closely monitor how recipients react to your emails, paying special attention to whether people mark your emails as spam. High complaint rates or low overall engagement signal that your messages weren’t wanted, which can hurt your reputation and lead to filtering, blocking, or delivery issues.

## What *doesn’t* count as permission

None of these count as consent:

* Including a clause in your Terms of Service that says users “agree to receive emails”
* Using a **pre-checked** box on your signup form for marketing messages
* Assuming someone is opted in unless they unsubscribe
* Cold or B2B outreach to people who never signed up, even where local laws, regulations, or customs allow it without prior recorded explicit consent
* Purchased, rented, or scraped contact lists
* Addresses published on a website, in a directory, or in a company register
* Past customers or buyers who never agreed to receive this type of email; an existing business relationship on its own is not consent
* Addresses someone else entered for the recipient, such as a member, friend, or parent
* Consent the recipient gave to another company or platform

In other words, if the recipient didn't ask you for this type of email, you don't have their consent.

## What *does* count as permission

Valid consent means the recipient **clearly and knowingly agreed** to receive the specific kind of email you're sending.

[According to GDPR](https://gdpr-info.eu/recitals/no-32/) (and general best practices), consent must be:

* **Freely given** – without pressure, bundling, or tricks
* **Specific** – clearly describes the type of messages the user will receive
* **Informed** – the user knows who you are and how you’ll use their data
* **Unambiguous** – requires an active opt-in (like checking a box)

In other words, recipients must be able to consent to each message type from a particular sender.

## What happens if you send without consent

If you send to recipients who didn’t explicitly opt in, here’s what can happen:

1. Some of those people will **mark the message as spam**.
2. Mailbox providers may **block your mail or filter it to the spam folder**.
3. If your spam complaint or bounce rate stays high, [Resend may **pause sending on your account**](https://resend.com/legal/acceptable-use) until it comes down, so your domain's reputation isn't damaged further while you fix your list.

## How to collect consent

The easiest way to get consent is to **ask for it clearly and separately**. Add an unchecked checkbox to your signup form, like this:

>  Yes, I want to receive product updates and occasional marketing emails

**Requirements for the opt-in:**

* Keep it **optional** and **unchecked** by default
* Use wording that is clear and specific about what the recipient is opting in to
* Only send emails that match what the recipient opted in to
* Place it outside of your Terms of Service
* Include a one-click unsubscribe link in every email

![Example of a consent checkbox and unsubscribe link](https://mintcdn.com/resend/lyl6PQTYhtWhUjuS/images/what-counts-as-email-consent.jpeg?fit=max\&auto=format\&n=lyl6PQTYhtWhUjuS\&q=85\&s=db80d9ae5b8eae269c0f7237d0f92ef0)

## Get more help

Following best practices helps everyone: your recipients, your deliverability, and the health of the email ecosystem. When you start with clear consent, your messages are the ones people are *glad* to receive.

Resend does not pre-approve use cases or grant exceptions; see [Does Resend approve use cases or make exceptions?](https://resend.com/docs/knowledge-base/does-resend-approve-use-cases.md).
