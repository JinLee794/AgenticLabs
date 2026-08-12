---
name: agentic-labs-design
description: 'Design language for Agentic Labs pages — the landing page and every lab HTML file. Use when creating, editing, restyling, or reviewing any HTML/CSS in this repo, adding a new lab or directory section, or when asked about colors, fonts, tokens, cards, spacing, dark mode, or visual consistency. Enforces the Microsoft palette, Segoe UI Variable reading stack, and the minimal single-file page structure.'
---

# Agentic Labs Design Language

Clean, concise, minimal. Optimized for reading and following instructions. Microsoft palette, Fluent typography, no dependencies.

## When to Use

- Creating a new lab page or a new numbered directory section
- Editing `index.html` or any `NN-Topic/*.html`
- Any question about colors, type, spacing, components, or dark mode in this repo

## Non-Negotiables

1. **Single file, zero dependencies.** Every page is one self-contained `.html` with inlined `<style>`. No CDNs, no web fonts, no build step, no JS frameworks. Pages must work opened directly from disk.
2. **Tokens only.** Never hardcode a hex value in a rule — reference a CSS custom property. Copy the token block from [tokens.css](./assets/tokens.css) verbatim into new pages.
3. **Both themes, reader's choice.** Every page ships light and dark, defaults to the system setting, and carries the [theme switch](#theme-switch) so the reader can override it. Never ship light-only and never ship system-only.
4. **Microsoft palette.** Accent is `--ms-blue`. The other three (`green`, `orange`, `yellow`) are for the four-square mark and rare semantic accents — not for decoration.
5. **Restraint over ornament.** No gradients, no glass/blur, no drop shadows on text, no emoji, no icon fonts. Depth comes from one hairline border plus one soft shadow.

## Typography

| Role | Stack | Size / Line height |
|---|---|---|
| Body, UI | `"Segoe UI Variable Text", "Segoe UI", -apple-system, BlinkMacSystemFont, system-ui, Roboto, "Helvetica Neue", Arial, sans-serif` | 16px / 1.6 |
| Headings | `"Segoe UI Variable Display"` first, same fallbacks | see scale |
| Code | `"Cascadia Code", Consolas, "Courier New", monospace` | 0.925em |

Scale: `h1` 34px/1.25 · `h2` 19px · `h3` 17px · lede 17px · body 15–16px · meta/tags 12–13px.
Headings are `600`, never bold-black, with `letter-spacing: -0.01em`. Body text is `400`.

Measure is capped: `max-width: 62ch` for ledes, `60ch` for card and step copy. Prose is left-aligned, never justified.

## Layout

- Content column `max-width: 820px`, centered, `padding: 72px 24px 96px` (mobile `48px 20px 72px`).
- Long labs may use a two-column shell instead: sticky `216px` step rail plus a `720px` reading column inside a `1120px` wrap, `64px` gap, collapsing to one column at `900px`.
- Vertical rhythm in multiples of 4: `6 · 10 · 12 · 14 · 20 · 24 · 48 · 56 · 72`. Steps and blocks are `56px` apart.
- Radii: `8px` cards/surfaces, `999px` pills. Borders are always `1px solid var(--border)`.
- Sections are separated by a section head with a `1px` rule — not by boxes inside boxes. Whitespace does the grouping.

## Components

**Brand mark** — 2×2 grid of 9px squares, 3px gap, order: orange, green, blue, yellow. `aria-hidden="true"`. Appears once, above the `h1`.

**Section head** — flex row, baseline aligned: zero-padded `--ms-blue` number (`01`, 13px, `600`, `letter-spacing: .08em`), `h2` title, right-aligned muted count (`n lab` / `n labs`).

**Card** — the only clickable surface. The entire card is a single `<a>`; never nest links inside it. Contains `h3` title, one-sentence `p` summary, then optional `.tag` pills. A 3px `--ms-blue` bar (`::before`, left edge) and a `→` arrow reveal on hover/focus.

**Tag** — 12px `600` pill, muted text, hairline border, no fill. Use for tools and format (`Obsidian`, `No code`), not for marketing.

**Accent surface** — checkpoints and callouts share one shape: `--surface` fill, hairline border, `3px` left accent, `border-radius: 0 8px 8px 0`. The accent carries the meaning — green for a checkpoint, orange/yellow for a caution. One per idea; never stack them.

**Console** — anything the reader copies and runs (prompts, commands) renders as a terminal, not as prose: the always-dark `--console-*` surface, `8px` radius, a mono header strip with the run context on the left and a pill `Copy` on the right, and a `13.5px` mono body opened by a blue `❯` and closed by a blinking block caret. Both glyphs are pseudo-elements so they stay out of the copied text; the caret stops under reduced motion. Never put explanation inside a console — it goes above it.

