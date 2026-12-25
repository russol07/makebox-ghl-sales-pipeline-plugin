---
name: show-pipeline-board
description: Show the GoHighLevel sales pipeline as a board with stages, deals, values and days in stage. Use when someone asks to see their pipeline, deals, opportunities, stages or what is open, or wants a summary of sales in progress.
---

# Show the pipeline board

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading your deals is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

Read the pipeline and its open deals as in [reading deals](../../references/reading-deals.md).

## Work out

For each stage in its own order: the number of deals, the sum of their values, and the deals with no value. In the whole pipeline: the number of open deals and the total. Empty stages stay visible; they show where nothing comes through.

If you read only a part, say "first 100 of 340" and do not present the sum as the total.

## Answer

One line first: how many open deals, their value, and the stage that holds the most of it. Then the board in [the window](../../references/window.md) if this app can, else a table by stage with the three largest deals in each.

In the window put at most 40 deals: the largest and the oldest ones. Give the real totals per stage in `count` and `value`, so the numbers match the CRM and not the picture.

Then one thing worth a look, only if the data shows it: a stage with many old deals, deals without a value, or deals with nobody assigned. No general sales advice.

Moves sent from the window are a wish, not the yes. Go on with [changing deals](../../references/changing-deals.md).

Field names: [tools](../../references/tools.md). Not signed in: build the same board from a pasted or exported list.

**Before you send the answer:** if there are no MakeBox tools in this conversation, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
