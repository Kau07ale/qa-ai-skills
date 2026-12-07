---
name: "playwright-e2e"
description: "Plan, build and stabilize Playwright E2E test suites: Page Object Model, auth state reuse, fixtures, network mocking, flaky-test fixes and CI."
---

Merged from davila7/claude-code-templates (playwright-e2e-builder, e2e-testing-patterns) and affaan-m/ECC (e2e-testing).

## When to use

- Setting up Playwright in a project or adding E2E tests for critical flows.
- Structuring page objects, fixtures and auth reuse.
- Debugging flaky or failing E2E runs.

Not for unit/integration-level logic, and never run destructive tests against production. Use dedicated test data and scrub sensitive output.

## What belongs in E2E

Test critical user journeys (login, main CRUD, checkout), complex interactions and real integration. Leave unit logic, API contracts and exhaustive edge cases to lower levels — the pyramid stays: few E2E, more integration, many unit.

## Workflow for a new suite

### 1. Explore the project first
- Stack and dev-server command/port; whether `@playwright/test` and `playwright.config.ts` already exist.
- Existing test dirs and frameworks (Cypress/Selenium migration context).
- Main routes, login flow, auth endpoints and token storage.
- Existing `data-testid` / `data-test` / `data-cy` attributes; API routes usable for seeding; test env vars.
- CI config (`.github/workflows`, `.gitlab-ci.yml`, Azure Pipelines, Jenkinsfile).

### 2. Clarify before writing (ask in rounds, only what you can't infer)
- Critical flows to cover and app size.
- Auth type (cookie/session, JWT in localStorage, SSO, none) and how tests authenticate: login via UI once and reuse `storageState` (default), API login, injected token, or testing the login UI each time.
- Test data: API seeding in fixtures (default), DB seeding, shared pre-populated environment, or mocked responses.
- Target environment: local dev server, staging/preview URL, Docker stack.
- CI provider and whether visual regression is wanted (default: functional only).

### 3. Plan, then build in this order
1. `playwright.config.ts`
2. Global auth setup (storageState)
3. Custom fixtures (page objects, API client for seeding)
4. Page objects
5. Test suites per flow
6. Visual regression (only if requested)
7. CI workflow

## Reference structure

```
e2e/
├── .auth/user.json        # saved auth state (gitignored)
├── fixtures.ts            # custom fixtures + API client
├── pages/                 # page objects
├── auth.setup.ts          # runs once
└── *.spec.ts              # suites per flow
playwright.config.ts
```

## Config

```ts
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [['html'], ['junit', { outputFile: 'results.xml' }]],
  use: {
    baseURL: process.env.BASE_URL || 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
    actionTimeout: 10000,
    navigationTimeout: 30000,
  },
  projects: [
    { name: 'setup', testMatch: /.*\.setup\.ts/ },
    { name: 'chromium', use: { ...devices['Desktop Chrome'], storageState: 'e2e/.auth/user.json' }, dependencies: ['setup'] },
  ],
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
    timeout: 120000,
  },
})
```

The JUnit reporter output can be published to Azure DevOps with the PublishTestResults task.

## Auth setup

```ts
// e2e/auth.setup.ts
import { test as setup, expect } from '@playwright/test'
const authFile = 'e2e/.auth/user.json'

setup('authenticate', async ({ page }) => {
  await page.goto('/login')
  await page.getByLabel('Email').fill(process.env.TEST_USER_EMAIL!)
  await page.getByLabel('Password').fill(process.env.TEST_USER_PASSWORD!)
  await page.getByRole('button', { name: 'Sign in' }).click()
  await page.waitForURL('/dashboard')
  await page.context().storageState({ path: authFile })
})
```

Credentials come from env vars, never hard-coded.

## Fixtures

```ts
import { test as base, expect } from '@playwright/test'
import { LoginPage } from './pages/login-page'

type Fixtures = { loginPage: LoginPage }

export const test = base.extend<Fixtures>({
  loginPage: async ({ page }, use) => { await use(new LoginPage(page)) },
})
export { expect }
```

Data fixtures create data in setup, yield it with `use()`, and clean up after — so each test owns its data.

## Page Object Model

```ts
import { type Page, type Locator } from '@playwright/test'

export class LoginPage {
  readonly email: Locator
  readonly password: Locator
  readonly submit: Locator
  readonly error: Locator

  constructor(readonly page: Page) {
    this.email = page.getByLabel('Email')
    this.password = page.getByLabel('Password')
    this.submit = page.getByRole('button', { name: 'Login' })
    this.error = page.getByRole('alert')
  }

  async goto() { await this.page.goto('/login') }

  async login(email: string, password: string) {
    await this.email.fill(email)
    await this.password.fill(password)
    await this.submit.click()
  }
}
```

Page objects hold locators and actions; assertions stay in the tests.

## Locators

Prefer `getByRole`, `getByLabel`, `getByText` (they mirror how users interact and surface a11y gaps). Fall back to `getByTestId`. Avoid CSS classes, ids that change and `nth-child` chains.

## Waiting — never `waitForTimeout`

```ts
await expect(page.getByText('Saved')).toBeVisible()
await expect(page).toHaveURL('/dashboard')
await expect(page.getByTestId('spinner')).toBeHidden()

const resp = page.waitForResponse(r => r.url().includes('/api/users') && r.status() === 200)
await page.getByRole('button', { name: 'Load' }).click()
await resp
```

## Network mocking

```ts
await page.route('**/api/users', route => route.fulfill({
  status: 500,
  contentType: 'application/json',
  body: JSON.stringify({ error: 'Internal Server Error' }),
}))
await page.goto('/users')
await expect(page.getByText('Failed to load users')).toBeVisible()
```

Use it for error states and third-party services; keep at least the critical paths hitting the real API.

## Flaky tests

- Reproduce: `npx playwright test file.spec.ts --repeat-each=10`.
- Common causes: acting before the element is ready (use locators, which auto-wait), fixed timeouts instead of waiting for a response/state, clicking during animations, shared data between tests, order dependence.
- Quarantine while fixing, with a ticket reference:
  ```ts
  test.fixme(true, 'Flaky - <ticket>')
  ```

## Debugging

- `npx playwright test --headed`, `--debug`, `npx playwright show-trace trace.zip`.
- `await page.pause()` to open the inspector.
- Wrap phases in `test.step('...', async () => {...})` for readable reports.

## Tags

```ts
test('checkout @slow @checkout', async ({ page }) => {})
// npx playwright test --grep @checkout
// npx playwright test --grep-invert @slow
```

## CI

Install with `npx playwright install --with-deps`, run `npx playwright test` with `BASE_URL` set, and always upload `playwright-report/` and `test-results/` as artifacts. Shard large suites with `--shard=i/n`.

## .gitignore

```
e2e/.auth/
test-results/
playwright-report/
blob-report/
```

## Finish checklist

- [ ] webServer configured (or BASE_URL for a deployed env)
- [ ] Auth setup saves storageState and projects depend on it
- [ ] Role-based locators in page objects
- [ ] No `waitForTimeout`
- [ ] Each test creates and cleans its own data
- [ ] Trace/screenshot/video on failure
- [ ] `.auth/` gitignored
- [ ] `npx playwright test` passes locally