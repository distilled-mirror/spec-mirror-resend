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

# Send emails with AWS Lambda

> Learn how to send your first email using AWS Lambda.

## Prerequisites

Before you start, you'll need:

* A Resend [API key](https://resend.com/docs/create-an-api-key.md)
* A [verified domain](https://resend.com/docs/add-a-domain.md)

## Guide

**1. Create an AWS Lambda function**

Go to [aws.amazon.com](https://aws.amazon.com) and create a new Lambda function using the Node.js 20.x or later runtime.

![AWS Lambda - New Function](https://mintcdn.com/resend/ABWmVTZIHGIFNTFD/images/aws-lambda-new-function.png?fit=max\&auto=format\&n=ABWmVTZIHGIFNTFD\&q=85\&s=324a1181f685affebb1f50b18765538c)

**2. Set your API key**

In your function, open **Configuration** > **Environment variables** and add `RESEND_API_KEY` with your [API key](https://resend.com/docs/create-an-api-key.md#use-the-api-key-in-your-code) as the value.

**3. Edit the handler function**

Paste the following code into the browser editor:

```js index.mjs theme={"theme":{"light":"github-light","dark":"vesper"}}
const RESEND_API_KEY = process.env.RESEND_API_KEY;

export const handler = async (event) => {
  const res = await fetch('https://api.resend.com/emails', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${RESEND_API_KEY}`,
    },
    body: JSON.stringify({
      from: 'Acme <onboarding@resend.dev>',
      to: ['delivered@resend.dev'],
      subject: 'hello world',
      html: '<strong>it works!</strong>',
    }),
  });

  if (res.ok) {
    const data = await res.json();

    return {
      statusCode: 200,
      body: data,
    };
  }
};
```

**4. Deploy and send email**

Click on `Deploy` and then `Test` at the top of the screen.

![AWS Lambda - Edit Function](https://mintcdn.com/resend/ABWmVTZIHGIFNTFD/images/aws-lambda-edit-function.png?fit=max\&auto=format\&n=ABWmVTZIHGIFNTFD\&q=85\&s=0393dc19bce3c93881bf4b433024c40b)

## Examples

> [card] [AWS Lambda Example](https://github.com/resend/resend-aws-lambda-example)
>
> See the full source code.
