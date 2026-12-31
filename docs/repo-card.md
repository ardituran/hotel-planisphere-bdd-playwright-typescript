# Repo notes

Repo overview, FAQ, and docs index kept out of [README.md](../README.md).

## Repo card

- **What is this?** A Playwright + TypeScript test suite for the Hotel Planisphere demo booking site, written in Gherkin with `playwright-bdd`.
- **What is it for?** A learning project and portfolio piece. It shows BDD scenarios, page objects, test data with Faker, and an Allure report from CI.
- **How does it run?** `npm install`, `npx playwright install`, copy `.env.template` to `.env` and fill it, then run `npm test`.
- **What do I need?** Node.js 18 or newer, npm, Git, and two preset accounts from the demo site (one Premium, one Normal).
- **What are the limits?** Chromium only. Some methods use `any`, the base URL is hardcoded in places, and negative cases are still few.

### Frequently asked questions

**Why does `npx playwright test` find nothing to run?** The scenarios are Gherkin files in `features/`. `npm test` runs `bddgen` first to turn them into real tests. Always start with `npm test`.

**Where do the login values come from?** From `.env`, which is not in git. Copy `.env.template` to `.env` and fill the four `PRESET_*` values from the "Preset users" table at the bottom of the demo site.

**Can I use an AI assistant on this repo?** Yes. Read [maintain-with-ai.md](maintain-with-ai.md) first. It lists ready-to-paste prompts and the files an AI must not touch.

## My notes and test cases

- [Setup guide](setup.md) - setup from zero, in Indonesian, step by step, with the errors that show up most often.
- [Install guide](install.md) - the short English version of the setup steps.
- [How it works](how-it-works.md) - what is tested, how one run flows, and how to read a red run, in simple English.
- [Cara kerja repo](how-it-works-id.md) - cara pasang dan cara kerja repo dalam bahasa Indonesia casual.
- [Maintain with AI](maintain-with-ai.md) - how to change this repo with an AI assistant, with prompts and rules.
- [Learning notes](learning-notes.md) - what I learned, my mistakes, and my study plan. I wrote this in Indonesian because it is my personal notebook.
- [Manual test cases](manual-test-cases.md) - my manual test cases and where each one is automated.
- [Git rules](git-rules.md) - branch naming, commit message style, and what I run before a pull request.
- [Planning roadmap](../planning/roadmap.md) - what is done and what I plan to do next in this repo.
