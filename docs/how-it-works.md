# How this repo works (English, simple)

This repo tests the Hotel Planisphere demo site: `https://hotel-example-site.takeyaqa.dev/en-US/`. It uses Playwright, TypeScript, and Gherkin through `playwright-bdd`.

## What is tested

| Area | Scenarios |
| --- | --- |
| Authentication | Sign up as Premium and as Normal, log in with a preset account, log out, delete an account |
| Reservation | Guest booking, Premium member booking, Normal member booking, new member booking |
| Negative cases | Wrong password, mismatched password confirmation, invalid phone number |

Scenarios live in `features/auth.feature` and `features/reservation.feature`. Every test runs on Chromium today.

## How one run flows

1. `npm test` starts `bddgen`. It reads `features/*.feature` and the code in `steps/*.ts`, then generates real test files.
2. Playwright runs the generated tests in Chromium.
3. Each step calls a method in a page object: `pages/AccountPage.ts` or `pages/HotelReservePage.ts`.
4. `utils/DataHelper.ts` makes the test data: a random guest, a random account, and the plan rules (max stay, max guests).
5. Passwords and preset account emails come from `.env`. The file is not in git.
6. Playwright writes `playwright-report/` and `allure-results/`. `npm run report` builds and opens the Allure report.
7. On failure, Playwright keeps a screenshot, a video, and a trace.

## Folders

- `features/`: Gherkin scenarios. Written first, before any code.
- `steps/`: the step definitions that connect a Gherkin line to a page object.
- `pages/`: page objects. One file per page: locators, actions, and checks.
- `utils/DataHelper.ts`: test data and the plan rules per membership level.
- `docs/`: setup, learning notes, manual test cases, git rules, and the guides in this folder.
- `tools/check-no-secrets.sh`: blocks commits that carry a credential.
- `.github/workflows/playwright.yml`: runs on every push, every pull request, and every Monday at 02:00 UTC (09:00 WIB). It publishes the Allure report to GitHub Pages and sends a Telegram message.

## Read a red run

- Open the trace first. It shows each click, each page, and the exact line that failed.
- Check whether the failure is in the step, in the page object, or in the data. The error message names the step that broke.
- The demo site is shared and resets often. A booking rule may have changed. Confirm in the browser before you change the test.
- If you edited a feature file, run `npm test` again so `bddgen` rebuilds the tests.

## Limits

- One browser only: Chromium.
- Some methods still use `any`, and the base URL is hardcoded in several places.
- Step files share data through global variables.
- Negative coverage is small: 5 cases so far.
- Breakpoint and boundary coverage for reservation rules is still thin.

Those limits are listed in the README as well, so the roadmap stays honest.
