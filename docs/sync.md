# Mixpanel to HubSpot activity sync

Puts product usage on the CRM record, every day, with no server.

**Tools:** Murf.ai. Python, Mixpanel, HubSpot, GitHub Actions

## The problem

Sales could not see what a lead was doing in the product. The raw event volume was too large to load and filter in memory.

## What I built

- **Two-tier fetching.** High-value actions are exported individually. High-volume actions are counted on Mixpanel's side before download.
- **Rolling usage counts.** 24-hour, 7-day and 14-day activity on each contact.
- **No duplicates.** A self-pruning ledger records what has already been sent.
- **CRM kept clean.** Only existing contacts are updated; product users are never turned into new contacts.
- **Resilient runs.** Batched calls, rate-limit retries and a scheduled daily job in GitHub Actions.

## How it runs

![Flow](../images/sync-flow.png)

## What it looks like

![Sample screen](../images/sync-screen.png)

## What it gives the team

- Reps see product intent next to the deal.
- Lead lists can be filtered by recent usage.
- No server or database to maintain.
