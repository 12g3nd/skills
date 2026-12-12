---
name: set-up-design
description: Set a project up once for Srihith's design workflow. Grills briefly, then writes PRODUCT.md and a DESIGN.md seeded from his taste with a log of worlds already used, adds the AI-tells checker to the project's checks, offers the design MCP server, and points AGENTS.md at the srihith skills. Run by hand, once per project, before the other srihith skills.
disable-model-invocation: true
---

# Set up design

Prepares a project so the other srihith skills have something to read. Run it once. Running it again updates what is there and never starts over.

## Read first

- [references/floor.md](references/floor.md) and [references/taste.md](references/taste.md): what DESIGN.md is seeded from.
- [references/briefs.md](references/briefs.md): the questions he usually answers at the start of a job.
- [references/connect.md](references/connect.md): the MCP server and the checker.

## 1. Look before asking

Find out everything you can from the repository first. Do not ask him for anything a file can tell you.

- Existing `PRODUCT.md`, `DESIGN.md`, `DECISIONS.md`, `AGENTS.md`, `CLAUDE.md`, and any `.impeccable/` folder.
- The stack, the build and check scripts, how the site is served locally, and whether there are themes.
- What is already on screen: open the running app if it starts easily, and note the current fonts, colours, and textures.

Nothing gets overwritten. Where a file exists, propose the change as a diff and apply it only on his yes.

## 2. Grill, briefly

Ask in rounds, in the format from the workflow page: numbered questions, lettered options, a recommended answer on each, so he can reply `Q1. (a)` or `yes to all`. Ask only what the repository could not tell you. Usually that is:

- who the project is for, and what it must do for them;
- whether it has a home page, and what the five-second test must show;
- what must not change (content, data, features, existing identity);
- where the colours come from, if they already come from somewhere;
- worlds, metaphors, or textures he has used on other projects, so they go in the log and are not reused;
- which devices and themes it has to work on.

Stop when the answers would no longer change what you write.

## 3. Write PRODUCT.md

If the file carries an Impeccable schema marker (`<!-- impeccable:product-schema`), keep that schema and fill its sections. Otherwise use these sections: Platform, Users, Product purpose, Operating context, Constraints, Brand commitments. Plain sentences, his register, no marketing words.

## 4. Write DESIGN.md

Seed it like this, filled with what the grill settled. Leave a section empty rather than invent content for it.

```markdown
# Design

The floor and taste in the srihith skills apply here. This file adds what is specific to this project and wins where it is more specific.

## Direction
(Set by design-page once a direction is approved.)

## Colour origins
## Type
## Worlds used
| Page | World | Textures and materials | Date |
| --- | --- | --- | --- |

## Decisions
```

The **Worlds used** table is what stops a texture or metaphor from repeating (Floor 8). Put in the worlds from his other projects that he named in the grill.

## 5. Add the tells checker

- If the project has a `package.json`, add `"tells": "npx -y github:12g3nd/design tells ."`. If there is a `check` script, add the tells run to it so it fails on errors. Show him the diff.
- Without a `package.json`, add the command to the project's documented checks instead.
- Run it once and report the count of errors and warnings. Do not fix them here: that is `detell`.

## 6. Offer the MCP server

Check whether a `design` MCP server at `https://mcp.jarabana.com/mcp` is already connected. If not, show him the command from the connect page and run it only if he says yes, since it changes his agent configuration.

## 7. Point AGENTS.md at the skills

Add one short section to `AGENTS.md` (or `CLAUDE.md` if that is the only one):

```markdown
## Design
Design work follows the srihith skills (github.com/12g3nd/skills) and DESIGN.md. Before showing design work, run critique, detell, and verify-design.
```

## 8. Report

List every file created or changed, the checker's counts, anything he declined, and the questions that are still open.
