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

# Verified Domains

> An introduction to verified domains in Resend.

## Verified domains

Resend sends emails using a domain you own, not a shared or public domain. You must [add and verify at least one domain](https://resend.com/docs/add-a-domain.md) to send emails with Resend. You can optionally [configure your domain to receive emails](https://resend.com/docs/dashboard/receiving/custom-domains.md).

You can add and verify multiple [subdomains](#subdomains) from the same root domain (e.g., `newsletter.example.com` and `account.example.com`) to identify different sending purposes and still assure recipients and inbox providers that the emails come from you. This can protect the sending reputation of your transactional emails from any negative recipient response to your marketing emails, and allows you to configure different domain settings such as open and click tracking for each subdomain.

## Domain features

When you add a domain, you can choose to:

* Enable [open and click tracking](https://resend.com/docs/dashboard/domains/tracking.md) for your emails.
* Configure [Enforced Transport Layer Security (TLS)](https://resend.com/docs/dashboard/domains/tls.md) to ensure that you only send encrypted emails.
* Set a custom subdomain for the [Return-Path address](https://resend.com/docs/dashboard/domains/custom-return-path.md).
* Choose which [geographical region](https://resend.com/docs/dashboard/domains/regions.md) to send emails from to reach your recipients sooner.

After your domain is verified, you can:

* Send and receive emails [using any email address at your domain](https://resend.com/docs/knowledge-base/how-do-I-create-an-email-address-or-sender-in-resend.md) without any extra configuration.
* Implement [Domain-based Message Authentication, Reporting, and Conformance (DMARC)](https://resend.com/docs/dashboard/domains/dmarc.md) and [Brand Indicators for Message Identification (BIMI)](https://resend.com/docs/dashboard/domains/bimi.md) to build trust and improve inbox placement.

## Subdomains

Send your emails from one or more subdomains (e.g., `updates.example.com`) instead of your root domain to isolate your sending reputation and to clearly communicate your intent to your recipients.

> [!NOTE]
>
> If you're [moving email from another provider](#moving-from-another-provider)
> that already sends from an address with an established reputation, keep that
> address instead.

You must [add each subdomain](https://resend.com/docs/add-a-domain.md) individually, and they will be displayed in the [**Domains** Dashboard page](https://resend.com/domains) as separate entries where you can manage and configure them independently.

There are several benefits to sending from a subdomain:

* **Sender intent:** clearly communicate your intent to your recipients, increasing trust through transparency.
* **Reputation control:** Using separate subdomains can help segment sending reputation.
* **Configuration settings**: [Enabling open and click tracking](https://resend.com/docs/dashboard/domains/tracking.md) for your marketing emails, while keeping it disabled for your important transactional emails such as password resets.

Subdomains of your main domain also help reinforce your brand identity and build trust with inbox providers.

Domains that look like your main brand but aren’t actually your main brand (e.g., `example-alerts.com` instead of `alerts.example.com`) can appear suspicious to spam filters and confusing to your recipients. Inbox providers may flag them as phishing or spoofing attempts, and your users are more likely to ignore, delete, or even report the emails as spam.

### Moving from another provider

If you already send emails from an address with an established reputation, keep sending from that address when you switch to Resend to preserve your reputation history. Follow the [existing domain warm up plan](https://resend.com/guides/email/deliverability/warm-up#existing-domain) to avoid any spikes in email volume that might be concerning to inbox service providers.

If you have only sent a few emails, or you send irregularly, your domain has little history to lose if you start sending from a new subdomain in Resend, such as `news.example.com`. Follow the [new domain warm up plan](https://resend.com/guides/email/deliverability/warm-up#new-domain) to maximize your deliverability right from the start.

If you keep using an established email address for your marketing emails, add a new subdomain for your transactional emails (such as `auth.example.com`) and warm it up. This keeps your existing sender reputation for marketing emails, which are more likely to benefit from your history than transactional emails.

## Domain management

You can view and manage your domains from the [Domains Dashboard page](https://resend.com/domains). The Dashboard allows all members of your team to create, verify, retrieve, update, and delete your domains.

You can also manage your sending and receiving domains using the [API](https://resend.com/docs/api-reference/domains/create-domain.md), the [CLI](https://resend.com/docs/cli.md#domains), or the [MCP server](https://resend.com/docs/mcp-server.md).

Learn more about [managing your domains](https://resend.com/docs/dashboard/domains/manage-domains.md).

## Related Guides

See how to use Resend's verified domain features.

> [card] [Manage domains](https://resend.com/docs/dashboard/domains/manage-domains.md)

> [card] [Implement DMARC](https://resend.com/docs/dashboard/domains/dmarc.md)

> [card] [Enable Tracking](https://resend.com/docs/dashboard/domains/tracking.md)

> [card] [Enforced TLS](https://resend.com/docs/dashboard/domains/tls.md)

> [card] [Custom return path](https://resend.com/docs/dashboard/domains/custom-return-path.md)

> [card] [Choose region](https://resend.com/docs/dashboard/domains/regions.md)

> [card] [Claim a domain](https://resend.com/docs/dashboard/domains/claim.md)

> [card] [DNS provider guides](https://resend.com/docs/knowledge-base/introduction.md#dns-guides)
