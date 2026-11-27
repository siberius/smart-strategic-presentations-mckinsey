# Smart Prompt: Strategické interaktivní prezentace (McKinsey standard)

> Online článek a kontext na Vibemaker: [Prezentace ve standardu McKinsey](https://vibemaker.cz/clanek/strategicke-prezentace-mckinsey/)

<p align="center">
  <a href="https://vibemaker.cz/clanek/strategicke-prezentace-mckinsey/">
    <img src="docs/nahled.gif" alt="Prezentace ve standardu McKinsey">
  </a>
</p>

[English](README.md)

Prompt pro manažerské a analytické prezentace, který převádí surová data a reporty do jediného offline HTML souboru s principem pyramidy, KPI kartami, inline SVG grafy a poznámkami přednášejícího.

## Spuštění

1. Otevřete soubor [cs/smart-prompt-strategicke-interaktivni-prezentace-mckinsey.md](cs/smart-prompt-strategicke-interaktivni-prezentace-mckinsey.md) (nebo anglickou verzi [en/smart-strategic-presentations-mckinsey.md](en/smart-strategic-presentations-mckinsey.md)).
2. Zkopírujte celý obsah souboru a vložte jej jako systémový prompt nebo první zprávu do svého AI asistenta (ChatGPT, Claude, Gemini či jiného kompatibilního nástroje).
3. Odpovězte na vstupní diagnostické otázky z Fáze 1. Stop-pojistka ve Fázi 6 nejprve položí 6 diagnostických otázek (sdělení, cíl, publikum, barevné téma, počet slidů, autor a licence).

## Funkce

- Vynucuje princip pyramidy (Minto Pyramid): každý slide má akční titulek vyjadřující konkrétní závěr místo obecného nadpisu.
- Rozvržení Zero-Scroll Viewport (`100vh`) na desktopu s Bento kartami, KPI metrikami, inline SVG/CSS grafy a srovnávacími maticemi.
- Tři předdefinovaná vizuální témata: Corporate Classic (`#0a192f`), Dark Executive Mode (`#0f172a`) a Swiss Minimalist.
- Plné ovládání klávesnicí (`ArrowLeft`/`ArrowRight`, `Space`, `Home`, `End`, `F` celá obrazovka, `N` poznámky), modál Agendy, dotyková gesta a tisk do PDF (`@media print`).
- Nulové externí CDN a runtime závislosti; běží offline přes `file://`.

## Co projekt není

Tento repozitář je specifikace promptu, nikoli exportér do PowerPointu ani grafová knihovna. Vygenerování HTML prezentace vyžaduje jazykový model schopný vypsat kompletní HTML soubor.

## Jazyky

Anglická verze `en/smart-strategic-presentations-mckinsey.md` i česká verze `cs/smart-prompt-strategicke-interaktivni-prezentace-mckinsey.md` sdílejí stejný 6fázový postup i specifikaci tisku a navigace.

## Data a soukromí

Pouze statické Markdown soubory. Vygenerované HTML prezentace běží offline bez externích síťových požadavků.

## Soubory

| Soubor | Účel |
|---|---|
| [cs/smart-prompt-strategicke-interaktivni-prezentace-mckinsey.md](cs/smart-prompt-strategicke-interaktivni-prezentace-mckinsey.md) | Česká varianta promptu |
| [en/smart-strategic-presentations-mckinsey.md](en/smart-strategic-presentations-mckinsey.md) | Anglická varianta promptu |
| [README.md](README.md) | Anglická dokumentace |
| [README.cs.md](README.cs.md) | Česká dokumentace |
| [CHANGELOG.md](CHANGELOG.md) | Historie verzí |
| [LICENSE](LICENSE) | Veřejné uvolnění CC0 1.0 Universal |

## Licence a autor

Texty promptů i dokumentace jsou uvolněny jako volné dílo pod licencí [CC0 1.0 Universal](LICENSE). Uvedení autora má informační charakter.

### Autor

**Luděk Sušický** — biolog, středoškolský a vysokoškolský učitel informatických předmětů

- E-mail: [ludek.susicky@gmail.com](mailto:ludek.susicky@gmail.com)
- X: [@ludeksusicky](https://x.com/ludeksusicky)
- LinkedIn: [Luděk Sušický](https://www.linkedin.com/in/ludek-susicky/)
- GitHub: [@siberius](https://github.com/siberius) — další vzdělávací projekty a otevřené aplikace

[Repozitář na GitHubu](https://github.com/siberius/smart-strategic-presentations-mckinsey)
