# Tools this plugin uses

Exact names on the MakeBox server. `*` marks a required field. For reading, send only the fields you need. For a tool that updates a record, read the record first; what to send and what to leave out stands at each tool and in the skill. Where neither says what to leave out, send back every value you read.

If a name is missing on the server, look for the same function with `search_api_catalog`. Do not guess a name. The connection has many more tools: for work in another area use the skill `more-gohighlevel-tools`. Never delete a location and never buy a phone number.

## Read

**`ghl_opportunities_get_getpipelines_5e945698`**: list pipelines with their stages and stage IDs

- No fields.

**`ghl_opportunities_get_searchopportunity_467c06fa`**: list deals by pipeline, stage, status, contact or owner

- `q`
- `status` open|won|lost|abandoned|all
- `order`
- `page` number
- `limit` number
- `getTasks` boolean
- `getNotes` boolean
- `pipelineId`
- `pipelineStageId`
- `contactId`
- `assignedTo`

**`ghl_opportunities_get_getopportunity_a7f5f42e`**: read one deal, before and after a change

- `id*`

**`ghl_opportunities_get_getlostreason_94fce8f1`**: list the lost reasons set up in this location

- `query`
- `limit` number

**`ghl_conversations_get_searchconversations_4b1b2a69`**: see the last message with the contact of a deal

- `contactId`
- `limit` number

**`ghl_conversations_get_getmessagesbyconversationid_e1747e1b`**: read the last messages of one thread

- `conversationId*`
- `limit` number

**`ghl_contacts_get_getappointmentsforcontact_57add2cd`**: see past and coming appointments of the contact

- `contactId*`

**`ghl_contacts_get_getalltasks_90e6945a`**: see open tasks of the contact

- `contactId*`

**`ghl_contacts_get_getallnotes_9de84376`**: see notes about the contact

- `contactId*`

**`ghl_contacts_get_lookupcontactbyemailorphone_d618b44d`**: find a contact by exact email or phone

- `email`
- `phone`
- `limit` integer

**`ghl_contacts_post_searchcontacts_421bca85`**: find a contact by name; in `body` send `query` and `pageLimit`

- `body*` object

## Change, only after a yes

Each also needs `confirmation` with its own exact name. See [before any change](approval.md).

**`ghl_opportunities_put_updateopportunity_0aaf7cd3`**: change stage, name, value, owner or expected close date of one deal

- `id*`
- In `body`: `pipelineId`, `name`, `pipelineStageId`, `monetaryValue` number, `forecastExpectedCloseDate`, `forecastProbability` number, `assignedTo`
- Leave out `status` and `customFields` unless the person approved a change of them, and compare the whole deal afterwards.

**`ghl_opportunities_put_updateopportunitystatus_ba3c898c`**: mark one deal won, lost, abandoned or open again

- `id*`
- In `body`: `status*` open|won|lost|abandoned|all, `lostReasonId`

**`ghl_opportunities_post_createopportunity_fd51538f`**: add one deal

- In `body`: `pipelineId*`, `locationId*`, `name*`, `pipelineStageId`, `status*` open|won|lost|abandoned|all, `contactId*`, `monetaryValue` number, `forecastExpectedCloseDate`, `assignedTo`

**`ghl_contacts_post_createtask_7a13d5a7`**: add the next step as a task on the contact

- `contactId*`
- In `body`: `title*`, `body`, `dueDate*`, `completed*` boolean, `assignedTo`
