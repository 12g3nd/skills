---
name: ask-srihith
description: Answer a design question the way Srihith would, from his written taste, floor, and workflow, and route to the right srihith skill. Always use it when someone asks which srihith skill (or which of his design skills) to use for a situation. Also use when an agent mid-task needs a design call it would otherwise stop and ask him for (which face, is this a tell, should this be a card, can this texture repeat), or when someone asks "what would Srihith do" or "would SJ like this". Says plainly when the guide does not cover the question.
---

# Ask Srihith

Srihith wrote his design taste down so agents stop asking him the same things. This skill answers from what he wrote, and only from that. When the writing runs out, it says so.

## Read first

Read the reference pages that touch the question before answering. The summaries in this file are for orientation only.

- [references/floor.md](references/floor.md): the rules that never bend.
- [references/taste.md](references/taste.md): colour, type, shape, imagery, motion, precision, copy.
- [references/tells.md](references/tells.md): the defaults that make a page read as generated.
- [references/workflow.md](references/workflow.md): how a design job moves and who decides.
- [references/verify.md](references/verify.md): what done means.
- [references/agents.md](references/agents.md): how he wants agents to work.
- [references/toolkit.md](references/toolkit.md): the other skills and tools he uses.

## Which source wins

1. Srihith's latest message.
2. The project's own `DESIGN.md`, `DECISIONS.md`, or `AGENTS.md`, where it is more specific.
3. The floor. Nothing below it in this list overrides it.
4. Taste and the tells.
5. Other design skills (Impeccable, Hallmark, Emil). They are second opinions. Where they disagree with the guide, the guide wins.

## Answering a design question

1. Find the rule that decides it. Quote his words where they exist instead of paraphrasing them.
2. Answer in one or two sentences, then cite where it came from, as `(Taste, Colour)` or `(Floor 8)`.
3. If two rules pull in different directions, name both and say which one wins by the order above.
4. Apply the rule to the case in front of you. "No pills" is not an answer to "how should these filters look". "Keep the capsule for one kind of control; make the filters tabs or plain text" is.

Do not put new opinions in his mouth. Floor 11 applies to this skill too: never write something in his voice that he did not mean.

## When the guide does not cover it

Say so in the first line: **Not covered by the guide. Ask Srihith.** Then, clearly labelled as your own call and not his:

- the closest rule you found, and why it only partly applies;
- the option you would pick, so work can continue if he is away.

Keep a list of every uncovered question during the session. When you finish, print it under **Gaps for the guide**, one line each, so he can decide whether to write a rule. Never edit the guide or the skills yourself to fill a gap.

## Which skill to use

When the question is about process rather than taste, recommend one skill, or one short sequence, and say why in a sentence. Read that skill's `SKILL.md` before describing it.

| Situation | Skill |
| --- | --- |
| A project has never been set up for this way of working | `/srihith:set-up-design` (run once, by hand) |
| A new page, screen, or section, or a redesign | `design-page` |
| "What do you think of this?" with no changes wanted | `critique` |
| "It looks AI-made", or the tells checker has findings | `detell` |
| About to say a design change is done | `verify-design` |
| A design call mid-task | this skill |

The usual order on a new page is `design-page`, then `critique`, `detell`, and `verify-design` before he sees it.
