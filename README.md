# Smart Prompt: Strategic Interactive Presentations (McKinsey Standard)

> Article and context on Vibemaker: [Strategic Presentations (McKinsey Standard)](https://vibemaker.cz/clanek/strategicke-prezentace-mckinsey/)

<p align="center">
  <a href="https://vibemaker.cz/clanek/strategicke-prezentace-mckinsey/">
    <img src="docs/nahled.gif" alt="Strategic Presentations (McKinsey Standard)">
  </a>
</p>

[Česky](README.cs.md)

An executive presentation prompt that turns raw reports and data into a single offline HTML deck structured around the Minto Pyramid Principle, KPI cards, inline SVG charts and presenter notes.

## Run

1. Open [en/smart-strategic-presentations-mckinsey.md](en/smart-strategic-presentations-mckinsey.md) (or the Czech edition [cs/smart-prompt-strategicke-interaktivni-prezentace-mckinsey.md](cs/smart-prompt-strategicke-interaktivni-prezentace-mckinsey.md)).
2. Copy the entire Markdown content and paste it as a system prompt or first message in your AI assistant (ChatGPT, Claude, Gemini or a compatible workflow).
3. Answer the Phase 1 entry diagnostic questions supplied by the assistant. Phase 6 stop-guard asks 6 diagnostic questions (message, objective, audience, theme, slide count, presenter/license) before generating HTML.

## Features

- Enforces the Minto Pyramid Principle: every slide uses an Action Title stating a concrete conclusion rather than a generic label.
- Zero-Scroll Viewport (`100vh`) desktop layout with Bento cards, KPI metrics, inline SVG/CSS charts and comparison matrices.
- Three built-in visual themes: Corporate Classic (`#0a192f`), Dark Executive Mode (`#0f172a`) and Swiss Minimalist.
- Full keyboard navigation (`ArrowLeft`/`ArrowRight`, `Space`, `Home`, `End`, `F` fullscreen, `N` notes), Agenda modal, touch swipe and `@media print` PDF layout.
- Zero external CDNs or runtime dependencies; runs offline via `file://`.

## What it is not

This repository is a prompt specification, not a PowerPoint exporter or chart library. Generating the HTML deck requires an LLM capable of producing complete single-file HTML.

## Languages

Both `en/smart-strategic-presentations-mckinsey.md` and `cs/smart-prompt-strategicke-interaktivni-prezentace-mckinsey.md` share the same 6-phase workflow and print/navigation spec.

## Data and privacy

Static Markdown files only. Generated HTML decks run offline with no external network requests.

## Files

| File | Purpose |
|---|---|
| [en/smart-strategic-presentations-mckinsey.md](en/smart-strategic-presentations-mckinsey.md) | English prompt edition |
| [cs/smart-prompt-strategicke-interaktivni-prezentace-mckinsey.md](cs/smart-prompt-strategicke-interaktivni-prezentace-mckinsey.md) | Czech prompt edition |
| [README.md](README.md) | English documentation |
| [README.cs.md](README.cs.md) | Czech documentation |
| [CHANGELOG.md](CHANGELOG.md) | Release history |
| [LICENSE](LICENSE) | CC0 1.0 Universal dedication |

## License and author

Dedicated to the public domain under [CC0 1.0 Universal](LICENSE). Author credit is informational.

### Author

**Luděk Sušický** — biologist, secondary-school and university teacher of computing subjects

- E-mail: [ludek.susicky@gmail.com](mailto:ludek.susicky@gmail.com)
- X: [@ludeksusicky](https://x.com/ludeksusicky)
- LinkedIn: [Luděk Sušický](https://www.linkedin.com/in/ludek-susicky/)
- GitHub: [@siberius](https://github.com/siberius) — more educational projects and open-source applications

[GitHub repository](https://github.com/siberius/smart-strategic-presentations-mckinsey)
