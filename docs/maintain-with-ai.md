# Maintain this repo with AI

This guide shows how to change this hotel booking test repo with an AI assistant (ChatGPT, Claude, Gemini, or Copilot in VS Code), without letting it touch your accounts. Read the rules before you paste a prompt.

## 1. Open the repo in VS Code

```bash
git clone https://github.com/ardituran/hotel-planisphere-bdd-playwright-typescript.git
cd hotel-planisphere-bdd-playwright-typescript
npm install
npx playwright install
cp .env.template .env     # Windows: copy .env.template .env
```

Fill the four `PRESET_*` values from the "Preset users" table on the demo site. Then run `npm test`. The full steps, in Indonesian, are in [setup.md](setup.md). The short English version is in [install.md](install.md).

## 2. Ready-to-paste prompts

### Explain the repo

```
Read README.md and docs/how-it-works.md in this repo.
Explain in simple English, in 10 lines:
- which features are covered by the Gherkin scenarios
- how one step reaches the page object
- why npm test runs bddgen first
Do not change any file. Do not run any test.
```

### Add a new scenario

```
I want to add a Gherkin scenario to this Playwright + TypeScript repo.
Scenario: [who, what they do, what should happen].
Rules:
- Write the scenario in features/*.feature first, in the existing style.
- Reuse the methods in pages/AccountPage.ts or pages/HotelReservePage.ts. Add one only if a step is missing.
- Get test data from utils/DataHelper.ts. Do not hardcode an email or a password.
- Preset account values come from .env. Never write a real email or password in a file.
- Do not edit .env, .eslintrc.json, or playwright.config.ts without telling me why.
Show me the plan first, then the diff. Do not commit or run the test.
```

### Explain why a scenario failed

```
This scenario failed: [paste the scenario name and the error message].
Read the feature file, its step definitions in steps/, and the page object it calls.
List the 3 most likely causes in order, with the file and line to check.
Do not change code until I pick one cause.
```

## 3. Rules: what the AI must not touch

- Never let the AI read or edit `.env`. It holds two real test accounts.
- Never let the AI copy a preset email or password from `.env` into any file, prompt, or log.
- Never let the AI weaken a check or delete a scenario to get a green run.
- Never let the AI replace a stable locator with a long XPath.
- Never let the AI commit, push, or open a pull request. You do that yourself.
- Never let the AI change the CI workflow unless you asked for that change.

## 4. Check the result before you commit

1. `npm run format` and `npm run lint` must pass.
2. `npm test` must pass. Remember that it runs `bddgen` first; `npx playwright test` alone finds nothing.
3. Run `npm run test:headed` for the scenario you changed, so you see it click through the flow.
4. `git diff` must touch only the files you asked about. No `.env`, no `allure-results/`, no `playwright-report/`.
5. Turn on the scanner once per clone: `git config core.hooksPath .githooks`. It blocks a commit that carries a credential.
6. Commit on a new branch, push, and open a pull request. Merging is the owner's call.

If the AI writes a test that passes without checking anything, reject it and ask again with the rule it broke.
