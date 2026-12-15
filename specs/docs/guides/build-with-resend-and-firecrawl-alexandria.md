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

# Build job alerts with Resend and Firecrawl Alexandria

> Build a weekly email digest of new roles at the companies you follow, using Firecrawl Alexandria to read job boards and Resend to send the email.

[Firecrawl Alexandria](https://alexandria.firecrawl.dev/) gathers data from many different sources and APIs and makes it all available through **one API**.

This tutorial builds a job alert with Alexandria and Resend. The app checks the job boards of the companies you follow, finds new roles that match your filters, and emails you a digest. You'll use:

* **Firecrawl Alexandria** to read jobs from Ashby and Greenhouse job boards with one API key
* **React Email** to build the digest email
* **Resend** to send it

## Prerequisites

* [Node.js](https://nodejs.org/en/download)
* A [Firecrawl account](https://www.firecrawl.dev/) and a [Firecrawl API key](https://www.firecrawl.dev/app/api-keys)
* A [Resend account](https://resend.com/signup) and a [Resend API key](https://resend.com/docs/dashboard/api-keys/introduction.md)
* A [verified domain](https://resend.com/docs/dashboard/domains/introduction.md) to send the email from (or you can use `onboarding@resend.dev` to send to your account email)

**1. Set up the project**

Create a new directory for the project and change into it.

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
mkdir resend-job-alerts
cd resend-job-alerts
```

Initialize a Node.js project and install the dependencies:

* [Firecrawl Node SDK](https://docs.firecrawl.dev/sdks/node) to call Alexandria
* [Resend Node SDK](https://resend.com/docs/send-with-nodejs.md) to send the email
* [React Email](https://react.email/) to build and preview the email
* [tsx](https://www.npmjs.com/package/tsx) to run JSX files directly, without a build step

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
npm init -y
npm pkg set type=module
npm install firecrawl resend react-email react react-dom
npm install tsx @react-email/ui --save-dev
```

Add `start` and `email` scripts to your `package.json`. The `start` script runs the app and loads environment variables from a `.env` file, if there is one. The `email` script builds and displays a preview of your email.

```json package.json theme={"theme":{"light":"github-light","dark":"vesper"}}
"scripts": {
  "start": "tsx --env-file-if-exists=.env index.jsx",
  "email": "email dev"
}
```

Create a `.env` file and add your API keys.

```env .env theme={"theme":{"light":"github-light","dark":"vesper"}}
FIRECRAWL_API_KEY=fc-xxxxxxxxx
RESEND_API_KEY=re_xxxxxxxxx
```

> [!WARNING]
>
> Add `.env` to your `.gitignore` file so you never commit your API keys.

**2. Configure your alerts**

Keep the companies and roles you're interested in out of the code by storing them in a `config.json` file.

```json config.json theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "companies": [
    { "name": "Resend", "board": "ashby", "slug": "resend" },
    { "name": "Linear", "board": "ashby", "slug": "linear" },
    { "name": "Vercel", "board": "greenhouse", "slug": "vercel" },
    { "name": "Stripe", "board": "greenhouse", "slug": "stripe" }
  ],
  "keywords": ["engineer", "developer"],
  "locations": [],
  "from": "Job Alerts <alerts@yourdomain.com>",
  "to": "you@example.com",
  "maxPagesPerCompany": 5,
  "maxPerCompany": 10
}
```

Each company has:

* `name`: the name to show in the email
* `board`: the job board that hosts their jobs, either `ashby` or `greenhouse`
* `slug`: the company's identifier on that board

You can find the slug in the URL of a company's job board. For example, Resend's jobs are listed at `jobs.ashbyhq.com/resend`, so the slug is `resend`.

The other options are:

* `keywords`: a role matches if its title contains **any** of these words
* `locations`: a role matches if its location contains any of these words. Leave it empty to match all locations.
* `from`: the sender address, which must use a [domain you have verified with Resend](https://resend.com/domains). If you haven't verified a domain yet, you can also use `onboarding@resend.dev` to test by sending to the email address listed on your account.
* `to`: the address that receives the alert
* `maxPagesPerCompany`: the maximum number of pages of results from the API to fetch per company
* `maxPerCompany`: the maximum number of roles to list per company in the email

**3. Create a Firecrawl client**

Create an `index.jsx` file. Import the dependencies, load the config, and create a Firecrawl client.

```jsx index.jsx theme={"theme":{"light":"github-light","dark":"vesper"}}
import React from 'react';
import { createHash } from 'node:crypto';
import { mkdir, readFile, writeFile } from 'node:fs/promises';
import { render } from 'react-email';
import { Resend } from 'resend';
import Firecrawl from 'firecrawl';
import WeeklyDigest from './emails/WeeklyDigest.jsx';

const config = JSON.parse(
  await readFile(new URL('./config.json', import.meta.url)),
);
if (!process.env.FIRECRAWL_API_KEY) throw new Error('Set FIRECRAWL_API_KEY');
const firecrawl = new Firecrawl();
```

The Firecrawl client reads `FIRECRAWL_API_KEY` from the environment, so you only need to check that it exists.

**4. Describe the job boards**

Alexandria organizes its data by **provider** and **capability**. Ashby is the `ashbyhq-com` provider and Greenhouse is the `greenhouse-io` provider. Both offer a `jobs/jobs` capability that lists the open roles on a board, but they name the option that identifies a company differently.

Add an object to `index.jsx` that describes each board.

```jsx index.jsx theme={"theme":{"light":"github-light","dark":"vesper"}}
const BOARDS = {
  ashby: {
    provider: 'ashbyhq-com',
    capability: 'jobs/jobs',
    option: 'board',
    perPage: 200,
    url: (slug) => `https://jobs.ashbyhq.com/${slug}`,
  },
  greenhouse: {
    provider: 'greenhouse-io',
    capability: 'jobs/jobs',
    option: 'board_token',
    perPage: 200,
    url: (slug) => `https://job-boards.greenhouse.io/${slug}`,
  },
};
```

The `url` function builds a link to the company's full job board, which the email links to.

> [!TIP]
>
> Every Alexandria provider is called the same way, so supporting another job
> board takes two changes: add an entry to this object, then check which fields
> the new provider returns for each job's ID, title, location, and link, and
> update the mapping in `fetchJobs` to match.

**5. Fetch jobs with Alexandria**

Add a function to `index.jsx` that fetches all the jobs for a company. It calls `firecrawl.scrape` with an `alexandria` object that names the provider, the capability, and the options for the request.

```jsx index.jsx theme={"theme":{"light":"github-light","dark":"vesper"}}
async function fetchJobs(company) {
  const board = BOARDS[company.board];
  if (!board) {
    throw new Error(`unknown board "${company.board}"`);
  }
  const maxPages = config.maxPagesPerCompany ?? 5;
  const jobs = [];
  let credits = 0;
  let page = 1;
  while (page && page <= maxPages) {
    const response = await firecrawl.scrape({
      alexandria: {
        provider: board.provider,
        capability: board.capability,
        options: {
          [board.option]: company.slug,
          page,
          per_page: board.perPage,
        },
      },
    });
    credits += response.creditsCost;
    const [result] = response.alexandria;
    if (result.error) throw new Error(result.error.message);
    for (const job of result.data?.items ?? []) {
      jobs.push({
        id: String(job.id),
        title: job.title,
        location: job.location,
        url: job.job_url ?? job.absolute_url,
      });
    }
    page = result.data?.next_page;
  }
  if (page) {
    console.warn(
      `${company.name}: stopped after ${maxPages} pages, later roles were not checked`,
    );
  }
  return { jobs, credits };
}
```

This function:

1. Requests pages of results until there is no `next_page` or it reaches `maxPagesPerCompany`. If it stops early, it logs a warning so you know some roles weren't checked.
2. Adds up the `creditsCost` of each response so you can keep an eye on your Firecrawl usage.
3. Reduces each job to an `id`, `title`, `location`, and `url`. Ashby and Greenhouse return the job link in different fields, so it checks both.

**6. Filter for new matching roles**

Add a function that checks whether a job matches the keywords and locations in your config. The comparison is case-insensitive, so "Senior Engineer" matches the keyword "engineer".

```jsx index.jsx theme={"theme":{"light":"github-light","dark":"vesper"}}
const matches = (job) => {
  const title = (job.title ?? '').toLowerCase();
  const location = (job.location ?? '').toLowerCase();
  return (
    config.keywords.some((k) => title.includes(k.toLowerCase())) &&
    (config.locations.length === 0 ||
      config.locations.some((l) => location.includes(l.toLowerCase())))
  );
};
```

To only alert you about **new** roles, the app saves a snapshot of each company's job IDs in a `snapshots` directory. On the next run, any job that isn't in the snapshot is new.

Loop through the companies, fetch their jobs, and compare them to the previous snapshot.

```jsx index.jsx theme={"theme":{"light":"github-light","dark":"vesper"}}
await mkdir(new URL('./snapshots/', import.meta.url), { recursive: true });
const sections = [];
let credits = 0;

const newSnapshots = new Map();

for (const company of config.companies) {
  try {
    const { jobs, credits: cost } = await fetchJobs(company);
    credits += cost;
    const file = new URL(`./snapshots/${company.slug}.json`, import.meta.url);
    const previous = await readFile(file, 'utf8').then(JSON.parse, () => null);
    newSnapshots.set(
      file,
      jobs.map((j) => j.id),
    );
    const seen = new Set(previous ?? []);
    const fresh = jobs.filter(
      (j) => matches(j) && (previous === null || !seen.has(j.id)),
    );
    console.log(
      `${company.name}: ${jobs.length} open roles, ${fresh.length} new matches${previous === null ? ' (first run)' : ''}`,
    );
    if (fresh.length)
      sections.push({
        company: company.name,
        boardUrl: BOARDS[company.board].url(company.slug),
        jobs: fresh.slice(0, config.maxPerCompany ?? 10),
        more: Math.max(0, fresh.length - (config.maxPerCompany ?? 10)),
      });
  } catch (error) {
    console.log(`Skipped ${company.name}: ${error.message}`);
    process.exitCode = 1;
  }
}
console.log(`Firecrawl credits used: ${credits}`);
```

A few things to note:

* If a company has no previous snapshot, this is its first run, so **every matching job counts as new**.
* The new snapshots are collected in the `newSnapshots` map, but not saved yet. They're only written once the email is sent, so if sending fails, the next run finds the same roles and tries again.
* If one company fails, for example because of a typo in its slug, the app logs it, sets a failing exit code, and carries on with the rest.
* The matching jobs for each company become a section of the email. Each section is capped at `maxPerCompany` roles and records how many more there were, so one company can't flood your inbox.

**7. Build the email**

Create an `emails` directory and add a `WeeklyDigest.jsx` file inside it, along with files for fonts and the theme.

The fonts file imports external fonts for use in supporting email clients.

```jsx emails/fonts.jsx theme={"theme":{"light":"github-light","dark":"vesper"}}
import React from 'react';
import { Font } from 'react-email';

const GEIST = {
  url: 'https://fonts.gstatic.com/s/geist/v4/gyByhwUxId8gMEwcGFU.woff2',
  format: 'woff2',
};
const INTER = {
  400: 'https://fonts.gstatic.com/s/inter/v20/UcCO3FwrK3iLTeHuS_nVMrMxCp50SjIw2boKoduKmMEVuOKfMZg.ttf',
  500: 'https://fonts.gstatic.com/s/inter/v20/UcCO3FwrK3iLTeHuS_nVMrMxCp50SjIw2boKoduKmMEVuI6fMZg.ttf',
};

export function Fonts() {
  return (
    <>
      {[500, 700].map((weight) => (
        <Font
          key={`geist-${weight}`}
          fontFamily="Geist"
          fallbackFontFamily={['Arial', 'sans-serif']}
          webFont={GEIST}
          fontWeight={weight}
          fontStyle="normal"
        />
      ))}
      {Object.entries(INTER).map(([weight, url]) => (
        <Font
          key={`inter-${weight}`}
          fontFamily="Inter"
          fallbackFontFamily={['Arial', 'sans-serif']}
          webFont={{ url, format: 'truetype' }}
          fontWeight={Number(weight)}
          fontStyle="normal"
        />
      ))}
    </>
  );
}
```

The theme defines colors and font sizes for the email.

```js emails/theme.js theme={"theme":{"light":"github-light","dark":"vesper"}}
// Design tokens adapted from the react-email "Studio" demo theme:
// https://github.com/resend/react-email/tree/canary/apps/demo/emails/05-Studio
import { pixelBasedPreset } from 'react-email';

const colors = {
  'bg-2': '#FFFFFF',
  'bg-3': '#F6F6F6',
  'bg-4': '#F0F0F0',
  'fg': '#332C2C',
  'fg-2': '#726A6A',
  'fg-3': '#666E6F',
  'stroke': '#F0F0F0',
  'button-border': '#E8E9E9',
};

const fontScale = {
  11: ['11px', { lineHeight: '1.5', letterSpacing: '-0.11px' }],
  13: ['13px', { lineHeight: '1.5', letterSpacing: '-0.13px' }],
  14: [
    '14px',
    { lineHeight: '1.6', letterSpacing: '-0.042px', fontWeight: '450' },
  ],
  15: [
    '15px',
    { lineHeight: '1.6', letterSpacing: '-0.042px', fontWeight: '500' },
  ],
  16: ['16px', { lineHeight: '1.5', letterSpacing: '-0.16px' }],
  22: [
    '22px',
    { lineHeight: '1.4', letterSpacing: '-0.176px', fontWeight: '500' },
  ],
  40: [
    '40px',
    { lineHeight: '1.2', letterSpacing: '-0.8px', fontWeight: '700' },
  ],
};

export const theme = {
  presets: [pixelBasedPreset],
  theme: {
    extend: {
      colors,
      fontSize: fontScale,
      fontFamily: {
        sans: ['Inter', 'Arial', 'sans-serif'],
        geist: ['Geist', 'Inter', 'Arial', 'sans-serif'],
      },
    },
  },
};
```

The `WeeklyDigest.jsx` creates the email layout, using the theme and fonts to help style the output.

```jsx emails/WeeklyDigest.jsx theme={"theme":{"light":"github-light","dark":"vesper"}}
import React from 'react';
import {
  Body,
  Button,
  Container,
  Head,
  Html,
  Link,
  Preview,
  Section,
  Tailwind,
  Text,
} from 'react-email';
import { Fonts } from './fonts.jsx';
import { theme } from './theme.js';

const buttonClass =
  'inline-block bg-white px-[20px] py-[12px] border border-solid border-button-border rounded-[8px] text-15 font-sans text-[#1F2222] no-underline';

export default function WeeklyDigest({ week = '2026-11-16', sections = [] }) {
  const total = sections.reduce((n, s) => n + s.jobs.length + (s.more ?? 0), 0);
  return (
    <Tailwind config={theme}>
      <Html>
        <Head>
          <Fonts />
        </Head>
        <Body className="bg-bg-2 m-0 p-0">
          <Preview>{total} new roles at the companies you follow</Preview>
          <Container className="mx-auto w-full max-w-[640px]">
            <Section className="bg-bg-3 px-6 pt-14 pb-14">
              <Section className="mx-auto max-w-[420px] text-center">
                <Text className="m-0 text-40 font-geist text-fg">
                  New roles this week
                </Text>
                <Text className="m-0 mt-6 text-14 font-sans text-fg-2">
                  {`Week of ${week}: ${total} new roles that match your filters.`}
                </Text>
              </Section>

              {sections.map((section, idx) => (
                <Section
                  key={section.company}
                  className={`text-left ${idx === 0 ? 'mt-12' : 'mt-12 pt-12 border-0 border-t border-solid border-stroke'}`}
                >
                  <Text className="m-0 mb-4 text-22 font-sans text-fg">
                    {section.company}
                  </Text>
                  <Section className="bg-bg-4 px-5 py-3 rounded-[16px]">
                    {section.jobs.map((job, jobIdx) => (
                      <Section
                        key={job.id}
                        className={`py-3 ${jobIdx > 0 ? 'border-0 border-t border-solid border-button-border' : ''}`}
                      >
                        <Link
                          href={job.url}
                          className="block text-15 font-sans text-fg no-underline"
                        >
                          {job.title}
                        </Link>
                        {job.location ? (
                          <Text className="m-0 mt-1 text-14 font-sans text-fg-3">
                            {job.location}
                          </Text>
                        ) : null}
                      </Section>
                    ))}
                  </Section>
                  {section.more ? (
                    <Section className="mt-6 text-center">
                      <Text className="m-0 text-14 font-sans text-fg-3">
                        Plus {section.more} more.
                      </Text>
                      {section.boardUrl ? (
                        <Section className="mt-4">
                          <Button
                            href={section.boardUrl}
                            className={buttonClass}
                          >
                            {`See all roles at ${section.company} →`}
                          </Button>
                        </Section>
                      ) : null}
                    </Section>
                  ) : null}
                </Section>
              ))}
            </Section>

            <Section className="px-6 py-20 text-center">
              <Section className="mx-auto max-w-[320px]">
                <Text className="m-0 text-13 font-sans text-fg-2">
                  Job data from public job boards through Firecrawl Alexandria.
                  Sent with Resend.
                </Text>
              </Section>
            </Section>
          </Container>
        </Body>
      </Html>
    </Tailwind>
  );
}

WeeklyDigest.PreviewProps = {
  week: '2026-11-16',
  sections: [
    {
      company: 'Acme Inc',
      boardUrl: 'https://example.com/acme/jobs',
      more: 4,
      jobs: [
        {
          id: '2',
          title: 'Senior Frontend Engineer',
          location: 'London',
          url: 'https://example.com/jobs/2',
        },
        {
          id: '3',
          title: 'Developer Advocate',
          location: 'Remote, Europe',
          url: 'https://example.com/jobs/3',
        },
        {
          id: '4',
          title: 'Staff Platform Engineer',
          url: 'https://example.com/jobs/4',
        },
      ],
    },
  ],
};
```

The template shows a heading and a count of new roles, followed by a section for each company that lists each role as a link with its location. If a company has more new roles than `maxPerCompany`, the section links to the full job board.

The `PreviewProps` give the template sample data, so you can work on the design in the [React Email preview server](https://react.email/docs/cli). You can run the preview server with `npm run email`.

![The React Email preview server shows an email with the preview data present.](https://mintcdn.com/resend/B9DOfwTUYPPatLU4/images/firecrawl-job-email.png?fit=max\&auto=format\&n=B9DOfwTUYPPatLU4\&q=85\&s=a69f8c3110677a9066ce7b157a5bac2b)

Back in `index.jsx`, render the email to HTML with the sections you collected and write it to `digest.html`. You can open this file in a browser to see what the email looks like. You'll send the same HTML in the next step.

```jsx index.jsx theme={"theme":{"light":"github-light","dark":"vesper"}}
const week = new Date().toISOString().slice(0, 10);
const email = <WeeklyDigest week={week} sections={sections} />;
const html = await render(email);
await writeFile(new URL('./digest.html', import.meta.url), html);
```

**8. Send the digest with Resend**

Finally, add a function to save the snapshots, then send the email.

```jsx index.jsx theme={"theme":{"light":"github-light","dark":"vesper"}}
async function writeSnapshots(snapshots) {
  await Promise.all(
    Array.from(snapshots.entries()).map(([file, content]) =>
      writeFile(file, JSON.stringify(content)),
    ),
  );
}

if (!sections.length) {
  console.log('No new matching roles, nothing to send.');
  await writeSnapshots(newSnapshots);
} else if (process.env.RESEND_API_KEY) {
  const resend = new Resend(process.env.RESEND_API_KEY);
  const { data, error } = await resend.emails.send(
    {
      from: config.from,
      to: [config.to],
      subject: 'New roles this week',
      html,
    },
    { idempotencyKey: createHash('sha256').update(html).digest('hex') },
  );
  if (error) {
    console.error(`Resend error: ${error.message}`);
    process.exitCode = 1;
  } else {
    await writeSnapshots(newSnapshots);
    console.log(`Sent with Resend, id ${data.id}`);
  }
} else {
  console.log(
    'Set RESEND_API_KEY to send. The email was written to digest.html, snapshots were not updated.',
  );
}
```

There are three possible outcomes:

* **No new matching roles**: there's nothing to send, so the app saves the snapshots and finishes.
* **New roles and a Resend API key**: the app sends the rendered HTML with `resend.emails.send`. The snapshots are only saved if the email sends successfully.
* **New roles but no Resend API key**: the snapshots aren't updated, so you can preview the email in `digest.html` as many times as you like without losing any new roles.

### Avoid sending the same digest twice

Saving the snapshots only after a successful send means you never miss a role, but it opens up the opposite problem. If the email sends but the app fails before it saves the snapshots, or the response from Resend never arrives, the next run finds the same roles and sends the same digest again.

To prevent this, the app passes an [idempotency key](https://resend.com/docs/dashboard/emails/idempotency-keys.md) as the second argument to `resend.emails.send`. Resend remembers each idempotency key for 24 hours. If it receives another request with a key it has already seen, it returns the original response without sending the email again.

The key is a SHA-256 hash of the rendered HTML, so it's tied to the content of the digest:

* If you run the app again on the same day and there are no new roles since the failed run, the HTML is identical, so the key is too, and Resend doesn't send a duplicate. The app then saves the snapshots as normal.
* If new roles were posted in the meantime, or it's a different day, the HTML changes and so does the key, so Resend sends the new digest.

**9. Run the app**

Run the app:

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
npm start
```

The app logs a line for each company with how many open roles it has and how many new roles match your filters, followed by the Firecrawl credits used.

```
Resend: 12 open roles, 3 new matches (first run)
Linear: 41 open roles, 9 new matches (first run)
...
Sent with Resend, id 4ef9a417-02e9-4d39-ad75-9611e0fcc33c
```

On the first run every matching role is new, so expect a long email. Run it again straight away and you'll see `No new matching roles, nothing to send.` From now on, you'll only hear about roles posted since the last run.

> [!NOTE]
>
> The snapshots store **every** job ID, not just the ones that matched. If you
> change your keywords later, you'll only be alerted about matching roles posted
> after the change. To start over for a company, delete its snapshot file.

**10. Run on a schedule**

Since the app is a single script, you can run it with any scheduler. For example, on macOS or Linux, add a [cron](https://en.wikipedia.org/wiki/Cron) job that runs every Monday at 9am:

```bash theme={"theme":{"light":"github-light","dark":"vesper"}}
0 9 * * 1 cd /path/to/resend-job-alerts && npm start
```

The app sets a failing exit code if a company can't be fetched or the email can't be sent, so your scheduler can let you know when something goes wrong.

> [!WARNING]
>
> If you run the app somewhere other than your own machine, like a GitHub
> Actions workflow or a serverless function, make sure the `snapshots` directory
> persists between runs. Otherwise every run is a first run, and you'll get
> every matching role every week.

You can check out the full script in [this GitHub repository](https://github.com/JuampiHernandez/resend-job-alerts).

> [card] [Job alerts with Firecrawl Alexandria and Resend](https://github.com/JuampiHernandez/resend-job-alerts)
>
> See the full source code on GitHub.

> [card] [Hiring signals with Firecrawl Alexandria and Resend](https://www.firecrawl.dev/blog/hiring-signals-resend-firecrawl)
>
> The sales team version of this example, built by Firecrawl.

## Next steps

* Add more job boards to the `BOARDS` object as Alexandria supports them.
* Send alerts to multiple people, each with their own keywords and locations.
* Use one of the [many other providers in Alexandria](https://alexandria.firecrawl.dev/) to build alerts for something other than jobs.
