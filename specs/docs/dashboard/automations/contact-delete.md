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

# Contact Delete

> Remove a contact from your audience in an Automation.

This step removes the contact that triggered the Automation from your [Contact list](https://resend.com/docs/dashboard/contacts/introduction.md). Once deleted, the contact will no longer receive Broadcasts, and any remaining steps in the Automation run are skipped.

Common use cases:

* **Compliance**: Delete contacts as part of a data-removal workflow.
* **Churn**: Remove a contact, when a user stops using your service.
* **Unsubscribe flows**: Automatically remove contacts who opt out.

## How it works

> [tab] Using the dashboard
>
> Include the **Delete contact** step to your Automation.
>
> ![Automation Contact Delete](https://mintcdn.com/resend/GClVSBUDv2Z8C3Ae/images/automations-contact-delete.png?fit=max\&auto=format\&n=GClVSBUDv2Z8C3Ae\&q=85\&s=57ab7ffaa985a85df04deab53f9dc27a)
>
> No configuration required. It is ready as soon as you add it.

> [tab] Using the API
>
> Add a `contact_delete` step to your Automation's `steps` array.
>
> ```ts Node.js {13-17} theme={"theme":{"light":"github-light","dark":"vesper"}}
> import { Resend } from 'resend';
>
> const resend = new Resend(process.env.RESEND_API_KEY);
>
> const { data, error } = await resend.automations.create({
>   name: 'Remove churned users',
>   steps: [
>     {
>       key: 'start',
>       type: 'trigger',
>       config: { eventName: 'user.deleted' },
>     },
>     {
>       key: 'remove',
>       type: 'contact_delete',
>       config: {},
>     },
>   ],
>   connections: [{ from: 'start', to: 'remove', type: 'default' }],
> });
> ```
>
> ```php PHP {11-15} theme={"theme":{"light":"github-light","dark":"vesper"}}
> $resend = Resend::client(getenv('RESEND_API_KEY'));
>
> $resend->automations->create([
>   'name' => 'Remove churned users',
>   'steps' => [
>     [
>       'key' => 'start',
>       'type' => 'trigger',
>       'config' => ['event_name' => 'user.deleted'],
>     ],
>     [
>       'key' => 'remove',
>       'type' => 'contact_delete',
>       'config' => [],
>     ],
>   ],
>   'connections' => [['from' => 'start', 'to' => 'remove', 'type' => 'default']],
> ]);
> ```
>
> ```python Python {14-18} theme={"theme":{"light":"github-light","dark":"vesper"}}
> import os
> import resend
>
> resend.api_key = os.environ["RESEND_API_KEY"]
>
> params: resend.Automations.CreateParams = {
>   "name": "Remove churned users",
>   "steps": [
>     {
>       "key": "start",
>       "type": "trigger",
>       "config": {"event_name": "user.deleted"},
>     },
>     {
>       "key": "remove",
>       "type": "contact_delete",
>       "config": {},
>     },
>   ],
>   "connections": [{"from": "start", "to": "remove", "type": "default"}],
> }
>
> resend.Automations.create(params)
> ```
>
> ```ruby Ruby {13-17} theme={"theme":{"light":"github-light","dark":"vesper"}}
> require "resend"
>
> Resend.api_key = ENV.fetch("RESEND_API_KEY")
>
> params = {
>   name: "Remove churned users",
>   steps: [
>     {
>       key: "start",
>       type: "trigger",
>       config: { event_name: "user.deleted" },
>     },
>     {
>       key: "remove",
>       type: "contact_delete",
>       config: {},
>     },
>   ],
>   connections: [{ from: "start", to: "remove", type: "default" }],
> }
>
> Resend::Automations.create(params)
> ```
>
> ```go Go {22-26} theme={"theme":{"light":"github-light","dark":"vesper"}}
> package main
>
> import (
> 	"os"
>
> 	"github.com/resend/resend-go/v4"
> )
>
> func main() {
> 	client := resend.NewClient(os.Getenv("RESEND_API_KEY"))
>
> 	params := &resend.CreateAutomationRequest{
> 		Name: "Remove churned users",
> 		Steps: []resend.AutomationStep{
> 			{
> 				Key:  "start",
> 				Type: resend.AutomationStepTypeTrigger,
> 				Config: map[string]any{
> 					"event_name": "user.deleted",
> 				},
> 			},
> 			{
> 				Key:    "remove",
> 				Type:   resend.AutomationStepTypeContactDelete,
> 				Config: map[string]any{},
> 			},
> 		},
> 		Connections: []resend.AutomationConnection{
> 			{From: "start", To: "remove", Type: resend.AutomationConnectionTypeDefault},
> 		},
> 	}
>
> 	client.Automations.Create(params)
> }
> ```
>
> ```rust Rust {26-29} theme={"theme":{"light":"github-light","dark":"vesper"}}
> use resend_rs::{
>   json,
>   types::{
>     AutomationStatus, Connection, ConnectionType, CreateAutomationOptions, Step, TriggerStepConfig,
>   },
>   Resend, Result,
> };
>
> #[tokio::main]
> async fn main() -> Result<()> {
>   let api_key = std::env::var("RESEND_API_KEY")
>     .ok()
>     .filter(|key| !key.trim().is_empty())
>     .ok_or_else(|| resend_rs::Error::Other("Set RESEND_API_KEY".into()))?;
>   let resend = Resend::new(api_key.trim());
>
>   let opts = CreateAutomationOptions {
>     name: "Remove churned users".to_owned(),
>     steps: vec![
>       Step::Trigger {
>         key: "start".to_owned(),
>         config: TriggerStepConfig {
>           event_name: "user.deleted".to_owned(),
>         },
>       },
>       Step::ContactDelete {
>         key: "remove".to_owned(),
>         config: json!("{}"),
>       },
>     ],
>     connections: vec![Connection::new("start", "remove").with_type(ConnectionType::Default)],
>     status: AutomationStatus::Disabled,
>   };
>   let _automation = resend.automations.create(opts).await?;
>
>   Ok(())
> }
> ```
>
> ```java Java {21-24} theme={"theme":{"light":"github-light","dark":"vesper"}}
> import com.resend.*;
> import com.resend.core.exception.ResendException;
> import com.resend.services.automations.model.AutomationConnection;
> import com.resend.services.automations.model.AutomationStep;
> import com.resend.services.automations.model.ConnectionType;
> import com.resend.services.automations.model.CreateAutomationOptions;
> import com.resend.services.automations.model.CreateAutomationResponseSuccess;
>
> public class Main {
>     public static void main(String[] args) throws ResendException {
>         Resend resend = new Resend(
>                 System.getenv("RESEND_API_KEY"));
>
>         CreateAutomationOptions options = CreateAutomationOptions.builder()
>                 .name("Remove churned users")
>                 .steps(
>                     AutomationStep.trigger("start")
>                         .eventName("user.deleted")
>                         .build(),
>                     AutomationStep.contactDelete("remove")
>                         .build()
>                 )
>                 .connections(
>                     AutomationConnection.builder()
>                         .from("start")
>                         .to("remove")
>                         .type(ConnectionType.DEFAULT)
>                         .build()
>                 )
>                 .build();
>
>         CreateAutomationResponseSuccess data = resend.automations().create(options);
>     }
> }
> ```
>
> ```csharp .NET {9,17} theme={"theme":{"light":"github-light","dark":"vesper"}}
> using Resend;
> using System.Text.Json;
>
> var apiKey = Environment.GetEnvironmentVariable(
>     "RESEND_API_KEY" );
> IResend resend = ResendClient.Create( apiKey );
>
> var startConfig = JsonSerializer.SerializeToElement( new { event_name = "user.deleted" } );
> var removeConfig = JsonSerializer.SerializeToElement( new { } );
>
> var resp = await resend.AutomationCreateAsync( new AutomationCreateData()
> {
>     Name = "Remove churned users",
>     Steps = new List<AutomationStepData>
>     {
>         new AutomationStepData { Ref = "start", Type = "trigger", Config = startConfig },
>         new AutomationStepData { Ref = "remove", Type = "contact_delete", Config = removeConfig },
>     },
>     Connections = new List<AutomationEdge>
>     {
>         new AutomationEdge { From = "start", To = "remove", EdgeType = "default" },
>     },
> } );
> ```
>
> ```bash cURL {10-14} theme={"theme":{"light":"github-light","dark":"vesper"}}
> curl -X POST 'https://api.resend.com/automations' \
>      -H "Authorization: Bearer $RESEND_API_KEY" \
>      -H 'Content-Type: application/json' \
>      -d '{
>   "name": "Remove churned users",
>   "steps": [{
>     "key": "start",
>     "type": "trigger",
>     "config": { "event_name": "user.deleted" }
>   }, {
>     "key": "remove",
>     "type": "contact_delete",
>     "config": {}
>   }],
>   "connections": [
>     { "from": "start", "to": "remove", "type": "default" }
>   ]
> }'
> ```
>
> ```bash CLI theme={"theme":{"light":"github-light","dark":"vesper"}}
> resend automations create --name "Remove churned users" --file ./automation.json
> ```
>
> The `config` object is empty, so no additional fields are required.

> [!WARNING]
>
> Deleting a contact is **permanent**. The contact and all of its properties are
> removed from the audience. If the contact needs to be re-added later, it must
> be created again.

## Configuration

```json Example theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}} theme={"theme":{"light":"github-light","dark":"vesper"}}
{
  "key": "remove_contact",
  "type": "contact_delete",
  "config": {}
}
```
