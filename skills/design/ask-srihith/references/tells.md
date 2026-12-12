<!-- tells-ignore-file: generated from the guide, which quotes the tells it describes. -->
<!-- Generated from https://design.jarabana.com/guide/tells.html by github.com/12g3nd/design. Edit the guide, not this file. -->

# AI tells

> The small defaults that make a page read as generated, and what to do instead.

An AI tell is a detail nobody decided on. One tell is forgivable. Five of them together are what make people say "vibe-coded". Remove them before showing me anything.

The checker catches the mechanical ones. Run it on a project, or call `check_tells` through the MCP server:

```sh
npx github:12g3nd/design tells .
```

The rule list at the end of this page is generated from the same rules the checker uses. Some tells can't be caught with a pattern, so judge these by eye:

## Structure

- **The template hero.** A dark rounded card with a big two-line headline, one italic word, a sentence of reassurance, and abstract line art on the right.
- **The three-card row.** Three equal boxes with an icon, a bold title, and two lines of text each. Usually résumé, email, projects or feature, feature, feature.
- **Everything boxed.** Every section in a bordered, rounded card with the same padding. Use rhythm, rules, and space instead.
- **Eyebrows everywhere.** A tiny, tracked-out uppercase label above every heading.
- **Icon on every row.** Stock line icons next to every navigation item, as if the words were not enough.
- **Pill soup.** Filter chips, tags, buttons, badges, and toggles that are all the same capsule.

## Surface

- **Gradient blobs and glows.** Soft radial gradients behind content, glowing borders, neon drop-shadows on hover.
- **Grid paper.** A faint square grid behind a hero or section.
- **Starfields.** Overused across the web. Only use one if the page is literally about space, and then make it specific (seeded, scroll-linked, clipped to one element).
- **Glassmorphism for its own sake.** Frosted panels over a busy wallpaper.
- **The green pulse.** A softly pulsing dot meaning "saved", "live", or "online".

## Copy

- **Narrated UI.** Sentences explaining what clicking does, where things are saved, or that there is no account.
- **Vanity numbers.** Counts and streaks that nobody asked for.
- **Separators.** Em dashes, middots, and slashes doing a comma's job. This includes browser tab titles and RSS feeds.
- **Harsh casing.** ALL-CAPS greetings and headings that shout.
- **The marketing register.** Seamless, elevate, unlock, effortless, delve, supercharge, "not just X, it's Y".

## Behaviour

- **Fake completeness.** Invented metrics, testimonials, activity, or "connected" states that make a screen look finished.
- **The flash.** A basic or unstyled version visible for a moment before the real page.
- **Ornamental motion.** Things that animate because they can, not because something changed.

## Checked automatically

Errors fail the checker. Warnings are worth a look but can be deliberate.

- **Em dash.** Rewrite with a comma, colon, period, or parentheses. This includes tab titles and feeds. `em-dash`, error.
- **Middot used as a separator.** Use real structure (separate elements, a comma, a line break) or a custom mark drawn for the project. `middot`, error.
- **Placeholder text.** Use real content at real length. `lorem-ipsum`, error.
- **Spaced en dash standing in for an em dash.** Rewrite the sentence. Keep en dashes only for ranges such as 2019–2024. `spaced-en-dash`, warn.
- **Inline bullet used as a separator.** Separate the items with layout or punctuation instead. `bullet-separator`, warn.
- **Label prefixed with //.** Drop the code-comment costume and let the label stand on its own. `slash-label`, warn.
- **Uppercase label with a trailing underscore, like GUESTBOOK_.** Remove the underscore. `underscore-label`, warn.
- **Bracketed uppercase button text, like [ VIEW PROJECTS → ].** Make it a real button or a plain link with designed styling. `bracket-button`, warn.
- **Unicode triangle used as an icon or bullet.** Draw a custom SVG mark that matches the page, or use words. `triangle-glyph`, warn.
- **Sparkle, lightning, rocket, or party emoji in UI or copy.** Remove it. If the moment needs emphasis, design it. `sparkle`, warn.
- **All-caps greeting.** Use sentence case, the person's name, and the real time of day: "Good afternoon, Sam". `shouting-greeting`, warn.
- **Marketing register.** Say the specific thing it does, in plain words. `marketing-register`, warn.
- **Copy that narrates the interface.** Delete it. If the interaction needs explaining, redesign the interaction. `narrated-ui`, warn.
- **Social proof that may be invented.** Remove it unless it is real and sourced. `fake-proof`, warn.
- **Space Mono, one of the fonts most associated with generated sites.** Pick a mono with less baggage (IBM Plex Mono, Recursive) or an expressive face used once. `space-mono`, warn.
- **Pure white or pure black surface.** Use a paper or cream white and a warm or lifted black. Pure contrast reads as grating. `pure-black-white-surface`, warn.
- **Grid-paper backdrop.** Remove it, or replace it with a texture that means something on this page. `grid-paper`, warn.
- **Pulsing dot or element.** Show the state in words or with a designed mark that does not pulse. `pulse-dot`, warn.
- **Pills everywhere.** Keep the capsule for one kind of control. Use rectangles, tabs, tags, or plain text for the rest. `pill-overuse`, warn, from 6 per file.
- **Neon glow shadows.** Use a hard offset shadow with weight, or no shadow. `glow-shadow`, warn, from 3 per file.
