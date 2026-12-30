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

# Pagination

> Learn how pagination works in the Resend API.

## Overview

Several Resend API endpoints support **cursor-based pagination** to help you efficiently browse through large datasets. You can safely navigate lists with guaranteed stability, even if new objects are created or deleted while you're still requesting pages.

Paginated endpoints responses include:

* `object`: always set to `list`.
* `has_more`: indicates whether there are more elements available.
* `data`: the list of returned items.

You can navigate through the results using the following parameters:

* `limit`: the number of items to return per page.
* `after`: the cursor to use to get the next page of results.
* `before`: the cursor to use to get the previous page of results.

Use the `id` of objects as the cursor for pagination. The cursor itself is *excluded* from the results. For an example, see [pagination strategies below](#strategies).

## Supported endpoints

The following list endpoints support cursor-based pagination.

### Endpoints that default to 20 items

Most paginated endpoints return 20 items by default when `limit` isn't provided:

* [List Automations](https://resend.com/docs/api-reference/automations/list-automations.md)
* [List Automation Runs](https://resend.com/docs/api-reference/automations/list-automation-runs.md)
* [List Broadcast Clicked Links](https://resend.com/docs/api-reference/broadcasts/list-broadcast-clicked-links.md)
* [List Broadcast Recipients](https://resend.com/docs/api-reference/broadcasts/list-broadcast-recipients.md)
* [List Contact Properties](https://resend.com/docs/api-reference/contact-properties/list-contact-properties.md)
* [List Contacts](https://resend.com/docs/api-reference/contacts/list-contacts.md)
* [List Contact Segments](https://resend.com/docs/api-reference/contacts/list-contact-segments.md)
* [Get Contact Topics](https://resend.com/docs/api-reference/contacts/get-contact-topics.md)
* [List Emails](https://resend.com/docs/api-reference/emails/list-emails.md)
* [List Email Attachments](https://resend.com/docs/api-reference/emails/list-email-attachments.md)
* [List Receiving Emails](https://resend.com/docs/api-reference/emails/list-received-emails.md)
* [List Receiving Email Attachments](https://resend.com/docs/api-reference/emails/list-received-email-attachments.md)
* [List Events](https://resend.com/docs/api-reference/events/list-events.md)
* [List Inboxes](https://resend.com/docs/api-reference/inboxes/list-inboxes.md)
* [List Threads](https://resend.com/docs/api-reference/inboxes/list-threads.md)
* [Search Threads](https://resend.com/docs/api-reference/inboxes/search-threads.md)
* [List Thread Emails](https://resend.com/docs/api-reference/inboxes/list-thread-emails.md)
* [List Drafts](https://resend.com/docs/api-reference/inboxes/list-drafts.md)
* [List Logs](https://resend.com/docs/api-reference/logs/list-logs.md)
* [List OAuth Grants](https://resend.com/docs/api-reference/oauth/list-grants.md)
* [List Suppressions](https://resend.com/docs/api-reference/suppressions/list-suppressions.md)
* [List Templates](https://resend.com/docs/api-reference/templates/list-templates.md)
* [List Topics](https://resend.com/docs/api-reference/topics/list-topics.md)
* [List Webhooks](https://resend.com/docs/api-reference/webhooks/list-webhooks.md)
* [List Webhook Events](https://resend.com/docs/api-reference/webhooks/list-events.md)
* [List Event Attempts](https://resend.com/docs/api-reference/webhooks/list-event-attempts.md)

### Endpoints that return all items by default

The following endpoints return all items in a single response when `limit` isn't provided. Pass `limit` to paginate and set the page size. The `after` and `before` parameters only take effect together with `limit`.

> [!WARNING]
>
> Starting **March 9, 2027**, these endpoints will return 100 items by default.
> Always pass `limit` and [paginate through the
> results](#paginate-through-all-items).

* [List API Keys](https://resend.com/docs/api-reference/api-keys/list-api-keys.md)
* [List Audiences](https://resend.com/docs/api-reference/audiences/list-audiences) (deprecated, alias for Segments)
* [List Broadcasts](https://resend.com/docs/api-reference/broadcasts/list-broadcasts.md)
* [List Domains](https://resend.com/docs/api-reference/domains/list-domains.md)
* [List Segments](https://resend.com/docs/api-reference/segments/list-segments.md)
* [List Segment Contacts](https://resend.com/docs/api-reference/segments/list-segment-contacts.md)

### Other endpoints

* [List Contact Imports](https://resend.com/docs/api-reference/contacts/list-contact-imports.md) defaults to **10 items** when `limit` isn't provided

## Parameters

Paginated endpoints accept the following query parameters:

**limit** `number`

The number of items to return per page. The maximum is `100` and the minimum
is `1`. The default depends on the endpoint. See [Supported
endpoints](#supported-endpoints).

**after** `string`

The cursor after which to start retrieving items. To get the next page, use
the ID of the last item from the current page. This will return the page that
**starts after** the object with this ID (excluding the passed ID itself).

**before** `string`

The cursor before which to start retrieving items. To get the previous page,
use the ID of the first item from the current page. This will return the page
that **ends before** the object with this ID (excluding the passed ID itself).
[List Webhook Events](https://resend.com/docs/api-reference/webhooks/list-events.md) and [List Event
Attempts](https://resend.com/docs/api-reference/webhooks/list-event-attempts.md) do not support
`before`.

> [!WARNING]
>
> You can only use either `after` or `before`, not both simultaneously.

## Response Fields

Paginated endpoints return responses in the following format:

```json Response Format theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "list",
  "has_more": true,
  "data": [/* Array of resources */]
}
```

**object** `string`

Always set to `list` for paginated responses.

**has\_more** `boolean`

Indicates whether there are more items available beyond the current page.

**data** `array`

An array containing the actual resources for the current page.

## Strategies

### Forward Pagination

To paginate forward through results (newer to older items), use the `after` parameter with the ID of the **last item** from the current page:

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
const resend = new Resend(process.env.RESEND_API_KEY);

// First page
const { data: firstPage } = await resend.contacts.list({ limit: 50 });

// Second page (if has_more is true)
if (firstPage.has_more) {
  const lastId = firstPage.data[firstPage.data.length - 1].id;
  const { data: secondPage } = await resend.contacts.list({
    limit: 50,
    after: lastId,
  });
}
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

// First page
$firstPage = $resend->contacts->list(['limit' => 50]);

// Second page (if has_more is true)
if ($firstPage['has_more']) {
    $lastId = end($firstPage['data'])['id'];
    $secondPage = $resend->contacts->list([
        'limit' => 50,
        'after' => $lastId
    ]);
}
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

# First page
first_page = resend.Contacts.list(limit=50)

# Second page (if has_more is true)
if first_page['has_more']:
    last_id = first_page['data'][-1]['id']
    second_page = resend.Contacts.list(limit=50, after=last_id)
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

# First page
first_page = Resend::Contacts.list(limit: 50)

# Second page (if has_more is true)
if first_page['has_more']
  last_id = first_page['data'].last['id']
  second_page = Resend::Contacts.list(limit: 50, after: last_id)
end
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	// First page
	firstPage, err := client.Contacts.List(&resend.ListContactsRequest{
		Limit: 50,
	})

	// Second page (if has_more is true)
	if firstPage.HasMore {
		lastId := firstPage.Data[len(firstPage.Data)-1].ID
		client.Contacts.List(&resend.ListContactsRequest{
			Limit: 50,
			After: lastId,
		})
	}
}
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::{Resend, Result, list_opts::ListOptions};

#[tokio::main]
async fn main() -> Result<()> {
    let api_key = std::env::var("RESEND_API_KEY")
        .ok()
        .filter(|key| !key.trim().is_empty())
        .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
    let resend = Resend::new(api_key.trim());

    // First page
    let list_opts = ListOptions::default().with_limit(50);
    let first_page = resend.contacts.list(list_opts).await?;

    // Second page (if has_more is true)
    if first_page.has_more {
        let last_id = &first_page.data.last().unwrap().id;
        let list_opts = ListOptions::default()
            .with_limit(50)
            .list_after(last_id);
        let _second_page = resend.contacts.list(list_opts).await?;
    }

    Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.core.exception.ResendException;
import com.resend.core.net.ListParams;
import com.resend.services.contacts.model.ListContactsResponseSuccess;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        // First page
        ListContactsResponseSuccess firstPage = resend.contacts().list(
                ListParams.builder().limit(50).build());

        // Second page (if has_more is true)
        if (firstPage.hasMore()) {
            String lastId = firstPage.getData().get(firstPage.getData().size() - 1).getId();
            ListContactsResponseSuccess secondPage = resend.contacts().list(
                    ListParams.builder().limit(50).after(lastId).build());
        }
    }
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;
using System.Linq;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

// First page
var firstPage = await resend.EmailListAsync( new PaginatedQuery() {
  Limit = 50,
});

// Second page (if has_more is true)
if (firstPage.Content.HasMore)
{
    var lastId = firstPage.Content.Data.Last().Id;
    var secondPage = await resend.EmailListAsync( new PaginatedQuery() {
      Limit = 50,
      After = lastId.ToString(),
    });
}
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
# First page
curl -X GET 'https://api.resend.com/contacts?limit=50' \
     -H "Authorization: Bearer $RESEND_API_KEY"

# Second page
curl -X GET 'https://api.resend.com/contacts?limit=50&after=LAST_ID_FROM_PREVIOUS_PAGE' \
     -H "Authorization: Bearer $RESEND_API_KEY"
```

### Backward Pagination

To paginate backward through results (older to newer items), use the `before` parameter with the ID of the **first item** from the current page (or the most recent ID you have in your system):

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
const resend = new Resend(process.env.RESEND_API_KEY);

// Start from a specific point and go backward
const page = await resend.contacts.list({
  limit: 50,
  before: 'some-contact-id',
});

if (page.data.has_more) {
  const firstId = page.data.data[0].id;
  const previousPage = await resend.contacts.list({
    limit: 50,
    before: firstId,
  });
}
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

// Start from a specific point and go backward
$page = $resend->contacts->list([
    'limit' => 50,
    'before' => 'some-contact-id'
]);

if ($page['has_more']) {
    $firstId = $page['data'][0]['id'];
    $previousPage = $resend->contacts->list([
        'limit' => 50,
        'before' => $firstId
    ]);
}
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

# Start from a specific point and go backward
page = resend.Contacts.list(limit=50, before="some-contact-id")

if page["has_more"]:
    first_id = page["data"][0]["id"]
    previous_page = resend.Contacts.list(limit=50, before=first_id)
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

# Start from a specific point and go backward
page = Resend::Contacts.list(limit: 50, before: 'some-contact-id')

if page['has_more']
  first_id = page['data'].first['id']
  previous_page = Resend::Contacts.list(limit: 50, before: first_id)
end
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	// Start from a specific point and go backward
	page, err := client.Contacts.List(&resend.ListContactsRequest{
		Limit:  resend.Int(50),
		Before: resend.String("some-contact-id"),
	})

	if page.HasMore {
		firstId := page.Data[0].ID
		client.Contacts.List(&resend.ListContactsRequest{
			Limit:  resend.Int(50),
			Before: resend.String(firstId),
		})
	}
}
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::{Resend, Result, list_opts::ListOptions};

#[tokio::main]
async fn main() -> Result<()> {
    let api_key = std::env::var("RESEND_API_KEY")
        .ok()
        .filter(|key| !key.trim().is_empty())
        .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
    let resend = Resend::new(api_key.trim());

    // Start from a specific point and go backward
    let list_opts = ListOptions::default()
        .with_limit(50)
        .list_before("some-contact-id");
    let page = resend.contacts.list(list_opts).await?;

    if page.has_more {
        let first_id = &page.data.first().unwrap().id;
        let list_opts = ListOptions::default()
            .with_limit(50)
            .list_before(first_id);
        let _previous_page = resend.contacts.list(list_opts).await?;
    }

    Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.core.exception.ResendException;
import com.resend.core.net.ListParams;
import com.resend.services.contacts.model.ListContactsResponseSuccess;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        // Start from a specific point and go backward
        ListContactsResponseSuccess page = resend.contacts().list(
                ListParams.builder().limit(50).before("some-contact-id").build());

        if (page.hasMore()) {
            String firstId = page.getData().get(0).getId();
            ListContactsResponseSuccess previousPage = resend.contacts().list(
                    ListParams.builder().limit(50).before(firstId).build());
        }
    }
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;
using System.Linq;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

// Start from a specific point and go backward
var page = await resend.EmailListAsync( new PaginatedQuery() {
  Limit = 50,
  Before = "some-email-id",
});

if (page.Content.HasMore)
{
    var firstId = page.Content.Data.First().Id;
    var prevPage = await resend.EmailListAsync( new PaginatedQuery() {
      Limit = 50,
      Before = firstId.ToString(),
    });
}
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X GET 'https://api.resend.com/contacts?limit=50&before=some-contact-id' \
     -H "Authorization: Bearer $RESEND_API_KEY"
```

### Paginate through all items

List endpoints return one page at a time. To fetch every item, pass the ID of the last item as `after` and repeat until `has_more` is `false`. `limit` sets the page size (up to `100`):

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const domains = [];
let after: string | undefined;

while (true) {
  const { data, error } = await resend.domains.list({ limit: 100, after });
  if (error) throw error;

  domains.push(...data.data);
  if (!data.has_more) break;
  after = data.data[data.data.length - 1].id;
}
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$domains = [];
$params = ['limit' => 100];

do {
    $page = $resend->domains->list($params);
    $domains = array_merge($domains, $page['data']);
    $params['after'] = end($page['data'])['id'] ?? null;
} while ($page['has_more']);
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

domains = []
params = {"limit": 100}

while True:
    page = resend.Domains.list(params)
    domains.extend(page["data"])
    if not page["has_more"]:
        break
    params["after"] = page["data"][-1]["id"]
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

domains = []
params = { limit: 100 }

loop do
  page = Resend::Domains.list(params)
  domains.concat(page['data'])
  break unless page['has_more']

  params[:after] = page['data'].last['id']
end
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"context"
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))
	ctx := context.TODO()

	var domains []resend.Domain
	limit := 100
	opts := &resend.ListOptions{Limit: &limit}

	for {
		page, err := client.Domains.ListWithOptions(ctx, opts)
		if err != nil {
			panic(err)
		}
		domains = append(domains, page.Data...)
		if !page.HasMore {
			break
		}
		after := page.Data[len(page.Data)-1].Id
		opts.After = &after
	}
}
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::{Resend, Result, list_opts::ListOptions};

#[tokio::main]
async fn main() -> Result<()> {
  let api_key = std::env::var("RESEND_API_KEY")
    .ok()
    .filter(|key| !key.trim().is_empty())
    .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
  let resend = Resend::new(api_key.trim());

  let mut domains = Vec::new();
  let mut after: Option<String> = None;

  loop {
    let opts = ListOptions::default().with_limit(100);
    let page = match &after {
      Some(id) => resend.domains.list(opts.list_after(id)).await?,
      None => resend.domains.list(opts).await?,
    };

    let has_more = page.has_more;
    after = page.data.last().map(|domain| domain.id.to_string());
    domains.extend(page.data);

    if !has_more {
      break;
    }
  }

  Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.core.exception.ResendException;
import com.resend.core.net.ListParams;
import com.resend.services.domains.dto.DomainDTO;
import com.resend.services.domains.model.ListDomainsResponse;
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        List<DomainDTO> domains = new ArrayList<>();
        String after = null;

        while (true) {
            ListParams params = ListParams.builder().limit(100).after(after).build();
            ListDomainsResponse page = resend.domains().list(params);
            domains.addAll(page.getData());

            if (!page.hasMore()) {
                break;
            }
            after = page.getData().get(page.getData().size() - 1).getId();
        }
    }
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;
using System.Linq;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

var segments = new List<Segment>();
var query = new PaginatedQuery() { Limit = 100 };

while ( true )
{
    var resp = await resend.SegmentListAsync( query );
    segments.AddRange( resp.Content.Data );

    if ( !resp.Content.HasMore )
        break;

    query.After = resp.Content.Data.Last().Id.ToString();
}
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
# First page
curl -X GET 'https://api.resend.com/domains?limit=100' \
     -H "Authorization: Bearer $RESEND_API_KEY"

# Repeat with the last ID while has_more is true
curl -X GET 'https://api.resend.com/domains?limit=100&after=LAST_ID_FROM_PREVIOUS_PAGE' \
     -H "Authorization: Bearer $RESEND_API_KEY"
```

## Best Practices

> [accordion] Use appropriate page sizes
>
> Choose a `limit` that balances performance and usability. Smaller pages are good for real-time applications, while larger pages
> (hundreds of items) work better for bulk processing.

> [accordion] Handle pagination gracefully
>
> Always check the `has_more` field before attempting to fetch additional pages.
> This prevents unnecessary API calls when you've reached the end of the
> dataset.

> [accordion] Consider rate limits
>
> Be mindful of API rate limits when paginating through large datasets.
> Implement appropriate delays or batching strategies if processing many
> pages.

## Error Handling

Pagination requests may return the following validation errors:

| Error | Description |
| - | - |
| `validation_error` | Invalid cursor format or limit out of range (1–100) |
| `validation_error` | Both `before` and `after` parameters provided |

Example error response:

```json Error Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "name": "validation_error",
  "statusCode": 422,
  "message": "The pagination limit must be a number between 1 and 100. See https://resend.com/docs/pagination for more information."
}
```
