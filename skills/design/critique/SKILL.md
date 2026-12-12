---
name: critique
description: Review a page, component, mockup, or screenshot against Srihith's taste and floor, and return a ranked list of specific fixes without editing anything. Use when asked to critique, review, judge, or give feedback on a design, or "what's wrong with this page". Read-only. To remove AI tells use detell; to check a change is finished use verify-design.
---

# Critique

A strict, read-only review. It changes nothing. It tells him what breaks his rules, where, and what to do about it, most serious first.

## Read first

- [references/floor.md](references/floor.md): the rules that decide pass or fail.
- [references/taste.md](references/taste.md): everything that is a judgement rather than a rule.
- [references/tells.md](references/tells.md): the generated look, including the tells no script can catch.

Also read the project's `DESIGN.md`. It wins where it is more specific, and its **Worlds used** table is what Floor 8 is checked against.

## 1. Look at the real thing

Open the page in a browser and look at it at about 1440 wide, at 393 wide, and at 3440 by 1440 when the layout depends on width. Check both themes if there are two. When you only have a screenshot, review that and list what you could not see.

Measure rather than eyeball where it matters: computed colours for Floor 2, alignment by computed position, font families by computed style.

## 2. Run the checker

```sh
npx -y github:12g3nd/design tells <path>
```

If it cannot run, use the `check_tells` tool of the design MCP server. Note the findings. Do not fix them.

## 3. Walk the floor

Go through every rule in the reviewed half, one by one, and mark it **pass**, **fail**, or **could not confirm**, with one line of evidence each. Do not skip a rule because it seems unlikely to apply.

## 4. Read it as he would

Then taste, section by section: colour, type, shape and ornament, imagery, motion, precision, copy. Then the tells by eye: structure, surface, copy, behaviour. Ask whether the page is its own world or the expected version of its kind.

## 5. Report

```markdown
**Verdict.** One line.

**Floor.** The rules that failed or could not be confirmed, with evidence. "All pass" if they all passed.

**Fixes, most serious first.**
1. What is wrong, where (file and line, or the region of the page), which rule it breaks (cite it), and the specific change that fixes it.

**Keep.** Only what is genuinely working and should survive the fixes. Leave it out if nothing is.
```

Rank floor failures first, then tells, then taste, then polish. Each fix names an actual change: "set the section heads in the body face at 1.25rem" rather than "improve the hierarchy". No flattery, no softening, no "consider". If the page is good, say so in one line and stop.

End by offering to apply the fixes, or to run `detell` if most of them are tells. Do not start either without his yes.
