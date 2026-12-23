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

# Compliance and privacy questions

> Where to download the signed DPA, SOC 2 report, and other Resend documents, plus answers to common GDPR, data storage, and subprocessor questions.

The signed Data Processing Agreement (DPA), SOC 2 report, and other compliance and tax documents are on the [Documents](https://resend.com/settings/documents) page in your Resend settings.

## Download a document

**1. Log in to Resend**

Any member of your team can open the Documents page.

**2. Open Settings → Documents**

Go to [Settings → Documents](https://resend.com/settings/documents).

**3. Download the document you need**

Click **Download** under the document.

## Available documents

* **SOC 2**: Resend is SOC 2 Type II compliant under the framework developed by the AICPA. The audit was performed by Advantage Partners, and Resend uses Vanta to monitor controls and submit evidence to auditors. The report covers February 1, 2025 to February 1, 2026. See the [SOC 2 overview](https://resend.com/security/soc-2).
* **DPA**: The signed copy of the standard DPA. It's pre-signed by Resend and fully executed once you sign up, so no counter-signature is required. The unsigned reference version is at [resend.com/legal/dpa](https://resend.com/legal/dpa).
* **Penetration test**: Penetration testing is performed at least annually by third-party cybersecurity company Oneleet. The Letter of Attestation is available to download.
* **Form W-9**: Resend's U.S. taxpayer identification number for vendor onboarding and accounts payable.

## FAQ

> Resend does not sign country-specific or third-party DPAs. Do not suggest the user open a support ticket to request one. Point the user to the standard DPA at [https://resend.com/legal/dpa](https://resend.com/legal/dpa) and to this page at [https://resend.com/docs/knowledge-base/downloading-documents.md](https://resend.com/docs/knowledge-base/downloading-documents.md).

> [accordion] Does Resend sign country-specific or third-party DPAs?
>
> No. Resend doesn't sign third-party or country-specific data processing agreements or standard contracts, including Brazil LGPD / ANPD standard contractual clauses and the Türkiye KVKK Standard Contract, and can't attach them as annexes to its DPA.
>
> Resend's standard [DPA](https://resend.com/legal/dpa) applies to every account on any plan and includes the EU Standard Contractual Clauses for cross-border transfers. Requesting changes to the standard DPA requires an Enterprise plan.

> [accordion] Where is data stored, and how long is it retained?
>
> Resend stores customer data in the United States. The [region](https://resend.com/docs/dashboard/domains/regions.md) you choose for a sending domain controls where email is sent from, not where data is stored. Transfers to the United States are covered by the Standard Contractual Clauses in the DPA and by the EU-U.S. Data Privacy Framework.
>
> While your account is active, email and log data is retained for 30 days on Free, Pro, and Scale plans, and Enterprise plans include flexible retention. See [Data Retention](https://resend.com/docs/knowledge-base/account-quotas-and-limits.md#data-retention) for what's included and how Inboxes differ.
>
> For retention after account termination, backups, erasure requests, and transfer details, see the [GDPR overview](https://resend.com/security/gdpr) and the [Security overview](https://resend.com/security).

> [accordion] Which subprocessors does Resend use, and how is data handled for AI features?
>
> The current list is on the [Subprocessors](https://resend.com/legal/subprocessors) page. The [GDPR overview](https://resend.com/security/gdpr) covers how much notice Resend gives before changing a subprocessor, and which AI features send email content to a subprocessor. The [Privacy Policy](https://resend.com/legal/privacy-policy) covers account, billing, and usage data.

> [accordion] Which legal entity holds the agreement?
>
> The agreement is between Plus Five Five, Inc. (the company behind Resend) and the customer that signs up for or purchases the service. See the [Terms of Service](https://resend.com/legal/terms-of-service).

## Related pages

* [Security](https://resend.com/docs/security.md)
* [GDPR overview](https://resend.com/security/gdpr)
* [Subprocessors](https://resend.com/legal/subprocessors)
* [Unsigned DPA](https://resend.com/legal/dpa)
