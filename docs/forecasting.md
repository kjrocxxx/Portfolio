# AI revenue forecasting

Checks each sales forecast against what the customer actually said.

**Tools:** Spyne AI. AI conversation analysis, CRM, Slack

## The problem

The monthly revenue forecast was being missed by roughly 20 to 25%.

## What I built

- **Conversation layer.** An AI layer between the CRM and the account executive's emails, calls and meetings.
- **Deal estimates.** It extracts the expected close date, chance of closing, pricing under discussion and likely reasons for delay, and stores them.
- **Discrepancy flags.** A deal is flagged when the AI and account executive forecasts differ by more than 7 days.
- **Follow-through.** The right people are alerted on Slack, and flagged deals are reviewed weekly.

## How it runs

![Flow](../images/forecasting-flow.png)

## What it looks like

![Sample screen](../images/forecasting-screen.png)

## What it gives the team

- A second opinion on every close date, based on evidence.
- Slipping deals surface before month end.
- Delay reasons are recorded where the team can act on them.
