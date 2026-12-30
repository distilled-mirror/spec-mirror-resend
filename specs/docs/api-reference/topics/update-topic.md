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

# Update topic

> Update an existing topic.

## Path Parameters

The Topic ID.

## Body Parameters

**name** `string`

The topic name. Max length is `50` characters.

**description** `string`

The topic description. Max length is `200` characters.

The visibility of the topic on the unsubscribe page. Possible values: `public` or `private`.

* `private`: only contacts who are opted in to the topic can see it on the unsubscribe page.
* `public`: all contacts can see the topic on the unsubscribe page.

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

const { data, error } = await resend.topics.update({
  id: 'b6d24b8e-af0b-4c3c-be0c-359bbd97381e',
  name: 'Weekly Newsletter',
  description: 'Weekly newsletter for our subscribers',
});
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$resend->topics->update('b6d24b8e-af0b-4c3c-be0c-359bbd97381e', [
  'name' => 'Weekly Newsletter',
  'description' => 'Weekly newsletter for our subscribers',
]);
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

resend.Topics.update(
    id="b6d24b8e-af0b-4c3c-be0c-359bbd97381e",
    params={
        "name": "Weekly Newsletter",
        "description": "Weekly newsletter for our subscribers",
    }
)
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

Resend::Topics.update(
  topic_id: "b6d24b8e-af0b-4c3c-be0c-359bbd97381e",
  name: "Weekly Newsletter",
  description: "Weekly newsletter for our subscribers"
)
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

	client.Topics.UpdateWithContext(context.TODO(), "b6d24b8e-af0b-4c3c-be0c-359bbd97381e", &resend.UpdateTopicRequest{
		Name:        "Weekly Newsletter",
		Description: "Weekly newsletter for our subscribers",
	})
}
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::{types::UpdateTopicOptions, Resend, Result};

#[tokio::main]
async fn main() -> Result<()> {
  let api_key = std::env::var("RESEND_API_KEY")
    .ok()
    .filter(|key| !key.trim().is_empty())
    .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
  let resend = Resend::new(api_key.trim());

  let update = UpdateTopicOptions::new()
    .with_name("Weekly Newsletter")
    .with_description("Weekly newsletter for our subscribers");

  let _topic = resend
    .topics
    .update("b6d24b8e-af0b-4c3c-be0c-359bbd97381e", update)
    .await?;

  Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.Resend;
import com.resend.core.exception.ResendException;
import com.resend.services.topics.model.UpdateTopicOptions;
import com.resend.services.topics.model.UpdateTopicResponseSuccess;

public class Main {
  public static void main(String[] args) throws ResendException {
    Resend resend = new Resend(
            System.getenv("RESEND_API_KEY"));

    UpdateTopicOptions updateTopicOptions = UpdateTopicOptions.builder()
      .name("Weekly Newsletter")
      .description("Weekly newsletter for our subscribers")
      .build();

    UpdateTopicResponseSuccess response = resend.topics().update(
      "b6d24b8e-af0b-4c3c-be0c-359bbd97381e",
      updateTopicOptions
    );
  }
}
```

```csharp .NET theme={"theme":{"light":"github-light","dark":"vesper"}}
using Resend;

var apiKey = Environment.GetEnvironmentVariable(
    "RESEND_API_KEY" );
IResend resend = ResendClient.Create( apiKey );

var resp = await resend.TopicUpdateAsync(
  new Guid( "b6d24b8e-af0b-4c3c-be0c-359bbd97381e" ),
  new TopicData() {
    Name = "Weekly Newsletter",
    Description = "Weekly newsletter for our subscribers",
  }
);
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X PATCH 'https://api.resend.com/topics/b6d24b8e-af0b-4c3c-be0c-359bbd97381e' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json' \
     -d $'{
  "name": "Weekly Newsletter",
  "description": "Weekly newsletter for our subscribers"
}'
```

```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
resend topics update b6d24b8e-af0b-4c3c-be0c-359bbd97381e \
  --name "Weekly Newsletter" \
  --description "Weekly newsletter for our subscribers"
```

```json Response theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "object": "topic",
  "id": "b6d24b8e-af0b-4c3c-be0c-359bbd97381e"
}
```
