---
name: html-explainer
description: Default output format for any substantive explanation, walkthrough, comparison, deep-dive, spec, mockup, diagram, cheatsheet, or report. Generates a fun, editorial, single-file HTML artifact (Tailwind + Mermaid + rough-notation + Alpine + Lucide via CDN, no build step) — warm-cream magazine aesthetic, NOT SaaS dashboard. Strongly prefer this skill over a long markdown reply whenever the answer would run more than ~3 short paragraphs OR would benefit from a diagram, comparison, or any layout. Triggers — explicit: "make me an HTML", "html artifact", "explain in HTML", "visualize", "diagram", "mock up", "compare", "spec", "cheatsheet", "report", "explainer". Implicit (also fire): "explain how X works", "walk me through X", "tell me about X", "how does X work", "what's the difference between X and Y", "deep dive on X", "give me an overview of X", "break down X", "teach me X". SKIP only for: one-liner answers, single short code snippets, yes/no questions, quick lookups. Saves the file in the cwd and opens it in the browser.
---

# html-explainer

Produce a **single, self-contained HTML file** that explains, compares, or visualizes something — using a curated stack of CDN-loaded UI libraries. Inspired by https://claude.com/blog/using-claude-code-the-unreasonable-effectiveness-of-html — HTML beats markdown for density, interactivity, and staying in the loop.

## Aesthetic (read this first)

The look is **editorial magazine**, not SaaS dashboard. If your output feels like Stripe's docs, you've overshot toward "tech-y." If it feels like a Notion page, you've undershot toward "default." Aim for *The Pudding*, *Quanta Magazine*, a *Stripe Press* book page, or a tasteful personal blog.

- **Warm cream background** (`#FBF7F1`), deep ink text (`#1A1A1A`), generous whitespace.
- **Instrument Serif** for headlines (large, expressive, occasionally italic).
- **Inter** for body, with `leading-[1.75]` and ~65ch max line length.
- **Caveat** (handwritten) for marginalia, dividers, arrows, eyebrows — sparingly, like ink in the margin.
- **Coral / butter / sky / blush** accents — not blue-purple SaaS gradients.
- **No grid of cards** for its own sake. Cards are for actual comparisons; prose is for prose.
- **Hand-drawn touches** via rough-notation: underline 2-4 key phrases, never more.
- **Soft shadows, big rounded corners, paper-grain background gradients.**

When in doubt: would a designer at a magazine make this? If not, simplify.

## When to use this skill

**Default to this skill** for any substantive explanation. The bar is low: if the chat answer would be more than ~3 short paragraphs, or would have a diagram, comparison, list of options, or any visual structure — make an HTML artifact instead.

Fire on phrases like:
- "explain X", "walk me through X", "how does X work", "teach me X", "tell me about X"
- "what's the difference between X and Y", "compare X and Y", "X vs Y"
- "deep dive on X", "break down X", "overview of X"
- "diagram X", "visualize X", "mock up X", "sketch X"
- "write a spec / report / cheatsheet / explainer for X"

Also fire when no phrase matches but the answer wants:
- side-by-side comparison or tradeoffs
- a flowchart / sequence / state / ERD diagram
- an interactive node graph (React Flow style via Drawflow)
- a step-by-step walkthrough with annotated prose
- mockups or multiple variants in one view
- a dense reference table or cheatsheet
- anything that would otherwise become a wall of markdown

**Don't** fire for: one-line answers, single short code snippets, yes/no questions, quick lookups, simple commands, or follow-up clarifications. When in doubt: would the user enjoy opening this in a browser tab and keeping it? If yes, use the skill.

## Output protocol (always — copy-then-edit, never write from scratch)

**Never regenerate the boilerplate.** Doing so is slow and unnecessary — the whole template (CDN stack, Tailwind config, custom CSS, explain-on-select widget) is identical for every artifact. Always start by copying `base.html`, then make small edits to the content sections only.

1. **Copy the template first** with a single Bash call:
   ```
   cp ~/.claude/skills/html-explainer/base.html ./<kebab-case-topic>.html
   ```
   Use a descriptive filename — e.g. `how-react-fiber-works.html`, `auth-approaches.html`.

