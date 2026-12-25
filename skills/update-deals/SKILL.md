---
name: update-deals
description: Move GoHighLevel deals to another stage, change value, owner or close date, mark them won or lost, or add a new deal, each after approval. Use when someone says move, update, close, reopen, win, lose or create a deal or opportunity.
---

# Update deals

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so changing deals is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Find

Read the pipeline and the deal as in [reading deals](../../references/reading-deals.md). Match by name with `q`. Two deals with the same name, or a stage name that fits two stages: ask. Never choose the nearest one silently.

## Change existing deals

Follow [before any change](../../references/approval.md) and [changing deals](../../references/changing-deals.md): the table with now and after, the reminder about automations, one question, then one deal at a time.

If the new value is already there, say so and leave that deal out.

## Add a deal

Needed: the contact, the pipeline, the stage, a name. Useful: the value and the close date.

1. Contact: `ghl_contacts_get_lookupcontactbyemailorphone_d618b44d` for an exact email or phone, else `ghl_contacts_post_searchcontacts_421bca85` by name. Not found: say so and ask; do not create a contact in passing.
2. Check with `ghl_opportunities_get_searchopportunity_467c06fa` and `contactId` whether an open deal is already there. If so, show it and ask whether a second one is meant.
3. Show every field, and say that a new deal can start automations too. No value given: ask once, and do not put in a guess.
4. After the yes call `ghl_opportunities_post_createopportunity_fd51538f` with `locationId`, `pipelineId`, `pipelineStageId`, `name`, `contactId` and `status: "open"`. Add `monetaryValue`, `forecastExpectedCloseDate` and `assignedTo` if they were approved.
5. Read it back with `ghl_opportunities_get_getopportunity_a7f5f42e`.

## Answer after the change

What was changed, checked in the CRM, with the old value next to the new one. Then what failed and why.

Instead of deleting a deal offer "abandoned", which keeps the history. If they still want it deleted, go on with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md).

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: prepare the table of changes from what the person wrote, so they can enter it themselves.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
