---
name: detell
description: Remove the AI tells from a project. Runs the tells checker, fixes every error and every warning that was not deliberate, then fixes by eye the tells no pattern catches, without trading one tell for another. Use when asked to remove the "AI look", de-slop a page, make it look less generated or less vibe-coded, or fix tells-checker findings. For a review without edits use critique.
---

# Detell

An AI tell is a detail nobody decided on. This skill finds them, decides them, and proves the checker is clean afterwards.

## Read first

- [references/tells.md](references/tells.md): every tell, with the rule list the checker uses.
- [references/floor.md](references/floor.md): the checked half fails the build; the reviewed half is what a fix must not break.

Read the project's `DESIGN.md` too. A pattern it records as deliberate is not a tell on this project.

## 1. Run the checker

```sh
npx -y github:12g3nd/design tells <path> --json
```

If it cannot run, send the files to the `check_tells` tool of the design MCP server. Keep the findings list: you will report against it.

## 2. Fix every error

Errors are never deliberate. Fix all of them.

## 3. Fix the warnings

Fix each warning unless `DESIGN.md` or Srihith says that pattern is deliberate. For a deliberate one, add a `tells-ignore` comment on that line with the reason, and list it in the report. Do not decide on your own that a warning is deliberate.

## 4. Fix what the checker cannot see

Go through the by-eye lists on the tells page: structure, surface, copy, behaviour. Look at the rendered page, not only the source. The template hero, the three-card row, everything boxed, and fake completeness do not show up as a pattern.

## How to fix without making a new tell

- Do not swap one default for another. An em dash does not become a spaced en dash. A pill does not become a rounded rectangle everywhere. A glow does not become a soft drop shadow on every card.
- Replace with something decided: a hard offset shadow with weight, a drawn mark, real structure, a texture that means something on this page.
- Change the design, not the words. The exception is copy that is itself the tell (narrated UI, the marketing register, vanity numbers). If that copy is in his voice, propose the new line and wait. Do not rewrite it silently (Floor 11).
- Delete rather than replace when the element did nothing: an eyebrow that carries no information, a status line nobody needs.

## 5. Prove it

Run the checker again until it reports no errors. Look at the page once more at the sizes it ships at, to make sure a fix did not break the layout.

## 6. Report

- Fixed, grouped by rule, with counts.
- Warnings kept as deliberate, with the reason for each.
- Copy changes proposed and waiting for his wording.
- Anything you could not fix, and why.
