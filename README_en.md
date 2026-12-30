<p align="center">
  <img src="assets/banner-en.jpg" alt="Persian Translation Polisher" width="100%" />
</p>

# Persian Translation Polisher (پالایشگر ترجمه و نگارش فارسی)

<p align="center">
  <a href="README.md"><b>فارسی</b></a> •
  <a href="README_en.md"><b>English</b></a>
</p>

A modular, agent-ready AI skill — a unified synthesis of trusted Persian skills, not another standalone tool — that runs an automated quality and refinement pipeline on Persian (Farsi) text. It transforms mechanical, machine-translated, or AI-generated Persian into authentic, fluent, orthographically clean, and technically precise Persian.

---

## 🌟 Upstream Credits & Foundations

This skill incorporates the rules, dictionaries, and research of five essential open-source Persian projects using their official repository naming and descriptions:

1. **[Salsi (سالسی)](https://github.com/pooooooriya/salsi)** by Pooriya ([@pooooooriya](https://github.com/pooooooriya)):
   - Loanword scanner and stylistic enhancer for Persian prose based on the Pasban dictionary (over 20,071 words).
   - Features intelligent protection layers that preserve technical terms, code, proper nouns, URLs, and quotations.
   - Governed by the fundamental principle: *Clarity over purity* (وضوح بر خلوص زبانی اولویت دارد).
2. **[Lahne-Man (لحن من)](https://github.com/RezaEsmailGol/lahne-man)** by Reza EsmailGol ([@RezaEsmailGol](https://github.com/RezaEsmailGol)):
   - Preserves the writer's authentic voice and textual identity (humor, hesitation, directness, colloquialisms, technical terms) with minimal effective edits.
   - Eliminates robotic cadences, low-information empty openers («در دنیای پرشتاب امروز...», «حقیقت این است که...»), artificial triads, and inflated hype, without fabricating fresh facts, statistics, or sources.
   - Includes a non-destructive check mode ("فقط بررسی، بدون بازنویسی").
3. **[persian-writing (نگارش فارسی حرفه‌ای برای هوش مصنوعی)](https://github.com/ali2000hos/persian-writing)** by Ali Hosseini ([@ali2000hos](https://github.com/ali2000hos)):
   - Professional Persian writing and RTL document engineering skill for AI agents.
   - Treats stiff bookish machine prose, RTL layout failures, standard Persian characters (`ی/ک` instead of `ي/ك`), Persian digits, proper Zero-Width Non-Joiner (ZWNJ / نیم‌فاصله), Persian quotation marks (« »), He-Kasreh errors, and eradicates pseudo-administrative verbs like «می‌باشد».
4. **[Awesome Persian AI Rules & BiDi Standards](https://github.com/amir-hdri/awesome-persian-ai-rules)** by Amir Heydari ([@amir-hdri](https://github.com/amir-hdri)):
   - Universal standards, typography, RTL layouts, and definitive BiDi bug resolution for all AI coding assistants and agents.
   - Eliminates character/punctuation flipping with invisible Unicode directional marks (`RLM`/`LRM`) and CSS logical properties (Start/End).
5. **[negaresh (نگارش)](https://github.com/Aricept094/negaresh)** by [@Aricept094](https://github.com/Aricept094) (MIT License):
   - Agent skill and MCP server for Iranian standard Persian covering grammar, usage, and orthography rules, copyedit and naturalize workflows, and deterministic checks (Arabic vs. Persian letters, half-spaces, digits, punctuation, machine-Persian sentence shapes, and listed calques).
   - Integrated strictly as a complementary reference and optional validation layer alongside Salsi, Lahne-Man, and `persian-writing` (all upstream rules and code belong to `negaresh`). **negaresh is optional; polisher works without it.**

---

## 🚀 Installation & Integration

### 1. Claude Code
To make this skill available across your Claude Code workflows:
- **Project-level:** Place the folder into your project under `.agents/skills/persian-translation-polisher/` or `.claude/skills/persian-translation-polisher/`.
- **Global-level:** Copy this folder to `~/.claude/skills/persian-translation-polisher/`.
- Claude Code will automatically discover `SKILL.md` when you ask to translate, polish, or generate Persian content.

### 2. OpenAI Codex CLI & Gemini CLI
- **As a skill:** Place this folder under `.agents/skills/persian-translation-polisher/` in your project so the CLI automatically discovers `SKILL.md`.
- **As project instructions:** Paste the prompt block from [`PROMPT.md`](./PROMPT.md) into `AGENTS.md` (for Codex CLI) or `GEMINI.md` (for Gemini CLI).

### 3. GitHub Copilot
- Add the prompt block from [`PROMPT.md`](./PROMPT.md) to `.github/copilot-instructions.md` at the root of your repository.

### 4. Google Antigravity / OpenMontage
- This skill is located in `.agents/skills/persian-translation-polisher/`.
- The agent automatically loads `SKILL.md` whenever Persian translation, localization, or copy review is requested.

### 5. Windsurf / Roo Code / Cline
- For Windsurf: Add the contents of [`PROMPT.md`](./PROMPT.md) to your `.windsurfrules`.
- For Roo Code / Cline: Add as a Custom Instruction in the extension settings or in `.clinerules`.

### 6. ChatGPT (Custom Instructions / GPTs) & Claude Projects
- Copy the text inside the code fence in [`PROMPT.md`](./PROMPT.md) and paste it into:
  - **ChatGPT:** "How would you like ChatGPT to respond?"
  - **Claude:** "Project Instructions" or System Prompt.

---

## ⚙️ The 5-Stage Pipeline

When triggered, the assistant applies these stages sequentially:

| Stage | Name | Key Actions | Upstream Influence |
| :---: | :--- | :--- | :--- |
| **1** | **Base Translation & Register** | Select target register (UI Microcopy, Marketing, Technical Docs, Colloquial, SEO), avoid word-for-word translation, place verbs naturally. | — |
| **2** | **Salsi Loanword Handling** | Replace everyday foreign borrowings (آیتم ➔ مورد, آپدیت ➔ به‌روزرسانی, کنسل ➔ لغو). Retain technical terms of art (`API`, `Token`, `Git`). | [Salsi](https://github.com/pooooooriya/salsi) |
| **3** | **Lahne-Man De-Machining** | Eradicate AI openers («در دنیای پرشتاب امروز»), break artificial triads, cut hollow hype (انقلابی, شگفت‌انگیز), eliminate passive voice. | [Lahne Man](https://github.com/RezaEsmailGol/lahne-man) |
| **4** | **Orthography, BiDi & i18n** | Enforce Persian `ی`/`ک`, strict ZWNJ (نیم‌فاصله), fix He-Kasreh, BiDi punctuation order (`RLM`/`LRM`), Persian pluralization (`۵ کاربر`), banish «می‌باشد». | [persian-writing](https://github.com/ali2000hos/persian-writing), [awesome-persian-ai-rules](https://github.com/amir-hdri/awesome-persian-ai-rules) |
| **5** | **Final Pass & Output** | *(Optional, after Stage 4)* If the `negaresh` skill, CLI, or MCP is available in the environment, run deterministic checks / validate edits; otherwise apply the same judgment criteria from documentation alone. Then verify consistency, preserve code/markdown/links, and output polished text + 3–8 bullet point changelog (or diagnostic report in check mode). | [Lahne Man](https://github.com/RezaEsmailGol/lahne-man), [negaresh](https://github.com/Aricept094/negaresh) |

---

## 📂 Package Contents

```
persian-translation-polisher/
├── SKILL.md                          # Full agent skill specification with triggers & pipeline
├── PROMPT.md                         # Portable system prompt adapter for any LLM
├── README.md                         # Default Persian project documentation
├── README_en.md                      # English project documentation
├── LICENSE                           # Open source MIT license
└── references/
    ├── loanword-dictionary.md        # Curated Salsi dictionary of common loanwords & protected terms
    ├── lahne-man-patterns.md         # Anti-machine patterns & AI cliché removal guidelines
    ├── orthography-cheat-sheet.md    # ZWNJ rules, Unicode normalization, punctuation & anti-bureaucracy
    ├── bidi-rtl-engineering.md       # BiDi text stability, LRM/RLM markers & RTL web UI rules
    ├── register-modes.md             # Microcopy, Conversational, SEO & Technical register guides
    ├── i18n-pluralization.md         # Persian counting rules, i18n variables & Conventional Commits
    └── negaresh-validation.md        # Complementary negaresh role, deterministic checks & upstream links
```

---

## 🧪 Example Before & After

### Input (Typical Raw AI Translation)
> در دنیای پرشتاب امروز، لازم به ذکر است که شما می‌توانید آیتم‌های مختلف را با کلیک بر روی دکمه سیو ذخیره نمایید. این ابزار انقلابی، سریع، امن و شگفت‌انگیز دارای کاربرد زیادی در پروسه کاری شما می‌باشد و پسورد شما به صورت اتوماتیک کانفیگ می‌گردد.

### Output (Polished via Skill Pipeline)
> شما می‌توانید گزینه‌های مورد نظر خود را با زدن روی «ذخیره» ثبت کنید. این ابزار به مدیریت آسان‌تر کارهایتان کمک می‌کند و رمز عبور شما نیز خودکار تنظیم می‌شود.

### Changelog Generated
- **اصلاح اصطلاحات (سالسی):** جایگزینی «آیتم‌ها» با «گزینه‌ها»، «سیو» با «ذخیره»، «پروسه» با «کارها»، «اتوماتیک» با «خودکار»، و «کانفیگ می‌گردد» با «تنظیم می‌شود».
- **حذف ردپای هوش مصنوعی (لحن من):** حذف مقدمه کلیشه‌ای «در دنیای پرشتاب امروز»، عبارت زاید «لازم به ذکر است که»، و صفت‌های اغراق‌آمیز «انقلابی و شگفت‌انگیز».
- **ساده‌نویسی و دستور خط (persian-writing):** حذف فعل‌های اداری «می‌باشد» و «نمایید»، اصلاح نیم‌فاصله در «کارهایتان»، و استفاده از گیومه فارسی («ذخیره»).
- **اصلاح ساختار فعل:** تبدیل جملات مجهول و سنگین به جملات معلوم، فشرده و طبیعی.

---

## 🛡️ Non-Negotiable Constraints
- **Never break technical assets:** Inline code, code blocks, URLs, markdown links, and HTML anchors remain intact.
- **Never fabricate information:** Do not invent facts, metrics, or sources not present in the original input.
- **Minimal surgical edits:** Do not rewrite well-crafted sentences for the sake of rewriting.
