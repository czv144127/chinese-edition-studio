# Chinese Edition Studio 中文版编辑台

Turns an English finance newsletter into a **Simplified Chinese edition for Chinese-speaking investors in Canada**. It adapts the issue rather than translating it: Canadian terms get explained, the story is reordered around what the reader cares about, and every number is traced back to the source.

One paste gives five outputs:

| Output | What you get |
|---|---|
| 中文版 Edition | Headline, lede, 2–4 sections, a "对你意味着什么 (what this means for you in Canada)" box, a glossary box and disclaimers |
| 公众号 WeChat | Title, digest, cover text and an article body for the Official Account editor |
| 小红书 Xiaohongshu | Title (≤ 20 characters), cover text, carousel card text, body and hashtags |
| SEO & hreflang | Chinese page title, description, slug and keywords, plus the `hreflang` and `canonical` tags for an English/Chinese page pair |
| 核对 Checks | Number-to-source check, numbers missing from that list, advice-word scan and Claude's flags |

## Why

Most finance newsletters in Canada are English-only, and many Chinese-language finance posts come from people selling a product. Newcomers, students and families often know investing from China but not TFSA/RRSP rules, CRA tax slips or Canadian mortgages. This tool lets one editor produce a clear, consistent Chinese edition of an existing newsletter in under an hour, without letting AI invent numbers.

## How it works

```mermaid
flowchart LR
  A[English issue + reader focus + province] --> B[Claude call 1: Chinese edition as JSON]
  G[(Shared glossary, 40+ terms)] --> B
  B --> C[Claude call 2: WeChat, Xiaohongshu, SEO as JSON]
  B --> D[Checks run in the page]
  C --> D
  D --> E{Editor reviews and ticks 已人工审核}
  E --> F[Copy or download Markdown]
```

- **Two structured calls.** Claude returns JSON in a fixed shape, and the page validates every field before showing it.
- **Shared glossary.** Every Canadian term gets the same Chinese name and plain explanation each issue (`glossary.json`). New terms Claude explains can be added with one click.
- **Checks run in the page, not by the AI:**
  - Every number in the edition must come with the exact English sentence it came from. The page confirms the sentence is really in the source and the digits match. 万 conversions are flagged for a human.
  - Any number in any output that isn't on that list is flagged, in red if it doesn't appear in the source at all.
  - Advice words (买入, 抄底, 你应该, "guaranteed"…) are highlighted.
  - Character counts use grapheme clusters (`Intl.Segmenter`), so Chinese characters and emoji count the way readers see them.
- **Human review gate.** Anything copied or downloaded starts with 【草稿 Draft】 until the editor ticks *已人工审核 / I reviewed this*.
- **Copyright mode.** "Someone else's article" switches to summary plus commentary with credit, instead of full adaptation.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: one HTML file with vanilla JavaScript and CSS, no build step |
| `glossary.json` | Starter glossary: 40 Canadian finance terms (English, 简体中文, plain explanation). `check: true` marks Chinese renderings that vary between outlets |

## Running it

The app runs as a [claude.ai Artifact](https://claude.ai). It calls Claude through the Artifact runtime on the viewer's own Claude account, so there's no API key or server. It also stores the glossary and saved issues in the Artifact's database.

- **Live app:** https://claude.ai/artifact/VT76HNsEkiuMBSXaRAvnVX (needs a Claude account, and works for others only once it's shared).
- Opening `index.html` directly in a browser shows the interface, but the Claude features are switched off outside claude.ai.

## Limits

- It is a drafting tool. A fluent editor checks every issue before it is published.
- It is for general information only and never gives personal financial advice. Disclaimers are added automatically in Chinese and English.
- Platform limits (WeChat, Xiaohongshu) are approximate, and each platform counts characters its own way.

## Roadmap

- A separate Chinese list on beehiiv or Kit, with CASL-compliant sign-up
- Bilingual pages with hreflang checked in Google Search Console
- A Traditional Chinese variant (`zh-Hant-CA`)
- Export and import of the glossary from the page

## Credits

Idea and product direction: Vish (McGill Civil Engineering). Code written with Claude (Anthropic) as an AI coding assistant.

> 本项目仅供一般信息与教育参考，不构成任何财务、投资、税务或法律建议。
> For general information and education only. Not financial, investment, tax or legal advice.
