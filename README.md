# Capital One — Is the cheaper transfer route really cheaper?

Work sample for **Senior Business Analyst, Retail Bank Enterprise Payments** by [Shalaka Deshpande](https://www.linkedin.com/in/shalaka3/)

A lower processing fee can hide the cost of investigating failed transfers.

[Open the demo](https://shalaka003.github.io/capital-one-route-cost/)  •  [Read the brief](brief.pdf)  •  [Try the sandbox](https://shalaka003.github.io/capital-one-route-cost/sandbox.html)  •  [Product reference](https://www.capitalone.com/learn-grow/money-management/pending-transactions/)

## Try it

- **Inspect rework** — The lower fee leaves the team $200 worse off once extra investigations are included. Keep the existing route.
- **Preview shadow test** — The lower-rework case saves $220. Test on historical traffic and check failures before considering a live change.

## Decision rule

Replay four weeks of eligible transfers. Include unresolved cases in cost per transfer and reject savings that come with slower or less accurate completion.

---

Independent proposal with simulated examples. To run locally, open `index.html` in a browser.
