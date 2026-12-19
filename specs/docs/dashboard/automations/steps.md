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

# Steps

> Steps and their properties in Automation workflows.

## Available steps

Steps are the building blocks of Automation workflows. They define the actions that will be executed when the Automation runs.

Learn more about each available step in its dedicated guide:

* [Trigger](https://resend.com/docs/dashboard/automations/trigger.md)
* [Condition](https://resend.com/docs/dashboard/automations/condition.md)
* [Delay](https://resend.com/docs/dashboard/automations/delay.md)
* [Wait for Event](https://resend.com/docs/dashboard/automations/wait-for-event.md)
* [Send Email](https://resend.com/docs/dashboard/automations/send-email.md)
* [Add to Segment](https://resend.com/docs/dashboard/automations/add-to-segment.md)
* [Contact Update](https://resend.com/docs/dashboard/automations/contact-update.md)
* [Contact Delete](https://resend.com/docs/dashboard/automations/contact-delete.md)
* [Skip Repeats](https://resend.com/docs/dashboard/automations/skip-repeats.md)
* [Update topic subscription](https://resend.com/docs/dashboard/automations/update-topic.md)

## Step properties

Every step in an automation has common base properties: `key`, `type`, and a `config` object whose shape depends on the type of the step.

### `key`

**key** `string` *required*

A unique identifier for the step. Used in connection definitions to connect
steps.

### `type`

**type** `string` *required*

The type of step. Possible values:

* `trigger`
* `condition`
* `delay`
* `wait_for_event`
* `send_email`
* `add_to_segment`
* `contact_update`
* `contact_delete`
* `skip_repeats`
* `topic_update`

### `config`

**config** `object` *required*

The configuration object for the step. The shape depends on the step `type`.

See the configuration for each step `type`:

* [`trigger`](#trigger)
* [`condition`](#condition)
* [`delay`](#delay)
* [`wait_for_event`](#wait_for_event)
* [`send_email`](#send_email)
* [`add_to_segment`](#add_to_segment)
* [`contact_update`](#contact_update)
* [`contact_delete`](#contact_delete)
* [`skip_repeats`](#skip_repeats)
* [`topic_update`](#topic_update)

## Step configuration

Below is a list of all the possible step types and their configurations.

### `trigger`

The trigger step starts the automation when a matching event is received.

**config.event\_name** `string` *required*

The name of the event that triggers the automation.

```json theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "key": "start",
  "type": "trigger",
  "config": {
    "event_name": "user.created"
  }
}
```

### `condition`

Branches the workflow based on rules. Condition configs can be a single rule or a logical group (`and`/`or`) of rules.

**config.type** `string` *required*

The type of condition node. Possible values:

* `rule`
* `and`
* `or`

For `rule` type:

**config.field** `string` *required*

The field to evaluate on a condition step. Use `event.` for the event that
triggered the Automation, `contact.` for the contact, or `wait_events.` for an
event received by a preceding wait for event step (for example,
`event.amount`, `contact.email`, or `wait_events.order.shipped.order_id`). A
wait for event `filter_rule` cannot use `wait_events.`.

**config.operator** `string` *required*

The comparison operator. Possible values:

* `eq`: equals
* `neq`: not equals
* `gt`: greater than
* `gte`: greater than or equal to
* `lt`: less than
* `lte`: less than or equal to
* `contains`: contains a given value
* `starts_with`: starts with a given value
* `ends_with`: ends with a given value
* `exists`: field exists
* `is_empty`: field is empty

**config.value** `string | number | boolean | null | object`

The value to compare against on a condition step. Either a fixed value or a
variable reference such as `{ "var": "event.order_id" }`, using the
condition namespaces: `event.` (the triggering event), `contact.`, or
`wait_events.` (a preceding wait for event). Not required for `exists` and
`is_empty` operators.

For `and` / `or` types:

**config.rules** `object[]` *required*

An array of nested condition config objects. Must contain at least one item.

Single rule example:

```json theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "key": "check_plan",
  "type": "condition",
  "config": {
    "type": "rule",
    "field": "event.plan",
    "operator": "eq",
    "value": "pro"
  }
}
```

Use `and` or `or` to combine multiple rules into a single branch:

```json {5-19} theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "key": "check_plan_and_amount",
  "type": "condition",
  "config": {
    "type": "and",
    "rules": [
      {
        "type": "rule",
        "field": "event.plan",
        "operator": "eq",
        "value": "pro"
      },
      {
        "type": "rule",
        "field": "event.amount",
        "operator": "gte",
        "value": 100
      }
    ]
  }
}
```

### `delay`

Pauses execution for a specified duration.

**config.duration** `string` *required*

The delay duration in natural language (e.g. `"1 hour"`, `"3 days"`). Maximum:
30 days.

```json Example theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "key": "wait_1_hour",
  "type": "delay",
  "config": {
    "duration": "1 hour"
  }
}
```

### `wait_for_event`

Pauses execution until a specific event is received or a timeout is reached.

**config.event\_name** `string` *required*

The name of the event to wait for.

**config.timeout** `string`

The maximum time to wait before timing out (e.g. `"3 days"`, `"1 hour"`).
Maximum: 30 days.

**config.filter\_rule** `object`

An optional rule that filters which incoming events resume the step.
`wait_events.` is not available.

**properties**

**type** `string` *required*

The type of filter rule. Possible values:

* `rule`
* `and`
* `or`

**field** `string`

Required when `type` is `rule`. The payload field to evaluate. Use
`event.` for the incoming event or `contact.` for the Automation's contact
(for example, `event.status` or `contact.email`).

**operator** `string`

Required when `type` is `rule`. The comparison operator. Possible values:

* `eq`: equals
* `neq`: not equals
* `gt`: greater than
* `gte`: greater than or equal to
* `lt`: less than
* `lte`: less than or equal to
* `contains`: contains a given value
* `starts_with`: starts with a given value
* `ends_with`: ends with a given value
* `exists`: field exists
* `is_empty`: field is empty

**value** `string | number | boolean | null | object`

Used when `type` is `rule`. The value to compare against. A fixed value,
or a variable reference such as `{ "var": "event.order_id" }`. `event.`
is the event that triggered the Automation. `contact.` is the
Automation's contact. Not required for `exists` and `is_empty`.

**rules** `object[]`

Required when `type` is `and` or `or`. An array of nested filter rules.
Must contain at least one item.

This waits for `order.paid` only when it is the order that started the Automation. `field` reads `order_id` on the incoming event. `value` reads `order_id` on the triggering event.

```json Example {9-11} theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "key": "wait_for_payment",
  "type": "wait_for_event",
  "config": {
    "event_name": "order.paid",
    "timeout": "3 days",
    "filter_rule": {
      "type": "rule",
      "field": "event.order_id",
      "operator": "eq",
      "value": { "var": "event.order_id" }
    }
  }
}
```

### `send_email`

Sends an email using a template.

**config.template** `object` *required*

The published template to send. Provide `id` and optionally `variables`.

**properties**

**config.template.id** `string` *required*

The ID or alias of the template to send.

**config.template.variables** `object`

A map of template variables. Each key is a variable name in the template. Each value is a fixed value, or a reference such as `{ "var": "event.firstName" }` that reads from `event.*`, `contact.*`, or `wait_events.*`. See [Template variables](https://resend.com/docs/dashboard/automations/send-email.md#template-variables).

**config.from** `string`

The sender email address.

If provided, this value will override the template's default value.

**config.subject** `string`

The email subject line.

If provided, this value will override the template's default value.

**config.reply\_to** `string`

Reply-to email address.

If provided, this value will override the template's default value.

**config.topic\_id** `string`

The ID of the [Topic](https://resend.com/docs/dashboard/contacts/manage-topics.md) this email belongs
to. Contacts not subscribed to the Topic skip this step. See [Send with a
Topic](https://resend.com/docs/dashboard/automations/send-email.md#send-with-a-topic).

```json theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "key": "welcome",
  "type": "send_email",
  "config": {
    "template": {
      "id": "062f8ef4-fbfa-44f1-b5e0-ff8e1e8ffa96",
      "variables": {
        "CUSTOMER_NAME": { "var": "event.firstName" }
      }
    },
    "from": "hello@example.com",
    "subject": "Welcome!",
    "reply_to": "support@example.com",
    "topic_id": "b6d24b8e-af0b-4c3c-be0c-359bbd97381e"
  }
}
```

### `add_to_segment`

Adds the contact to a segment.

**config.segment\_id** `string` *required*

The ID of the segment to add the contact to.

```json Example theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "key": "add_to_vip",
  "type": "add_to_segment",
  "config": {
    "segment_id": "83a1e324-26dc-47eb-9b28-ba8b6d1fe808"
  }
}
```

### `contact_update`

Updates a contact's fields. Each field value can be either a hardcoded value or a dynamic variable reference using the `{ var: '...' }` syntax.

Variable references use dot-notation with one of these scopes:

* `event.*`: references a field from the triggering event payload (e.g., `event.firstName`).
* `contact.*`: references a field from the current contact (e.g., `contact.last_name`, `contact.properties.company`).

**config.first\_name** `string | object`

The contact's first name. Accepts a hardcoded string or a variable reference.

**config.last\_name** `string | object`

The contact's last name. Accepts a hardcoded string or a variable reference.

**config.unsubscribed** `boolean | object`

The contact's unsubscribed status. Accepts a boolean or a variable reference.

**config.properties** `object`

A map of custom contact properties to update. Keys correspond to your [Contact
Custom Properties](https://resend.com/docs/dashboard/audiences/properties.md). Each value can be a
hardcoded value (string, number, boolean) or a variable reference.

```json Example theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "key": "update_contact",
  "type": "contact_update",
  "config": {
    "properties": {
      "company": { "var": "event.company" },
      "vip": true
    }
  }
}
```

### `contact_delete`

Deletes the contact from the audience. This step does not require any configuration fields. Pass an empty object `{}` as the config.

```json Example theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "key": "remove_contact",
  "type": "contact_delete",
  "config": {}
}
```

### `skip_repeats`

Stops the run when the contact already went through this step. See [Skip Repeats](https://resend.com/docs/dashboard/automations/skip-repeats.md).

**config.skip** `string` *required*

How long a contact who went through this step is kept from going through it
again. Possible values:

* `for`: until `duration` has passed since their last run went through.
* `always`: until they haven't reached the step for 180 days.

**config.duration** `string`

Required when `skip` is `for`, and not allowed otherwise. The window in
natural language (e.g. `"12 hours"`, `"7 days"`, `"4 weeks"`). Minimum: 1
hour. Maximum: 90 days. A month counts as about 30 days, so `"3 months"` is
over the maximum.

```json Example theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "key": "skip_repeats",
  "type": "skip_repeats",
  "config": {
    "skip": "for",
    "duration": "7 days"
  }
}
```

### `topic_update`

Opts the run's contact in or out of one topic. See [Update topic subscription](https://resend.com/docs/dashboard/automations/update-topic.md).

**config.topic\_id** `string` *required*

The topic ID. The step updates one topic.

**config.subscription** `string` *required*

`opt_in` or `opt_out`. `opt_in` subscribes the contact. `opt_out` unsubscribes
them from that topic.

```json Example theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "key": "topic_update",
  "type": "topic_update",
  "config": {
    "topic_id": "b6d24b8e-af0b-4c3c-be0c-359bbd97381e",
    "subscription": "opt_out"
  }
}
```
