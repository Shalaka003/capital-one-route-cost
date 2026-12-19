# Route economics · Capital One

**Include investigations in the cost of a transfer.** Payments teams can compare a quoted fee with the cost of resolving exceptions before moving volume.

[Open the interactive concept](https://shalaka003.github.io/capital-one-route-cost/) · [One-page proposal](brief.pdf) · [Product reference](https://www.capitalone.com/learn-grow/money-management/pending-transactions/)

![Interactive preview of Route economics](preview.png)

## Try both paths

Start in **Routing comparison · 10,000 transfers**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Inspect rework | The lower fee leaves the team $200 worse off once extra investigations are included. Keep the existing route. |
| Preview shadow test | The lower-rework case saves $220. Test on historical traffic and check failures before considering a live change. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

Four cents across 10,000 transfers saves $400 before rework. At $12 per investigation, the 34th extra investigation wipes out the savings. Hold transfer type and amount band constant. The model is for route evaluation only.

## Pilot and rollback

**Primary measure** · Total servicing cost per settled transfer

Replay four mature weeks with Operations and Governance. Measure total cost per eligible transfer including unresolved cases, completion time and error rate. Exclude routes without confirmed eligibility. Stop if timeliness or accuracy deteriorates, even when cost falls.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with Capital One. No production connections, transactions or live writes.
