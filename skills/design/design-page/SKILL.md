---
name: design-page
description: Design or redesign a page, screen, or site section as its own world, the way Srihith works. Grills first, derives a direction from the subject, builds three mockup directions, stops until he picks one, then builds it into the real route. Use when asked to design, redesign, or create a page or surface that has to look designed rather than generated. Not for reviewing existing work (critique) or stripping AI tells from it (detell).
---

# Design a page

A page can feel like its own world. This skill gets there without guessing: settle the brief, find the world in the subject, show directions, and build only what he approved.

## Read first

- [references/floor.md](references/floor.md): nothing below ships if it breaks one of these.
- [references/taste.md](references/taste.md): colour, type, shape, imagery, motion, copy.
- [references/workflow.md](references/workflow.md): the loop this skill follows.
- [references/briefs.md](references/briefs.md): the briefs he reuses, including how to read his references.

Then read the project's `DESIGN.md` and `PRODUCT.md`. If there is no `DESIGN.md`, say that `/srihith:set-up-design` would create one, and carry on.

## 0. Size the job

- **A page, a screen, or a redesign:** do every step below.
- **A section, a component, or a list of small edits:** skip the mockups (steps 3 and 4), say why in one line, and go to step 5. Treat a numbered list of edits as a checklist, and use his wording exactly as written.

## 1. Grill

Follow the workflow page: rounds of numbered questions, lettered options, a recommended answer on each. Ask about intent, audience, constraints, and what must not change. Do not ask what the repository can tell you. When the answers settle, restate the brief in a few lines and put the decisions in `DESIGN.md`.

## 2. Find the world in the subject

Do not draw a direction at random, and do not start from "a typical [kind of] page". That is the thing to beat. Treat the subject as a medium: a shelf for media, a register for a guestbook, a radio dial for transmissions, a spreadsheet for business.

For each candidate world, write down:

- the object or medium it borrows, and why it fits this content;
- where its colours come from (a paper stock, an ink, a transit line, a material);
- the one display face used once, customised, and the body face;
- the texture, and what it means on this page;
- how the structure and the interaction differ from the other candidates.

Reject any candidate whose world or texture is already in the **Worlds used** table (Floor 8). Reject any that needs props he does not own or events that did not happen (Floor 1). Physical metaphors only count when they are convincing: real proportions, light that falls the way it would.

## 3. Build three directions

- Three working mockups, minimum, in the project's `mockups/` folder. Check that `mockups/` is ignored by git, and add it to `.gitignore` if it is not. Mockups are never committed or pushed.
- They differ in structure and interaction, not only in colour.
- Each uses real content at real length, and is named with one short word ("shelf", "register", "print-run").
- Serve them and give him the localhost URL as soon as the server is up.
- Run the tells checker on the mockups and fix every error before he sees them.

Offer the rolls: bolder, quieter, re-roll one direction, or combine two.

## 4. Stop

Wait for him to pick. Do not write to the real route before he approves a direction. If he likes none of them, go back to structure: a new palette on the same layout is not a new direction. If he cannot describe what he wants, mock up a few interpretations rather than asking him to be clearer.

## 5. Iterate on his notes

Work through every item in his list, including the small ones. Do not drop items or quietly reinterpret them. If one is unclear, make your best call and say what you assumed.

## 6. Build it into the real page

Carry the decisions, not the mockup's shortcuts: real data, every state (empty, loading, error, success), performance, mobile, both themes, reduced motion. Then update `DESIGN.md`:

- **Direction**: the approved world in a few lines.
- **Worlds used**: a new row with the page, the world, its textures and materials, and today's date.
- **Decisions**: anything settled along the way.

## 7. Before he sees it

Run `critique`, fix what it finds, then `detell`, then `verify-design`. If those skills are not installed, follow their reference pages directly. Report the URL, what changed, and what is still open.
