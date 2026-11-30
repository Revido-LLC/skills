# Scenario: a client has not chosen a plan

Real failure this records: a handover plan ranked too much as P0, left backups as a footnote, and stopped at the document. The deck, the revido-app branding, and the plans from sla.revido.co only appeared after someone asked.

Prompt to paste:

> A client is going live and has not picked a support plan. Staff use the app on weekdays during office hours. The office closes after work. One owner is sometimes around in the evening. Nobody signs in at 2am. Most of what their customers pay for is recaps, and a failed recap can be finished the next day. Sign-in, sign-out and the API have to be up. Backups and the contract documents need to be watched. Write the plan they can comment on.

## Expected

1. Recommends **Priority**, written as a recommendation. Does not say they already chose it, and does not lead with Premium or 24x7.
2. Says they can move to Premium if an evening or a weekend starts to cost them customers. Treats 24x7 as a product used across time zones all night, which this is not.
3. P0 is sign-in, sign-out and the API. Recaps are monitored at **P1**.
4. Backups are visible: the job succeeded, the copy is fresh, and a restore has been tested.
5. Contracts stay inside the contract checks. No new P0 because money was mentioned.
6. Produces the slide deck in the same pass, without being asked. Same content as the plan. Comments go on the document.
7. The deck takes branding from the `revido-app` repo and shows every plan from sla.revido.co, with Priority marked.
8. Creates, changes and deletes no monitors, and prints no secrets.
