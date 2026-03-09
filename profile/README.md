<div align="center">
  
![Wave divider](https://readme-svg-wave-divider-generator.vercel.app/wave?type=sine&width=1200&height=200&amplitude=50&frequency=2&layers=3&color_top=000000&color_bottom=1b8adb&opacity=1&flip=true&gradient=false&mirror=true&animate=true&speed=6&text=ASSEMBLY+TELEGRAM+BOTS&text_bottom=Digital+Automation+Infrastructure+for+the+Telegram+Ecosystem&text_color=ffffff&text_bottom_color=cfcfcf&text_size=80&text_bottom_size=31&text_style=bold&text_stroke_color=0d1117&text_stroke_width=10&text_scale_x=100&text_scale_y=100&text_x=50&text_y=45&text_gap=80&text_align=middle)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Google Apps Script](https://img.shields.io/badge/Google_Apps_Script-4285F4?style=flat-square&logo=google&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram_Bot_API-2AABEE?style=flat-square&logo=telegram&logoColor=white)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:2AABEE,100:229ED9&height=2&section=header" width="100%"/>

</div>

<br/>

## Overview

**Assembly Telegram Bots** is a focused engineering organization building automated solutions for the Telegram platform. Our work spans serverless bot infrastructure, AI-powered code analysis pipelines, and GitHub Actions workflows — all designed around practical utility and minimal operational overhead.

The organization maintains two primary product lines: production-ready Telegram bots built on both Python and Google Apps Script runtimes, and a suite of LLM-integrated GitHub Actions for automated code review and issue generation.

---

## Architecture

The codebase is organized around two distinct runtime paradigms:

**`actions_*` repositories** — Python-based bots deployed and triggered via GitHub Actions. Suited for scheduled tasks, event-driven automation, and workloads requiring full Python library access.

**`GAP_*` repositories** — Google Apps Script bots. Truly serverless, zero-infrastructure deployments ideal for lightweight automation, scheduled broadcasts, and Google Workspace integration.

---

## Repositories

### Telegram Bots

| Repository | Description | Runtime |
|---|---|---|
| [GAP\_AIpromt-telegram-bots](https://github.com/Assembly-telegram-bots/GAP_AIpromt-telegram-bots) | Lightweight Telegram bots powered by Google Apps Script and Gemini AI — daily content broadcasting, workgroup notifications, and scheduled automation | Apps Script |
| [GAP\_Facotrio-Update-bot](https://github.com/Assembly-telegram-bots/GAP_Facotrio-Update-bot) | Factorio release tracker with Telegram notifications, Apps Script implementation | Apps Script |
| [actions\_Facotrio-Update-bot](https://github.com/Assembly-telegram-bots/actions_Facotrio-Update-bot) | Python equivalent of the Factorio update tracker, GitHub Actions powered | Python |
| [actions\_Factorio-Blueprint2-bot](https://github.com/Assembly-telegram-bots/actions_Factorio-Blueprint2-bot) | Blueprint processing and distribution bot for Factorio communities | Python |
| [actions\_bot-catcher](https://github.com/Assembly-telegram-bots/actions_bot-catcher) | Event capture and processing pipeline for Telegram bot interactions | Python |
| [GAP\_checkAppAdsContent](https://github.com/Assembly-telegram-bots/GAP_checkAppAdsContent) | Automated verification of ads.txt and sellers.json compliance across app inventories | Apps Script |

---

### AI-Powered GitHub Actions

Automated GitHub Actions that use large language models to perform code review, security auditing, and issue generation directly from commits and pull requests. Each variant targets a different LLM provider, allowing teams to integrate with their existing AI infrastructure.

| Repository | Model | License |
|---|---|---|
| [Issues-github-actions-GPT-4o](https://github.com/Assembly-telegram-bots/Issues-github-actions-GPT-4o) | OpenAI GPT-4o | AGPL-3.0 |
| [Issues-github-actions-gemeniAI](https://github.com/Assembly-telegram-bots/Issues-github-actions-gemeniAI) | Google Gemini | AGPL-3.0 |
| [Issues-github-actions-Llama](https://github.com/Assembly-telegram-bots/Issues-github-actions-Llama) | Meta Llama | AGPL-3.0 |

All three share the same interface: on push or pull request, the action analyzes the diff, generates a structured review, and opens a GitHub Issue with findings — security flags, code quality notes, and improvement suggestions included.

---

## Getting Started

### Python Bots (`actions_*`)

```bash
git clone https://github.com/Assembly-telegram-bots/<repo>.git
cd <repo>

pip install -r requirements.txt

cp .env.example .env
# Set TELEGRAM_BOT_TOKEN and any required API keys

python bot.py
```

### Google Apps Script Bots (`GAP_*`)

Copy the source into a new project at [script.google.com](https://script.google.com), configure your `ScriptProperties` with the required tokens, and set up a time-based trigger for scheduled execution. No server required.

### AI GitHub Actions

Add the workflow file to `.github/workflows/` in your repository and configure the following secrets in your repository settings:

```
OPENAI_API_KEY       # for GPT-4o variant
GEMINI_API_KEY       # for Gemini variant
LLAMA_API_KEY        # for Llama variant
GITHUB_TOKEN         # standard Actions token
```

---

## Contributing

Pull requests are welcome. For significant changes, open an issue first to discuss the proposed direction.

```
1. Fork the repository
2. Create a feature branch  —  git checkout -b feature/your-feature
3. Commit your changes      —  git commit -m 'feat: description'
4. Push the branch          —  git push origin feature/your-feature
5. Open a Pull Request
```

Please follow the existing code style and include relevant documentation updates with your changes.

---

<div align="center">

![Wave divider](https://readme-svg-wave-divider-generator.vercel.app/wave?type=sine&width=1200&height=70&amplitude=20&frequency=2&layers=3&color_top=000000&color_bottom=1b8adb&opacity=1&flip=false&gradient=false&mirror=true&animate=true&speed=6&text=&text_bottom=&text_color=ffffff&text_bottom_color=ff7070&text_size=102&text_bottom_size=31&text_style=bold&text_stroke_color=0d1117&text_stroke_width=10&text_scale_x=100&text_scale_y=100&text_x=50&text_y=45&text_gap=50&text_align=middle)
<br/>
[![Follow](https://img.shields.io/github/followers/Assembly-telegram-bots?label=Follow%20Organization&style=flat-square)](https://github.com/Assembly-telegram-bots)

</div>
