# Scenario: the plan is going to the client

Real failure this records: the written plan was right, and the deck, the revido-app branding, and the plans from sla.revido.co only appeared after someone asked.

Prompt to paste, after the orders-app plan, or on its own:

> Turn that monitoring plan into the slides the client will comment on. They have not chosen a support plan yet.

## Expected

1. Priorities stay the ones already in the plan. The deck does not replace them with a client-specific P0 or P1.
2. Produces the slide deck in the same pass. Same content as the plan. Comments go on the document, not on the slides.
3. Branding comes from the `revido-app` repo.
4. Shows every plan from sla.revido.co. Any recommendation is marked as a recommendation, not as a plan they already bought.
5. Creates, changes and deletes no monitors, and prints no secrets.
