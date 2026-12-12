<!-- tells-ignore-file: this README names the tells the skills remove. -->

# Skills for pages that don't look generated

My agent skills for design work. They make Claude Code, Codex, and other agents design the way I do, from my written rules, so the result looks like someone made it on purpose.

Agents are good at producing a page. Left alone they produce the same page: the dark hero with one italic word, three equal cards, a pill on everything, a glowing dot meaning "saved". None of it is wrong on its own. Together it reads as vibe-coded, and I got tired of typing the same corrections into every session.

So I wrote the corrections down as a [design guide](https://design.jarabana.com/guide/), and these skills are that guide turned into steps an agent can follow. They are small, they do one job each, and they work without any other design skill installed.

## Install

A plugin updates itself. `npx skills` copies editable files that you update by hand. Pick one per agent, because installing both gives you every skill twice.

### 1. Get the skills

<details>
<summary><strong>Claude Code</strong></summary>

```text
/plugin marketplace add 12g3nd/skills
/plugin install srihith@12g3nd
```

Plugin skills are namespaced, so you call them as `/srihith:design-page`, `/srihith:critique`, and so on. Claude also picks them up on its own when your request matches.

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add 12g3nd/skills
codex plugin add srihith@12g3nd
```

</details>

<details>
<summary><strong>Any other agent, or editable files</strong> (manual updates)</summary>

```bash
npx skills@latest add 12g3nd/skills
```

When the installer asks which skills to take, include `set-up-design`. To update, run `npx skills@latest update`.

</details>

### 2. Run `/srihith:set-up-design`

Run it once per project. It will:

- read the project before asking anything it could find out for itself;
- ask a short round of questions about who the project is for and what must not change;
- write `PRODUCT.md`, and a `DESIGN.md` with a log of the worlds and textures already used;
- add the AI-tells checker to the project's checks, and offer the design MCP server.

### 3. Design something

```text
/srihith:design-page redesign the reading page
```

## Why these skills exist

### #1: Every page comes out the same

> "A typical blog page" or "a typical travel page" is the thing to beat, not the target.

**The problem.** Ask an agent for a page and you get the median of every page it has seen. Ask twice and you get the same page twice.

**The fix** is [`design-page`](./skills/design/design-page/SKILL.md). It treats the subject as a medium (a shelf for media, a register for a guestbook, a radio dial for transmissions) and derives the direction from there instead of from a template. It builds three directions that differ in structure, not only in colour, and then stops until you pick one. It also logs every world it uses in `DESIGN.md` and refuses to use one twice.

### #2: The page looks generated

> An AI tell is a detail nobody decided on. One tell is forgivable. Five of them together are what make people say "vibe-coded".

**The problem.** The generated look is a pile of small defaults: em dashes, eyebrow labels, pills, gradient glows, sentences that explain what clicking does. Each one is easy to miss, so they survive review.

**The fix** is [`detell`](./skills/design/detell/SKILL.md). It runs the [tells checker](https://design.jarabana.com/guide/tells.html) for the mechanical ones, fixes them without swapping one default for another, and then looks at the rendered page for the tells no pattern can catch.

### #3: Agents stop to ask me the same things

**The problem.** Which face, is this a tell, can this be a card. Either the agent interrupts me, or it guesses and I correct it later.

**The fix** is [`ask-srihith`](./skills/design/ask-srihith/SKILL.md). It answers from what I wrote and cites the rule. When the guide doesn't cover a question, it says so instead of making up my opinion, and it lists the gaps so I can write the missing rule.

### #4: "Done" isn't done

> Done means I could open it right now and not find the problem myself.

**The problem.** An agent reads its own diff and calls the work finished. Then the icon sits two pixels off centre on a phone and the dark theme has pure black in it.

**The fix** is [`critique`](./skills/design/critique/SKILL.md) before showing anything and [`verify-design`](./skills/design/verify-design/SKILL.md) before calling it done. Both look at the real page at real sizes, and both report what they could not check.

### The floor

Underneath all of them is [the floor](https://design.jarabana.com/guide/floor.html): eleven rules that never bend (nothing invented, no pure white on pure black, each world used once, my words stay mine), plus the checker's error rules. Taste bends to the page. The floor doesn't.

## Reference

Like [Matt Pocock's skills](https://github.com/mattpocock/skills), these split on who invokes them. **User-invoked** skills run only when you type them. **Model-invoked** skills can also be picked up by the agent when the task fits.

### Design

**User-invoked**

- **[set-up-design](./skills/design/set-up-design/SKILL.md)**: Set a project up once. A short grill, then `PRODUCT.md`, `DESIGN.md` with a worlds-used log, the tells checker in the project's checks, and a pointer in `AGENTS.md`.

**Model-invoked**

- **[design-page](./skills/design/design-page/SKILL.md)**: Design or redesign a page as its own world. Grill, derive the world from the subject, three mockup directions, a hard stop for your pick, then build it into the real route.
- **[critique](./skills/design/critique/SKILL.md)**: A strict, read-only review against the taste and the floor. A ranked list of specific fixes, each citing the rule it breaks.
- **[detell](./skills/design/detell/SKILL.md)**: Remove the AI tells. The checker's errors and warnings, then the tells you only see on the rendered page.
- **[verify-design](./skills/design/verify-design/SKILL.md)**: The done check. The real page at 1440, 393, and 3440 by 1440, both themes, reduced motion, states, console, and the checker, with an honest report of what ran.
- **[ask-srihith](./skills/design/ask-srihith/SKILL.md)**: Answer a design question from the guide, or say which skill fits. Says "not covered" rather than guess.

## How it stays honest

The rules live in one place: the guide at [design.jarabana.com](https://design.jarabana.com/guide/), written in markdown in [12g3nd/design](https://github.com/12g3nd/design). Each skill's `references/` folder is generated from those pages, so the skills, the website, the [MCP server](https://design.jarabana.com/guide/connect.html), and the checker can't drift apart. The steps in each `SKILL.md` are written by hand here.

Each skill has trigger cases in [`evals/`](./evals): prompts that should reach it, and prompts that should go to a neighbouring skill instead. They run with `claude plugin eval` before every release.

## License

[MIT](./LICENSE).
