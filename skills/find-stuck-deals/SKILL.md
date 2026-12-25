---
name: find-stuck-deals
description: Find GoHighLevel deals that are stuck in one stage too long and explain what holds each of them. Use when someone asks what is stuck, stalled, old or forgotten in the pipeline, which deals need attention, or for a pipeline cleanup.
---

# Find stuck deals

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading your deals is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

Read open deals as in [reading deals](../../references/reading-deals.md).

## What counts as stuck

Use the limit the person gives. If they give none, compare with their own pipeline: take the middle value of days in stage for the deals in that stage, and call a deal stuck when it is there at least twice as long and more than 14 days. A stage with fewer than five deals has no useful middle value; use 14 days there. Say which rule you used.

A deal with a future close date agreed with the customer is not stuck. Leave those out and name them.

## Why

For the ten largest or oldest stuck deals look at the last message (`ghl_conversations_get_searchconversations_4b1b2a69` with `contactId`, `limit: 1`) and, if that says little, open tasks with `ghl_contacts_get_getalltasks_90e6945a`. Sort each into one group:

- **They wait for you:** the customer wrote last.
- **You wait for them:** you wrote last and there is no answer.
- **Nothing planned:** no message for a long time and no open task.
- **Probably over:** the customer said no or chose someone else.

Quote no more than a few words as the reason. If the data does not show it, write "not clear from the CRM".

## Answer

How many are stuck out of how many, and their value. Then the list by group, starting with "they wait for you": deal, stage, days, value, reason, one next step. Show them in [the window](../../references/window.md) if this app can, with the reason in `note`.

Offer to draft messages to copy, add tasks, or close the ones that are over. Each is a separate yes: deals as in [changing deals](../../references/changing-deals.md), tasks as in [plan next step](../plan-next-step/SKILL.md). Do not close deals only because they are old.

Field names: [tools](../../references/tools.md). Not signed in: work from a pasted list with stage and date.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
