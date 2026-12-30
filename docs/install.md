# Install and first run (English, simple)

This page is the short English version of [setup.md](setup.md). The Indonesian page explains every step in more detail, including Windows and Mac.

## What you need

- Node.js 18 or newer. Check with `node -v`.
- npm, which comes with Node.js. Check with `npm -v`.
- Git. Check with `git --version`.
- Two test accounts from the demo site: one Premium account and one Normal account. The demo site lists them at the bottom of the page, in the "Preset users" table.

## Steps

```bash
git clone https://github.com/ardituran/hotel-planisphere-bdd-playwright-typescript.git
cd hotel-planisphere-bdd-playwright-typescript
npm install
npx playwright install
cp .env.template .env      # Windows: copy .env.template .env
```

Then open `.env` and fill in the four values:

```
PRESET_PREMIUM_EMAIL=...
PRESET_PREMIUM_PASSWORD=...
PRESET_NORMAL_EMAIL=...
PRESET_NORMAL_PASSWORD=...
```

Run the suite:

```bash
npm test
```

The run must end green. `npm test` runs `bddgen` first, then Playwright.

## Why `npm test` and not `npx playwright test`

The tests are written in Gherkin inside `features/`. The code that runs each step lives in `steps/`. `bddgen` turns the two into real test files, so `npx playwright test` alone finds nothing to run. Always start with `npm test`, or `npm run test:headed`, or `npm run test:ui`.

## Other commands

| Command | What it does |
| --- | --- |
| `npm run test:headed` | Same run, with the browser window visible |
| `npm run test:ui` | Open Playwright UI mode |
| `npm run test:focus` | Run the scenarios tagged `@focus` only |
| `npm run report` | Build and open the Allure report |
| `npm run lint` | Check `pages/`, `steps/`, and `utils/` with ESLint |
| `npm run format` | Format code and feature files with Prettier |

## Common problems

- **No tests found**: you ran `npx playwright test`. Use `npm test`.
- **Login fails with the preset account**: the value in `.env` is wrong, or the file is named `.env.txt` on Windows. Check the name and the four values.
- **Browser is missing**: run `npx playwright install` again.
- **Scenarios fail after you edit a feature file**: run `npm test` again, so `bddgen` rebuilds the test files.

## Optional: turn on the secret scanner

```bash
git config core.hooksPath .githooks
```

After that, every commit runs `tools/check-no-secrets.sh --staged` and is blocked when a credential appears.
