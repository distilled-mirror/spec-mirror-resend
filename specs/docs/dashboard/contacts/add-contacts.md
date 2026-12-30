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

# Add Contacts

> Learn how to add Contacts with Resend.

## Add Contacts

You can add a Contact in several different ways:

* [CSV upload](#add-contacts-by-uploading-a-csv)
* [API](#add-contacts-programmatically-via-api)
* [CLI](https://resend.com/docs/cli.md#contacts)
* [manually in the Dashboard](#add-contacts-manually)

> [!NOTE]
>
> Contacts are also created automatically when an
> [Automation](https://resend.com/docs/dashboard/automations/introduction.md) runs for an email address
> that doesn't yet exist in your Contact list.

### Add Contacts programmatically via API

When you create Contacts programmatically using the [Contacts API](https://resend.com/docs/api-reference/contacts/create-contact.md), an email address is the only required property. You can optionally pass [Contact properties available by default](https://resend.com/docs/dashboard/contacts/properties.md#included-properties), or any [custom Contact properties](https://resend.com/docs/dashboard/contacts/properties.md#add-custom-contact-properties) you have previously defined.

```ts Node.js theme={"theme":{"light":"github-light","dark":"vesper"}}
import { Resend } from 'resend';

const resend = new Resend(process.env.RESEND_API_KEY);

resend.contacts.create({
  email: 'steve.wozniak@gmail.com',
  firstName: 'Steve',
  lastName: 'Wozniak',
});
```

```php PHP theme={"theme":{"light":"github-light","dark":"vesper"}}
$resend = Resend::client(getenv('RESEND_API_KEY'));

$resend->contacts->create(
  parameters: [
    'email' => 'steve.wozniak@gmail.com',
    'first_name' => 'Steve',
    'last_name' => 'Wozniak',
  ]
);
```

```python Python theme={"theme":{"light":"github-light","dark":"vesper"}}
import os
import resend

resend.api_key = os.environ["RESEND_API_KEY"]

params: resend.Contacts.CreateParams = {
  "email": "steve.wozniak@gmail.com",
  "first_name": "Steve",
  "last_name": "Wozniak",
}

resend.Contacts.create(params)
```

```ruby Ruby theme={"theme":{"light":"github-light","dark":"vesper"}}
require "resend"

Resend.api_key = ENV.fetch("RESEND_API_KEY")

params = {
  "email": "steve.wozniak@gmail.com",
  "first_name": "Steve",
  "last_name": "Wozniak",
}

Resend::Contacts.create(params)
```

```go Go theme={"theme":{"light":"github-light","dark":"vesper"}}
package main

import (
	"os"

	"github.com/resend/resend-go/v4"
)

func main() {
	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))

	params := &resend.CreateContactRequest{
		Email:        "steve.wozniak@gmail.com",
		FirstName:    "Steve",
		LastName:     "Wozniak",
		Unsubscribed: false,
	}

	client.Contacts.Create(params)
}
```

```rust Rust theme={"theme":{"light":"github-light","dark":"vesper"}}
use resend_rs::{types::CreateContactOptions, Resend, Result};

#[tokio::main]
async fn main() -> Result<()> {
  let api_key = std::env::var("RESEND_API_KEY")
    .ok()
    .filter(|key| !key.trim().is_empty())
    .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
  let resend = Resend::new(api_key.trim());

  let contact = CreateContactOptions::new("steve.wozniak@gmail.com")
    .with_first_name("Steve")
    .with_last_name("Wozniak");

  let _contact = resend
    .contacts
    .create(contact)
    .await?;

  Ok(())
}
```

```java Java theme={"theme":{"light":"github-light","dark":"vesper"}}
import com.resend.*;
import com.resend.core.exception.ResendException;
import com.resend.services.contacts.model.CreateContactOptions;
import com.resend.services.contacts.model.CreateContactResponseSuccess;

public class Main {
    public static void main(String[] args) throws ResendException {
        Resend resend = new Resend(
                System.getenv("RESEND_API_KEY"));

        CreateContactOptions params = CreateContactOptions.builder()
                .email("steve.wozniak@gmail.com")
                .firstName("Steve")
                .lastName("Wozniak")
                .build();

        CreateContactResponseSuccess data = resend.contacts().create(params);
    }
}
```

```bash cURL theme={"theme":{"light":"github-light","dark":"vesper"}}
curl -X POST 'https://api.resend.com/contacts' \
     -H "Authorization: Bearer $RESEND_API_KEY" \
     -H 'Content-Type: application/json' \
     -d $'{
  "email": "steve.wozniak@gmail.com",
  "first_name": "Steve",
  "last_name": "Wozniak"
}'
```

Once a Contact is created, you can update it using the [update Contact](https://resend.com/docs/api-reference/contacts/update-contact.md) endpoint. There are also endpoints to [add the Contact to a Segment](https://resend.com/docs/api-reference/contacts/add-contact-to-segment.md) and to [update Topics for a Contact](https://resend.com/docs/api-reference/contacts/update-contact-topics.md).

### Add Contacts by uploading a .csv

If you already have a list of existing email addresses, you can add multiple Contacts at once by uploading a .csv file on the [Dashboard page](https://resend.com/audience).

**1. Go to the Dashboard page and select **Add contacts**.**

**2. Select **Import CSV**.**

**3. Upload your CSV file from your computer.**

**4. Map the fields you want to use.**

You can map the fields to the [included Contact
properties](https://resend.com/docs/dashboard/contacts/properties.md#included-properties) such as
`email` and `first_name`, or any [custom Contact
properties](https://resend.com/docs/dashboard/contacts/properties.md#add-custom-contact-properties)
you've already created.

**5. Optionally add the Contacts to an existing Segment.**

Broadcasts are usually sent to a Segment of your Contact list. Add a Segment
to determine which marketing emails you will send to the Contacts.

**6. Optionally add the Contacts to an existing Topic.**

You can subscribe your Contacts to one or more Broadcast Topics. They will
have the option to unsubscribe from your unsubscribe page.

**7. Select **Continue**, review the Contacts, and finish the upload.**

### Add Contacts manually

**1. Navigate to the Dashboard page.**

**2. Select **Add contacts**.**

**3. Select **Add Manually** from the dropdown.**

**4. Add the email address of the Contact in the text field (separated by commas or new lines for multiple Contacts).**

**5. Optionally add the new Contact to one or more existing Segments.**

> [!NOTE]
>
> An email address is the only required property for a new Contact. However,
> in most cases, a Contact must belong to a Segment in order to receive a
> Broadcast.

**6. Optionally add the new Contact to one or more existing Topics.**

**7. Confirm and click **Add**.**

## API Reference

For complete API documentation, see the [Contacts API reference](https://resend.com/docs/api-reference/contacts/create-contact.md).