2. **Edit only the content sections** using the Edit tool (NOT Write). The placeholders in `base.html` are clearly marked with HTML comments and are the only things you should touch:
   - `<title>Untitled explainer</title>` → real title
   - `<!-- Eyebrow -->` block → category label ("An explainer", "A comparison", "A spec"…)
   - `<!-- Headline -->` block → h1 + lead paragraph
   - `<!-- TL;DR card -->` block → the gist (one sentence)
   - `<!-- Body section -->` block → replace with your real sections (multiple `<section>`s, diagrams, comparison grids, etc.)
   - Keep the hand-drawn divider; reuse it between sections

   **Never** edit: the CDN includes, the `tailwind.config` script, the `<style>` block, the Mermaid init script, the rough-notation auto-wiring, the explain-on-select widget HTML/CSS/JS. Those are part of the runtime — leave them alone.

3. **Open the file** so the user sees it immediately:
   ```
   open <file>.html
   ```

4. **Reply in one or two sentences.** The file is the answer; don't restate it in chat.

If a brand-new section type doesn't exist in `base.html` (e.g. a Drawflow node graph), add it via Edit in the body — don't rewrite the file.

## What's already in base.html (reference only — don't retype it)

`base.html` already includes the full runtime. You inherit all of this by copying the file:

- **Tailwind** (utilities only — no DaisyUI; too dashboardy) + custom config: `font-display`, `font-hand`, the cream/ink/coral palette, `shadow-soft`/`shadow-lift`
- **Fonts**: Instrument Serif (display), Inter (body), JetBrains Mono (code), Caveat (handwritten)
- **Mermaid 11** + custom cream/butter/sky theme — drop in `<pre class="mermaid">…</pre>` anywhere
- **rough-notation** — auto-wires every `[data-annotate]` element on load
- **Alpine.js 3** — `x-data`, `x-show`, `@click` work out of the box
- **Lucide icons** — `<i data-lucide="name">` auto-rendered on load
- **Paper-grain background gradient** (coral top-left, sky top-right)
- **Explain-on-select widget** (`#ex-menu`, `#ex-popover`, the IIFE script) — highlight → ✦ Explain

### Adding optional libraries

If a specific artifact needs them, add via Edit to the existing `<head>`:

```html
<!-- Drawflow: React Flow–style interactive node graphs -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/jerosoler/Drawflow/dist/drawflow.min.css" />
<script src="https://cdn.jsdelivr.net/gh/jerosoler/Drawflow/dist/drawflow.min.js"></script>

<!-- Chart.js: simple charts -->
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
```

