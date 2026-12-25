# Sales Pipeline for GoHighLevel

Your deals on one board: what is open, what is stuck and what to do next.

## What you can do

- **See the board.** Every stage with its deals, their value and how long they have been there.
- **Find stuck deals.** Deals that sit in one stage too long, with the reason when the thread shows it.
- **Get the next step.** Claude reads the thread, notes and appointments of a deal and says what to do.
- **Update deals.** Move a stage, change a value, mark won or lost, or add a new deal.
- **Forecast.** What is likely to close this month, from the dates and chances in your CRM.

## Try it

- "Show my pipeline."
- "Which deals are stuck and why?"
- "What should I do next with the kitchen remodel deal?"
- "Move the Park fence deal to Proposal sent and set the value to 1,800."

## The window in the chat

A board with your stages and deals. Tap a deal, choose a new stage, and send the moves to the chat. It appears where the app can show an artifact or an inline visual; elsewhere you get a normal table or list. The window itself changes nothing. Its button hands your choice back to the chat.

## What it changes

Looking, planning and forecasting change nothing. After you approve the list with the old and new value, Claude updates the deals one by one and reads each one back. Moving or adding a deal can start automations you built on that stage, such as messages to the customer. Claude reminds you of that before it asks.

The plugin connects to the MakeBox server at `https://mcp.makebox.ai/ghl/mcp`. The same connection has more tools than this plugin uses, for other parts of GoHighLevel, also ones that send, change and delete. The skills here do not use them, and Claude is told to show you every change and ask first.

## What you need

A MakeBox account with your GoHighLevel location connected. Without it Claude can sort deals and plan next steps from a list you paste.

Sign in once: in Claude open Customize, Connectors, makebox-ghl, Connect. In Claude Code use `/mcp`, choose `makebox-ghl`, then Authenticate. Signing in does not start a plan; working with your CRM needs one. Then connect your location in your account with its Location ID and a Private Integration Token. Enter the token only there, never in the chat. Your account: https://mcp.makebox.ai/account/

This plugin is part of MakeBox for GoHighLevel and uses the same account as the other MakeBox plugins for GoHighLevel. Choose this one for deals and stages. To answer leads use Lead Follow-Up. For invoices and payments use Invoices & Payments.

## Data

Every request and every answer passes through the MakeBox server, including message texts and contact details, with the access you gave your location. Claude asks only for what the task needs. What Claude reads, such as names, deals and their values, messages, notes, tasks and appointments, becomes part of your conversation with Claude. The plugin contains no scripts that run on your computer, no hooks and no keys. The window is one HTML page with no outside requests. See the [privacy policy](https://mcp.makebox.ai/account/privacy-ghl.html) and [terms](https://mcp.makebox.ai/account/terms-ghl.html).

## Good to know

A forecast is arithmetic on the numbers in your CRM, not a promise. Deleting deals or whole pipelines is not part of this plugin.

Help: https://mcp.makebox.ai/account/support-ghl.html

MakeBox is independent and is not endorsed by HighLevel. Compatibility and feature availability depend on the underlying agency and provider settings.