**Step rail** — sticky list of steps with a progress bar. Active item is `background: var(--surface)` plus `box-shadow: inset 2px 0 0 var(--ms-blue)`; completed items get a filled `--ms-green` dot with a `--bg` tick. Collapses to a wrapping row under `900px`.

**Footer** — hairline top rule, 14px muted, site name plus source link.

<a id="theme-switch"></a>

## Theme Switch

Every page carries the same switch, in the same place, wired the same way. Copy all four pieces verbatim from [lab-page.html](./assets/lab-page.html); do not invent a per-page variant.

**1. Boot script** — first thing in `<head>`, before the `<style>`, so the theme resolves before first paint and the page never flashes. Order of precedence is URL (`?theme=dark`, or `?ScoutTheme=` when a page is embedded in Scout), then the saved choice, then the system setting.

```html
<script>
(function(){var p=new URLSearchParams(location.search),q=p.get("theme")||p.get("ScoutTheme"),s=null;try{s=localStorage.getItem("al-theme")}catch(e){}document.documentElement.setAttribute("data-theme",q||s||(matchMedia("(prefers-color-scheme:dark)").matches?"dark":"light"))})();
</script>
```

**2. Two dark blocks.** Light tokens live on `:root`. The dark payload is written twice — `@media (prefers-color-scheme: dark) { :root:not([data-theme]) { … } }` for the no-choice, no-JS case, and `html[data-theme="dark"] { … }` for the explicit choice. The `:not([data-theme])` guard is what lets a reader on a dark OS pick light. Keep the two blocks byte-identical apart from the selector; when you add a token, add it to both.

**3. Markup** — first element in `<body>`, before the content wrapper.

```html
<div class="theme-switch" role="group" aria-label="Colour theme">
  <button type="button" class="ts-opt" data-set-theme="light" title="Light" aria-label="Light theme">&#9728;&#65038;</button>
  <button type="button" class="ts-opt" data-set-theme="dark" title="Dark" aria-label="Dark theme">&#9790;</button>
</div>
```

**4. Behaviour** — click writes `data-theme`, persists to `localStorage` under `al-theme` (one key across the whole site, so the choice follows the reader from the directory into a lab), and syncs `.active` plus `aria-pressed`. Every write is wrapped in `try/catch` — storage throws in private mode and on some `file://` origins, and the page must still work.

Shape: a fixed pill at `left: 18px; bottom: 18px` (`12px` under 680px), `z-index: 300`, `--surface` fill with a hairline border and `--shadow`. Two 32px round buttons; the active one is `--ms-blue` filled with `--bg` text. Glyphs are the text-presentation `☀︎` (`&#9728;&#65038;`) and `☾` (`&#9790;`) — never the emoji-presentation variants, which break the monochrome rule. Hide it in `@media print`.

## Interaction

- Transitions: `.15s ease` on `border-color`, `box-shadow`, `transform`, `color`, `opacity`. Nothing longer, nothing bouncy.
- Hover on a card: `translateY(-1px)`, stronger border, `--shadow-hover`, accent bar and arrow fade in.
- `:focus-visible` gets the same treatment plus an accent border. Never `outline: none` without a visible replacement.
- **Reading progress**: a `2px --ms-blue` line fixed at the top of long pages, driven by `scaleX` from scroll position inside `requestAnimationFrame`.
- **Reveal on scroll**: script adds `.reveal` then `.in` through an `IntersectionObserver` — `16px` rise, `.5s cubic-bezier(.22,.68,.3,1)`, unobserved after firing. The classes are added by script only, so content stays visible without JS.
- Respect `prefers-reduced-motion: reduce`: skip the reveal entirely and drop smooth scrolling.

## Accessibility

- Semantic landmarks: `header` / `main` / `footer`; one `h1` per page; no heading levels skipped.
- Body text meets 4.5:1 in both themes — `--text-muted` is the floor, never go lighter.
- Decorative glyphs (mark, arrows) are `aria-hidden`; links read meaningfully out of context.
- Hit targets at least 44px tall; tap-friendly at 360px width.

## Adding a Lab

1. Put the page at `NN-TopicName/Descriptive-Title.html` (two-digit prefix, PascalCase folder, `Title-Case-Hyphenated` file).
2. Start from [lab-page.html](./assets/lab-page.html) so tokens and shell match.
3. In `index.html`, add an `<a class="card">` to the matching section — title, one-sentence summary lifted from the page lede, up to three tags.
4. New directory? Add a `.section` with the next `--ms-blue` number and a `.section-count`.
5. Update `.section-count` when the lab count changes.
6. Verify: light and dark **through the switch as well as the system setting**, 360px and 1280px, keyboard tab order, link resolves relative to the repo root (Pages serves from `/AgenticLabs/`).

## Reference

- Tokens: [assets/tokens.css](./assets/tokens.css)
- Page shell: [assets/lab-page.html](./assets/lab-page.html)
- Live example: `index.html` at the repo root
