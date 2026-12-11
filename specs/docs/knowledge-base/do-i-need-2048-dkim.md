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

# Do You Need 2048-bit DKIM?

> Learn how 1024-bit and 2048-bit DKIM keys compare, why 1024-bit meets current requirements, and how Resend is moving to 2048-bit keys.

> [!NOTE]
>
> We're moving to 2048-bit DKIM keys and preparing for post-quantum signatures.
> Read [Resend and Post-Quantum Cryptography for
> Email](https://resend.com/blog/resend-and-post-quantum-cryptography-for-email)
> for what's changing and what it means for your domains.

**1024-bit DKIM meets every current requirement, so you don't need to take action today.**

Resend currently signs outbound mail with 1024-bit DKIM keys, which are RFC-compliant, accepted by every major mailbox provider, and satisfy the bulk sender requirements that inbox service providers enforce.

Today, you can't change the key length, and Resend doesn't rotate or regenerate keys on request. The key Resend creates when you add a domain stays with that domain, even if you delete the domain and add it again to that team. We're building an upgrade path to 2048-bit keys for existing domains.

## 1024-bit is RFC-compliant

[RFC 8301 §3.2](https://datatracker.ietf.org/doc/html/rfc8301#section-3.2) establishes 1024 bits as the minimum length verifiers must support and recommends signers use keys of at least 1024 bits. Mailbox providers including Gmail, Outlook, Yahoo, and Apple all accept 1024-bit DKIM signatures, and 1024-bit keys remain widely used across the industry for transactional and marketing mail.

## 1024-bit meets bulk sender requirements

The 2024 bulk sender requirements from Google, Yahoo, and Microsoft (which apply to anyone sending more than 5,000 messages per day to their users) require DKIM authentication alongside SPF and DMARC. **None of them mandate a specific DKIM key length**. 1024-bit DKIM signing fully satisfies these requirements, and Resend's domain setup gives you DKIM out of the box.

## 1024-bit vs 2048-bit keys

| | 1024-bit | 2048-bit |
| - | - | - |
| **Security** | Meets current RFC recommendations for email signing | Stronger cryptographic margin, better future-proofing |
| **Performance** | Faster signing and verification | More system resources required, can add latency |
| **DNS compatibility** | Fits comfortably in a single TXT record | Longer public key. Some DNS providers require splitting the record or hit character limits |
| **Setup** | Straightforward, works with every DNS provider you'll encounter | Requires careful setup. Misconfigured records can fail verification |

## What changes with 2048-bit

* **DNS record length.** Most DNS providers now support the longer TXT record length needed for 2048-bit public keys, but some still impose character limits or require the value to be split into multiple strings. That's a common source of broken DKIM records and failed verifications.
* **No deliverability change.** Inbox providers do not reward 2048-bit signatures with better placement. The benefit is a stronger security margin, not better inbox placement.

## Our stance

**1024-bit DKIM remains secure today, but we understand that won't always be the case.** It meets the RFC and satisfies bulk sender requirements from every major inbox provider. Still, the industry is moving to 2048-bit keys, and we want to get there ahead of time.

When we make the transition, new domains will default to 2048-bit keys. Existing domains will get an upgrade path that requires a one-time DNS change on your side, and your current key keeps signing until the new records verify.

## What about post-quantum?

Quantum computing is a separate concern. A large enough quantum computer would break RSA keys of any length, including 2048-bit.

Recent NSA guidance calls for accelerating the move to post-quantum cryptography, but mailbox providers don't verify any post-quantum DKIM algorithm yet. We'll add post-quantum signatures once they do.

For the full plan, read [Resend and Post-Quantum Cryptography for Email](https://resend.com/blog/resend-and-post-quantum-cryptography-for-email).
