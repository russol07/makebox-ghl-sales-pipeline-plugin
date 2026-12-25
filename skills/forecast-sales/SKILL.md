---
name: forecast-sales
description: Estimate which GoHighLevel deals may close in a period and for how much, from the values, dates and chances in the CRM, and compare with what was won. Use when someone asks for a sales forecast, expected revenue, win rate, or what may still close this month, also when they only paste a list of deals with values and chances.
---

# Forecast sales

> **MakeBox not signed in?** If there are no MakeBox tools, only a sign-in tool, or a call fails with a sign-in error, still do the work from what the person sent. Add one short note in their language, outside any text they will copy: MakeBox is installed but not signed in, so reading your deals is paused. Claude: Customize → Connectors → makebox-ghl → Connect. Claude Code: `/mcp` → `makebox-ghl` → Authenticate. Say it once. Other cases: [connection](../../references/connection.md).

## Read

As in [reading deals](../../references/reading-deals.md): open deals, then `status: "won"` and `status: "lost"` for the same pipeline. Take the period from the person; if they give none, this calendar month in the location's time zone. If `meta.total` for won or lost is higher than what you read, say so and do not present won so far or the win rate as complete.

A won or lost deal belongs to the period by `lastStatusChangeAt`. An open deal belongs to it by `forecastExpectedCloseDate`. Open deals without that date are a separate group; do not place them in the period by guessing.

## Work out

- **Won so far:** count and sum.
- **Expected:** open deals with a close date in the period that is today or later. Show the full sum, and a weighted sum: value × `effectiveProbability` ÷ 100. If the chance is missing or `null`, leave the deal out of the weighted sum and say how many.
- **Win rate:** won ÷ (won + lost) in the period, with both counts. Fewer than 20 closed deals: give the counts and say the rate is not reliable yet.
- **Late:** open deals whose close date has passed. They do not count as expected, also when the date is in the period.

Do the arithmetic step by step and check that the parts add up to the total.

## Answer

Three numbers first: won so far, expected, late. Then the deals behind "expected", largest first. Then what weakens the picture: deals with no value, no date or no chance, each with its count.

Say plainly that this is a sum of what the CRM says, not a prediction. No advice on what the business will earn.

Show the board in [the window](../../references/window.md) if this app can and the person wants to see the deals. Field names: [tools](../../references/tools.md).

To fix missing dates or values, go on with [changing deals](../../references/changing-deals.md) after a yes. Not signed in: do the same sums on a pasted list.

**End with next steps:** when the answer is ready, close it with one line of two short requests the person could type next, in their language, for example: You can also ask: "…" or "…". Take what fits this result; one of them may come from [another area](../../references/all-areas.md). Suggest only what a skill or tool here can do. This line replaces any other closing offer; if the window is shown, its `next` takes the place of the line. Leave it out while a change waits for a yes, when you had to ask a question, and after a refusal or an error. Not signed in: only what works from pasted text, before the sign-in note.

**Before you send the answer:** if there are no MakeBox tools and this conversation does not have the sign-in note yet, the answer must end with the short sign-in note from the top of this page, in the person's language, even when the work is complete without them.
