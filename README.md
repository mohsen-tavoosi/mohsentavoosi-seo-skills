# Mohsen Tavoosi SEO Skills

Free AI skills for SEO, GEO and AEO work, written by [Mohsen Tavoosi](https://mohsentavoosi.com). They follow the open Agent Skills format (a folder with a `SKILL.md` file), so they work in Claude, ChatGPT, Gemini, Grok, Codex, Cursor and Antigravity.

[راهنمای فارسی](README.fa.md)

## Skills in this repository

| Skill | What it does |
|---|---|
| [SEO Project Onboarding](skills/mohsentavoosi-onboarding/) | Gets your AI fully up to speed on your SEO project before any work starts, and builds the project files |

More free skills will be added here.

## SEO Project Onboarding

An AI only gives good SEO output when it gets good input. Without your project's own data it guesses. This skill makes the AI ask for that data first, one question at a time, in 9 stages:

1. Business and goal
2. Site and pages
3. Search data (Search Console, keyword tool)
4. What has been done so far, and what failed
5. Off-page and backlinks
6. Constraints and organisation
7. Resources and budget
8. Competitors and customers
9. Project files and next steps

Where you have no data, you just say "I don't have it". The skill records that and moves on. It never invents a number.

**Language:** the skill file is written in English so that every AI reads it the same way. It talks to you in the language you write in.

### Download

- [Download the skill (zip)](https://github.com/mohsen-tavoosi/mohsentavoosi-seo-skills/raw/main/downloads/mohsentavoosi-onboarding.zip): for the Skills section of your AI
- [Download the plain text version](https://github.com/mohsen-tavoosi/mohsentavoosi-seo-skills/raw/main/downloads/mohsentavoosi-onboarding-paste.txt): for an AI that has no Skills section

### What you get

A set of project files your AI reads at the start of every job, so you never have to explain the project again:

| File | What it holds |
|---|---|
| `project-data.md` | Project profile: site, revenue path, market, constraints, budget, your own rules |
| `project-status.md` | What was done, what was decided, next steps |
| `work-log.md` | Every change with its date, and what failed and why |
| `pages.csv` | The site's pages |
| `keywords.csv` | Keywords with monthly search volume and where the number came from |
| `backlinks.csv` | Backlinks and sponsored posts |
| `internal-links.csv` | Which single page each phrase links to |
| `content-plan.csv` | The content plan |

Empty templates of all eight files are inside the skill folder (`mohsentavoosi-templates`). The skill also asks where you keep your files (a project space in your AI, a folder in your code project, or Google Drive and Google Sheets) and works with that.

### Privacy

Everything you tell the skill stays inside your own AI account. The skill sends nothing to Mohsen Tavoosi or anywhere else. Keep your filled-in project files private.

### Install

Menus in these apps change often. If a name differs, look for "Skills".

| AI | How to add the skill | How to call it |
|---|---|---|
| Claude | Settings, Plugins, Skills tab, then upload the zip | Just ask in a new chat |
| ChatGPT | Plugins, Skills tab, Add, Upload from your computer (only if your account has Skills) | Type `@` and pick the skill |
| Gemini | Customize, Skills tab, Create, Upload. Gemini takes the `SKILL.md` file itself, not the zip. The skill then creates the project files on its own | Type `@` and pick the skill |
| Grok | The `+` button, Skills, Manage skills, New Skill, Upload skill file (zip works) | The `+` button, Skills, pick the skill |
| Codex | Put the skill folder in `~/.agents/skills/` and restart Codex | `$mohsentavoosi-onboarding` or `/skills` |
| Cursor | Put the skill folder in `~/.cursor/skills/` or `<project>/.cursor/skills/` | Type `/` in Agent chat and pick the skill |
| Antigravity | Put the skill folder in `<workspace>/.agents/skills/` | Just ask the agent |

Then say:

```
Start onboarding my SEO project
```

**No Skills section in your AI?** Attach the plain text version to a new chat and write:

```
Follow this file and start right now.
```

### Step-by-step guide with screenshots

[English](https://mohsentavoosi.com/en/p-en/onboarding-en/) · [العربية](https://mohsentavoosi.com/ar/p-ar/onboarding-ar/) · [Deutsch](https://mohsentavoosi.com/de/p-de/onboarding-de/) · [Español](https://mohsentavoosi.com/es/p-es/onboarding-es/) · [Français](https://mohsentavoosi.com/fr/p-fr/onboarding-fr/) · [Italiano](https://mohsentavoosi.com/it/p-it/onboarding-it/) · [日本語](https://mohsentavoosi.com/ja/p-ja/onboarding-ja/) · [Nederlands](https://mohsentavoosi.com/nl/p-nl/onboarding-nl/) · [Polski](https://mohsentavoosi.com/pl/p-pl/onboarding-pl/) · [Português](https://mohsentavoosi.com/pt/p-pt/onboarding-pt/) · [Русский](https://mohsentavoosi.com/ru/p-ru/onboarding-ru/) · [Türkçe](https://mohsentavoosi.com/tr/p-tr/onboarding-tr/) · [Tiếng Việt](https://mohsentavoosi.com/vi/p-vi/onboarding-vi/) · [简体中文](https://mohsentavoosi.com/zh/p-zh/onboarding-zh/) · [فارسی](https://mohsentavoosi.com/p/onboarding/)

## About the author

Mohsen Tavoosi (Persian: محسن طاوسی, also written محسن طاووسی) has worked in SEO since 2012, both hands-on and as a teacher, on Persian-language and international projects. He is the author of the course "International + Persian SEO/GEO/AEO with AI" and of the Mohsen Tavoosi MCP, which makes all of his SEO skills (keyword research, page planning, page pruning, content, SEO titles, disavow, sponsored posts) available inside your own AI.

- Website: https://mohsentavoosi.com/en/
- MCP: https://mohsentavoosi.com/en/p-en/skills-en/ (what it does), https://ai.mohsentavoosi.com (sign-in)
- Course: https://mohsentavoosi.com/en/course-en/seo-geo-aeo-international-with-ai/ (the new update of his Comprehensive SEO Course)
- Telegram: https://t.me/mohsentavoosiseo
- Instagram: https://instagram.com/mohsentavoosi.seo
- YouTube: https://youtube.com/c/mohsentavoosi
- LinkedIn: https://linkedin.com/in/mohsentavoosi
- GitHub: https://github.com/mohsen-tavoosi
- WordPress.org: https://profiles.wordpress.org/mohsentavoosiseo/ (author of the free plugin [MT Smart Link Automation](https://wordpress.org/plugins/mt-smart-link-automation/), automatic internal links)
- Stack Overflow: https://stackoverflow.com/users/1356728/mohsen-tavoosi
- Webmasters Stack Exchange, 2016: [How to split a ranked page or category?](https://webmasters.stackexchange.com/questions/93693/how-to-split-a-ranked-page-or-category)

## Licence

Copyright © Mohsen Tavoosi. Published under [CC BY-NC-ND 4.0](LICENSE).

- **You may** use these skills on your own website or project, and share the original files free of charge.
- **You must** keep the name "Mohsen Tavoosi" and a link to this repository.
- **You may not** use them commercially: no selling, no including them in a paid product, course or service.
- **You may not** publish changed, translated or renamed versions. Changing a skill for your own private use is fine.

This repository is the original source. Versions are listed in the [changelog](CHANGELOG.md).
