---
name: plan-next-step
description: Read everything about one GoHighLevel deal and say the next step to take, with a message or task ready. Use when someone asks what to do with a deal, how to move it forward, or for a deal summary.
---

# Plan the next step for a deal

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading the deal and its history is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

1. Find the deal: `ghl_opportunities_get_searchopportunity_467c06fa` with `q` set to the name. Several match: show them and ask which one.
2. For its contact, one or two calls at a time: the last thread (`ghl_conversations_get_searchconversations_4b1b2a69` with `contactId`, then `ghl_conversations_get_getmessagesbyconversationid_e1747e1b` with `limit: 20`), notes (`ghl_contacts_get_getallnotes_9de84376`), appointments (`ghl_contacts_get_getappointmentsforcontact_57add2cd`) and tasks (`ghl_contacts_get_getalltasks_90e6945a`).

## Answer

- **Where it stands:** two or three sentences with dates. What the customer wants, what was promised, what is open.
- **Next step:** one action, who does it and by when. It has to follow from what you read, for example "they asked for the price on 3 May and got no answer: send the price".
- **Ready to use:** the message, or the questions for the call. Facts only from the thread, notes and deal. A price or date you do not have stays a question.
- **Missing:** what the CRM does not say and is worth asking.

Notes may hold private remarks of the team. Use them to understand; do not quote them in a message to the customer.

## If they agree

Offer to add the step as a task. Show title, date with the time zone and note, and after a yes, following [before any change](../../references/approval.md), call `ghl_contacts_post_createtask_7a13d5a7` with `completed: false` and read the tasks back. A stage change goes through [changing deals](../../references/changing-deals.md). To send a message go on with [more GoHighLevel tools](../more-gohighlevel-tools/SKILL.md), or give the text to copy.

Say "done" only when a read after the change shows it. Accepted but not shown there: say "accepted, not confirmed yet".

Field names: [tools](../../references/tools.md). Not signed in: work from the pasted notes or thread.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
