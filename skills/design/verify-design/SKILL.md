---
name: verify-design
description: Check that a design change is actually finished before Srihith sees it. Looks at the real page in a browser at his sizes (laptop, 393px phone, 3440x1440 ultrawide), both themes, and reduced motion, then works through interactions, states, stability, performance, console, and the tells checker, and reports what ran and what did not. Use before saying a design change is done, and whenever asked to verify, QA, or check a page or design change, including "verify it in a browser" or "check it before you tell me it is done".
---

# Verify a design

Done means he could open it right now and not find the problem himself. This skill checks that, and reports honestly on what it could not check.

## Read first

- [references/verify.md](references/verify.md): the checklist and the report format.
- [references/floor.md](references/floor.md): the rules a finished page must meet.

## 1. Open the real thing

Use whichever browser tool the session has: a DevTools MCP, Playwright, or a built-in browser. Open the actual route, not the mockup. If nothing can open a browser, say so at the top of the report. Every visual check below then counts as not verified.

Look at it at about 1440 wide, at 393 wide, and at 3440 by 1440. Check both themes if there are two, and the reduced-motion path.

## 2. Work the checklist

Go through every item on the verify page in order. For each one, write **pass**, **fail**, or **not checked**, with the evidence: a computed value, a screenshot, a console line, a command's output. Fix the failures and check them again. Do not tick an item from memory or from reading the code.

Measure where the eye is fooled: alignment by computed position, colour by computed style, layout shift by watching the load.

## 3. Run the checker last

```sh
npx -y github:12g3nd/design tells <path>
```

No errors. Every remaining warning should be one that `DESIGN.md` records as deliberate.

## 4. Report

- **Changed:** what this work changed, in a few lines.
- **Checked:** each check that actually ran, with its result.
- **Not verified:** each check that did not run, and why.
- **URL:** the localhost or live address.
- **Open:** anything still unresolved, said plainly.

Never say a change is done, live, or deployed without evidence for it.
