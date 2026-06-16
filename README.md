<p align="center">
  <img src="./headline.png" alt="html-explainer" />
</p>

# html-explainer

A Claude Code skill that turns substantive explanations, comparisons, walkthroughs, and reports into **fun, editorial, single-file HTML artifacts** instead of walls of markdown — with a built-in *highlight-to-explain* widget powered by an LLM.

Inspired by [The unreasonable effectiveness of HTML](https://claude.com/blog/using-claude-code-the-unreasonable-effectiveness-of-html).

---

## What it looks like

Warm cream background, deep ink text, **Instrument Serif** display headlines, **Inter** body, **Caveat** marginalia, coral/butter/sky accents. Less "SaaS dashboard," more *Quanta Magazine* or a Stripe Press book page.

Every generated artifact ships with:

- **Mermaid** flowcharts, sequence, state, ERD, mindmap — declarative diagrams
- **rough-notation** hand-drawn underlines, circles, highlights on prose
- **Alpine.js** for tabs / toggles / copy buttons without a build step
- **Lucide** icons
- **Lottie** animations (`<lottie-player>`) — embed free animations from lottiefiles.com sparingly
- **Drawflow** (optional) for React Flow–style interactive node graphs
- **Highlight-to-Explain widget**: select any text → ✦ Explain → an LLM streams an inline, context-aware explanation into a popover anchored to your selection

All single-file, all CDN, zero build step.

## Install

```bash
git clone https://github.com/adaminspaceship/html-explainer.git ~/.claude/skills/html-explainer
```

That's it. Restart Claude Code (or start a new session) and the skill will be auto-discovered.

## Use

Just talk to Claude normally. The skill auto-fires on requests like:

- *"explain how React Fiber works"*
- *"walk me through OAuth"*
- *"compare Postgres and SQLite for this use case"*
- *"diagram the auth flow"*
- *"break down what just happened in this PR"*
- *"make me a cheatsheet for git rebase"*

Claude will copy the template, edit only the content sections, save the file in your current working directory, and `open` it in the browser.

## The Highlight-to-Explain widget

Every artifact has it built in. The flow:

1. Highlight any phrase in the rendered HTML
2. A small `✦ Explain` pill appears above the selection
3. Click — an LLM streams a 2-4 sentence explanation into a popover anchored below
4. The LLM gets **rich context**: document title, subtitle, nearest section heading, and the containing paragraph — so explanations are grounded in the document, not generic dictionary answers

### Configuration

- **Provider**: Google Gemini API (browser-direct, `streamGenerateContent?alt=sse`)
- **Text model** (selection explanation): `gemini-3.1-flash-lite`
- **Image model** (baked illustrations): `gemini-3.1-flash-image`
- **API key**: a single Gemini API key (`AIza…`) handles both. Prompted once on first interaction; stored only in your browser's `localStorage` under `html-explain-gemini-key`. Sent only to `generativelanguage.googleapis.com`. Get one free at https://aistudio.google.com/apikey. The popover has a `⚙ reset key` button.

To swap models, edit the `TEXT_MODEL` / `IMAGE_MODEL` constants at the top of the widget script in `base.html`.

## What's in the box

```
html-explainer/
├── SKILL.md       # Trigger description and authoring instructions for Claude
├── base.html      # The canonical template — all generated artifacts start from this
├── example.html   # A worked explainer demonstrating every library + the widget
├── README.md      # This file
└── LICENSE
```

## Customizing the aesthetic

`base.html` is the single source of truth for the look. Edit it to your taste:

- **Palette**: `tailwind.config` → `theme.extend.colors` (cream, ink, coral, butter, plum, sky, blush)
- **Fonts**: change the Google Fonts URL + the `fontFamily` map
- **Background gradient**: the `body::before` rule (paper-grain coral + sky radials)
- **Mermaid theme**: the `mermaid.initialize` call at the bottom of `<body>`
- **Widget models**: `const TEXT_MODEL = 'gemini-3.1-flash-lite'` and `const IMAGE_MODEL = 'gemini-3.1-flash-image'` at the top of the widget script

All future artifacts inherit your changes automatically (they copy from `base.html`).

## Why HTML

Markdown was built for *reading*. HTML was built for *staying in the loop* — comparison grids, diagrams that move, sliders, tabs you can flip between, hand-drawn annotations on key phrases. Past ~100 lines, markdown collapses into a wall; HTML keeps shape.

> "The real reason I use HTML instead of Markdown is that it helps me feel much more in the loop with Claude." — [the article](https://claude.com/blog/using-claude-code-the-unreasonable-effectiveness-of-html)

## Stack

- [Tailwind CSS](https://tailwindcss.com) (Play CDN — utilities only, no DaisyUI)
- [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif), [Inter](https://rsms.me/inter/), [JetBrains Mono](https://www.jetbrains.com/lp/mono/), [Caveat](https://fonts.google.com/specimen/Caveat)
- [Mermaid](https://mermaid.js.org/) — diagrams
- [rough-notation](https://roughnotation.com/) — hand-drawn annotations
- [Alpine.js](https://alpinejs.dev/) — sprinkles of reactivity
- [Lucide](https://lucide.dev/) — icons
- [Drawflow](https://github.com/jerosoler/Drawflow) (optional) — React Flow–style node editor
- [Chart.js](https://www.chartjs.org/) (optional) — charts

## License

MIT — see [LICENSE](LICENSE).