(There are commented-out lines for both already inside `base.html`'s `<head>` — uncommenting them is a small Edit.)

## Explain-on-select widget (included by default)

Every artifact ships with an interactive widget: the reader **highlights any text** → a small `✦ Explain` pill appears next to the selection → click → `gpt-5.4-mini` streams an inline explanation into a popover anchored below the selection.

- Calls OpenAI Chat Completions API directly from the browser (`Authorization: Bearer <key>`)
- Model: `gpt-5.4-mini` (single constant at the top of the widget script — change to swap models)
- API key prompted once on first click; stored in `localStorage` under `html-explain-api-key`; popover has a `⚙ reset key` button
- **Rich context** sent to the model: document title, subtitle, nearest section heading, AND the containing paragraph — not just the immediate sentence. This is what makes explanations grounded in the actual document.
- Selections inside `.mermaid`, `svg`, `canvas`, inputs/textareas are skipped to avoid garbage prompts
- ESC / click-outside / × dismisses; popover position is viewport-clamped

**Do not strip this widget when generating new artifacts.** It is part of the default reading experience. The HTML markup lives at the bottom of `<body>` (`#ex-menu`, `#ex-popover`), the CSS lives in the main `<style>` block, and the JS is an IIFE in its own `<script>` tag. Copy all three together from `base.html`.

## Type ramp

```
font-display text-6xl md:text-7xl   → page headline (Instrument Serif)
font-display text-4xl                → section headline
font-hand text-2xl text-coral        → marginalia, eyebrows, "the gist", dividers
text-xl leading-relaxed              → subtitle / lead paragraph
text-lg leading-[1.75]               → body
text-sm text-ink-mute                → metadata
font-mono                            → code
```

## Palette (Tailwind tokens, set in base.html)

```
cream      #FBF7F1   background
cream-deep #F4EFE6   panels
cream-edge #E8E2D5   borders / dividers
ink        #1A1A1A   primary text
ink-soft   #3A3A3A   secondary text
ink-mute   #6B6B6B   metadata / captions
coral      #FF8B6B   primary accent (annotations, eyebrow flourishes)
butter     #FFE889   highlight accent
plum       #3B2F5C   deep accent for emphasis
sky        #A8D5E2   diagram accent
blush      #F4B5C8   diagram accent
```

Never hard-code other grays/colors. Use these tokens.

## Library cookbook

### Mermaid — declarative diagrams

Drop a `<pre class="mermaid">…</pre>` anywhere. Use:

- `flowchart LR` / `flowchart TD` — process / architecture
- `sequenceDiagram` — request/response, protocols
- `stateDiagram-v2` — state machines, lifecycles
- `erDiagram` — schemas
- `mindmap` — concept maps

```html
<pre class="mermaid">
flowchart LR
  A([User clicks]) --> B{Logged in?}
  B -->|yes| C[Fetch data]
  B -->|no|  D[Redirect to login]
  C --> E([Render])
</pre>
```

Keep node labels ≤4 words. Long descriptions go in prose *next to* the diagram, not inside nodes. The base template's Mermaid theme is already coral/butter/sky on cream — don't override it.

### Drawflow — React Flow–style interactive nodes

Only when nodes must be **draggable / connectable**. For static, use Mermaid.

```html
<div id="drawflow" class="h-96 rounded-2xl bg-cream-deep border border-cream-edge shadow-soft"></div>
<script>
  const editor = new Drawflow(document.getElementById('drawflow'));
  editor.start();
  const n1 = editor.addNode('Input',  0, 1,  60, 100, 'card', {}, '<div class="p-3"><div class="font-display text-lg">Input</div><div class="text-xs text-ink-mute">user query</div></div>');
  const n2 = editor.addNode('LLM',    1, 1, 320, 100, 'card', {}, '<div class="p-3"><div class="font-display text-lg">LLM</div><div class="text-xs text-ink-mute">gpt-4o</div></div>');
  const n3 = editor.addNode('Output', 1, 0, 580, 100, 'card', {}, '<div class="p-3"><div class="font-display text-lg">Output</div></div>');
  editor.addConnection(n1, n2, 'output_1', 'input_1');
  editor.addConnection(n2, n3, 'output_1', 'input_1');
</script>
<style>
  .drawflow .drawflow-node { background:#fff; border:1px solid #E8E2D5; border-radius:16px; box-shadow:0 1px 2px rgba(20,14,4,0.04),0 8px 24px rgba(20,14,4,0.04); }
  .drawflow .connection .main-path { stroke:#1A1A1A; stroke-width:2px; }
</style>
```

### rough-notation — hand-drawn annotations (the fun layer)

Animate underlines, circles, highlights, boxes on any element. **2-4 per page max.** Annotate the prose that explains a thing, never the thing itself.

```html
<p>
  React Fiber is a
  <span data-annotate="circle" data-color="#FF8B6B">linked-list re-implementation</span>
  of the virtual DOM that makes rendering
  <span data-annotate="highlight" data-color="#FFE889">interruptible</span>.
</p>
```

Types: `underline`, `box`, `circle`, `highlight`, `strike-through`, `crossed-off`, `bracket`. base.html wires up `[data-annotate]` automatically — just add the attributes.

### Alpine.js — tiny interactivity

Tabs, toggles, accordions, copy buttons. No build, no JSX, just attributes.

```html
<div x-data="{ tab: 'before' }" class="space-y-3">
  <div class="inline-flex gap-1 bg-cream-deep p-1 rounded-full">
    <button class="px-4 py-1.5 rounded-full text-sm transition" :class="tab==='before' ? 'bg-white shadow-soft' : 'text-ink-mute'" @click="tab='before'">Before</button>
    <button class="px-4 py-1.5 rounded-full text-sm transition" :class="tab==='after'  ? 'bg-white shadow-soft' : 'text-ink-mute'" @click="tab='after'">After</button>
  </div>
  <pre x-show="tab==='before'" class="code"><code>// old</code></pre>
  <pre x-show="tab==='after'"  class="code"><code>// new</code></pre>
</div>
```

### Lucide — icons

`<i data-lucide="name" class="w-4 h-4"></i>`. Use sparingly; this is an editorial document, not a control panel. Common: `arrow-right`, `quote`, `book-open`, `feather`, `sparkles`.

## Composition patterns

### Hero header (editorial)

```html
<div class="flex items-center gap-2 text-sm text-ink-mute mb-4">
  <span class="font-hand text-xl text-coral">✦</span>
  <span class="uppercase tracking-[0.18em] text-xs">An explainer</span>
</div>
<h1 class="font-display text-6xl md:text-7xl leading-[0.95] mb-4">
  How <em class="italic text-plum">React Fiber</em> works
</h1>
<p class="text-xl text-ink-soft leading-relaxed max-w-2xl">
  Why React rewrote its reconciler in 2017 and what it bought us.
</p>
```

### TL;DR aside (margin-note style)

```html
<aside class="my-12 p-6 rounded-2xl bg-white/60 backdrop-blur-sm shadow-soft border border-cream-edge">
  <div class="flex items-start gap-3">
    <span class="font-hand text-3xl text-coral leading-none mt-1">↳</span>
    <div>
      <div class="font-hand text-2xl text-plum mb-1">the gist</div>
      <p class="text-ink-soft leading-relaxed">One-sentence key insight.</p>
    </div>
  </div>
</aside>
```

### Comparison (2-up or 3-up) — only when actually comparing

```html
<section class="grid md:grid-cols-2 gap-6 my-12">
  <div class="p-6 rounded-2xl bg-white border border-cream-edge shadow-soft">
    <div class="flex items-center justify-between mb-2">
      <h3 class="font-display text-2xl">Option A</h3>
      <span class="font-hand text-coral text-lg">recommended</span>
    </div>
    <p class="text-ink-soft text-sm leading-relaxed mb-3">One-line pitch.</p>
    <ul class="text-sm space-y-1.5">
      <li class="flex gap-2"><span class="text-coral">+</span>pro</li>
      <li class="flex gap-2"><span class="text-ink-mute">−</span>con</li>
    </ul>
  </div>
  <!-- repeat -->
</section>
```

### Diagram + caption

```html
<figure class="my-10">
  <pre class="mermaid">
flowchart LR
  A([request]) --> B[middleware] --> C[handler] --> D([response])
  </pre>
  <figcaption class="text-center font-hand text-lg text-ink-mute mt-2">
    every request walks this path
  </figcaption>
</figure>
```

### Hand-drawn divider

```html
<div class="my-12 flex items-center gap-3 text-ink-mute">
  <span class="font-hand text-3xl text-coral">~</span>
  <span class="h-px flex-1 bg-cream-edge"></span>
</div>
```

### Code block (dark, with copy button)

```html
<div class="my-6 relative" x-data="{ copied: false }">
  <button class="absolute top-2 right-2 text-xs px-2 py-1 rounded-full bg-white/10 text-cream hover:bg-white/20"
    @click="navigator.clipboard.writeText($refs.code.innerText); copied=true; setTimeout(()=>copied=false,1200)">
    <span x-text="copied ? 'copied' : 'copy'"></span>
  </button>
  <pre class="code"><code x-ref="code">const fiber = createWorkInProgress(current);</code></pre>
</div>
```

## Don'ts

- Don't ship without `open`-ing the file.
- Don't write multi-file HTML — one self-contained file.
- Don't pull in DaisyUI / Bootstrap / shadcn — the look is editorial, not component-library.
- Don't put everything in a grid of cards. Most content should be flowing prose.
- Don't use external images. Use inline SVG, Lucide icons, or rough-notation flourishes.
- Don't write markdown syntax inside HTML (`**bold**` won't render — use `<strong>` or `<em>`).
- Don't over-annotate. 2-4 rough-notation calls per page, max.
- Don't restate the file's content in chat. The file is the answer.
- Don't hard-code grays/colors outside the palette.

## See also

- `base.html` — the canonical starting skeleton. Copy this.
- `example.html` — a worked explainer demonstrating the full vibe.
