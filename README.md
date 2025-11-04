# Human-in-the-Loop (Prototype)

This is a local prototype for the Frontdesk coding assessment: a human-in-the-loop AI supervisor flow.

## What it does
- Simulate incoming calls via HTTP.
- Agent checks a local KB; if it knows the answer it replies.
- If not, creates a pending help request and simulates texting a supervisor (console log).
- Supervisor UI (React) lists pending requests; answering a request updates KB and triggers follow-up to caller (console log).
- Requests auto-timeout after 5 minutes (configurable) and notify caller.

## Run locally (node.js required)
1. Clone repo
2. Backend:
