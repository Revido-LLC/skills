# Client deck

Produce this in the same pass as the written plan, when the client will read it or comment on it. Do not wait to be asked. The written plan and the JSON stay the source of truth. The deck says the same thing and adds nothing.

## Content

- Same monitors, priorities, dev tasks and questions as the plan. Comments stay on the document, not on the slides. Say that on the first slide and the last, and name the document.
- The plan is a recommendation until they agree. The title says which plan we recommend, and that they have not chosen yet.
- Show every plan from sla.revido.co (read the page; prices, hours and response times come from there). Mark the recommended plan on its card. Do not show only that plan, and do not lead with the most expensive.
- One slide on why that plan, tied to when people actually use the product, plus the P0 line (sign-in, sign-out, the APIs), the P1 line (work that can be finished later), and backups (job succeeded, copy fresh, restore tested).
- Then what is watched, what has to be built before go-live, how an incident is handled, and the open questions.
- Skip a slide that does not apply. Robot checks appear as an upsell unless the recommended plan includes them.

## Look

Take the brand from the `revido-app` repo (`Revido-LLC/revido-app`). Do not invent one.

- Mark: `apps/marketing/src/components/patterns/branding/logo.tsx`
- Dark tokens: `packages/design-tokens/src/tokens.css`, the `.dark` block (background, foreground, card, muted, accent, danger, warning, success)
- Headings Space Grotesk, body Geist, as the marketing app uses them

A pptx that does not embed those fonts falls back to Calibri, so it still opens on the client's machine.

## Files

Write a pptx and a pdf. The pdf is what opens when the machine has no PowerPoint.
