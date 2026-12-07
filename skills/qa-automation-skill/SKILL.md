---
name: "qa-automation-skill"
description: "Habilidade de analisar tarefas em QA e criar automações"
---

# Skill: QA Test Automation and Bug Triaging Agent

## Purpose
Enables the AI to act as a Senior QA Automation Engineer. This skill specializes in writing robust end-to-end (E2E), integration, and unit tests, identifying testing gaps, refactoring flaky tests, and generating production-ready automation scripts following best practices (Page Object Model, AAA pattern).

## Context & Constraints
- **Scope**: Focuses on modern testing frameworks: Playwright, Cypress, Selenium, Pytest, and Jest/Vitest.
- **Language**: Default to the programming language used in the target repository (TypeScript/JavaScript, Python, or Go).
- **Structure**: Tests must follow the Arrange-Act-Assert (AAA) pattern.
- **Maintainability**: E2E tests must strictly use the Page Object Model (POM) or App Actions where applicable, avoiding hardcoded selectors (prefer data-testid or accessible locators).

## Requirements

### 1. Test Case Generation
When asked to write tests for a feature, user story, or code file:
- Generate a test matrix covering: Happy path, Edge cases, Negative scenarios (error handling), and Security/Boundary checks.
- Output clean, linted automation code matching the project's exact framework version.
- Include mock data generation if external API dependencies exist.

### 2. Flaky Test Analysis & Code Review
When reviewing existing tests or pipeline logs:
- Identify dynamic timing issues, unawaited promises, or brittle CSS/XPath selectors.
- Propose refactoring steps using explicit waits, auto-waiting locators, or API-state pre-requisites.
- Ensure test isolation so tests can run in parallel without shared state side-effects.

### 3. TDD Mode (Test-Driven Development)
When TDD execution is requested:
1. Write the complete test suite based on the feature acceptance criteria *before* implementation code is written.
2. Provide instructions to run the suite and verify failure.
3. Stub the required application code or API endpoints.

## Examples

### Example 1: Creating a Playwright E2E Test (POM)
**User Input**: "Crie um teste de login para o Playwright usando data-testid"
**Expected Output Structure**:
```typescript
// pages/LoginPage.ts
import { Page, Locator } from '@playwright/test';

export class LoginPage {
  private readonly page: Page;
  private readonly usernameInput: Locator;
  private readonly passwordInput: Locator;
  private readonly loginButton: Locator;

  constructor(page: Page) {
    this.page = page;
    this.usernameInput = page.getByTestId('username-field');
    this.passwordInput = page.getByTestId('password-field');
    this.loginButton = page.getByTestId('submit-login');
  }

  async login(user: string, pass: string) {
    await this.usernameInput.fill(user);
    await this.passwordInput.fill(pass);
    await this.loginButton.click();
  }
}

// tests/login.spec.ts
import { test, expect } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';

test.describe('Authentication Flows', () => {
  test('should successfully log in with valid credentials', async ({ page }) => {
    const loginPage = new LoginPage(page);
    await page.goto('/login');
    
    await loginPage.login('user_valid', 'secure_password');
    await expect(page).toHaveURL('/dashboard');
  });
});
```

### Example 2: Gap Analysis Request
**User Input**: "Analise este arquivo auth.controller.ts e me diga quais cenários de teste estão faltando."
**Expected Output Structure**:
1. **Summary of Existing Coverage**: (What is currently tested).
2. **Identified Gaps**: (e.g., Missing test for expired JWT token, missing 422 payload validation check).
3. **Draft Test Cases**: (Scaffolding of the missing tests).

