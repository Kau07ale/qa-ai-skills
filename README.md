# QA AI Skills

Skills I use to bring AI (Claude) into my day-to-day QA work: analyzing user stories, writing BDD scenarios, planning tests, building Playwright automation, running exploratory QA and auditing test suites.

A **skill** is a folder with a `SKILL.md` file: instructions the AI loads when a task matches, so it works the same way every time — in my format, with my checklist — instead of starting from scratch.

> 🇧🇷 **Resumo:** skills de IA que uso no dia a dia de QA para analisar histórias, gerar cenários BDD no formato CTxx (prontos para virar Test Cases no Azure DevOps), montar planos de teste, criar automação com Playwright, fazer QA exploratório e auditar suítes de teste. Parte das skills foi adaptada de projetos open source com licença MIT, com os créditos abaixo.

## Skills

| Skill | What it does | Origin |
|---|---|---|
| [`qa-test-planner`](skills/qa-test-planner/SKILL.md) | Turns a story or requirement into **BDD test scenarios in my CTxx format** (ready to become Azure DevOps Test Cases), test plans, regression suites, bug reports and Figma checks | Adapted from claude-code-templates |
| [`qa-automation-skill`](skills/qa-automation-skill/SKILL.md) | Acts as a QA automation engineer: test matrices, Page Object Model, AAA pattern, flaky-test analysis, TDD mode | Written by me |
| [`playwright-e2e`](skills/playwright-e2e/SKILL.md) | Plans, builds and stabilizes Playwright suites: POM, auth state reuse, fixtures, network mocking, CI | Merged and adapted from claude-code-templates and ECC |
| [`web-qa-exploratory`](skills/web-qa-exploratory/SKILL.md) | Exploratory QA in the browser: finds, reproduces and documents bugs with evidence and a QA report | Adapted from gstack |
| [`test-audit`](skills/test-audit/SKILL.md) | Finds low-value tests (no assertions, duplicates, coupled to implementation) and changes them only in approved batches | Adapted from gstack |

## Example: scenario format produced by `qa-test-planner`

```
CT01 — Login with valid credentials redirects to the dashboard

Objetivo: garantir que um usuário ativo consegue entrar no sistema

Dado que o usuário "ativo@teste.com" está cadastrado e ativo
Quando ele informa e-mail e senha válidos e clica em "Entrar"
Então é redirecionado para o dashboard
E vê seu nome no cabeçalho

Resultado Esperado:
- URL final é /dashboard
- Nome do usuário exibido no cabeçalho
- Nenhuma mensagem de erro exibida
```

The skill keeps only the scenarios that validate the task (acceptance criteria, business rules, relevant negative and boundary cases) and avoids trivial or redundant ones.

## How to use

- **Claude (app):** add the skill folder as a custom skill in your settings.
- **Claude Code:** copy a folder into `~/.claude/skills/` (personal) or `.claude/skills/` in your project.

Then just describe the task ("write the test scenarios for this story", "build a Playwright test for the login") and the matching skill is used.

## How I use them

- Before testing a story: `qa-test-planner` drafts the scenarios; I review, cut what isn't needed and register them as Test Cases.
- When automating: `playwright-e2e` and `qa-automation-skill` help scaffold Page Objects, fixtures and tests that I then adjust and run.
- AI speeds up the work, but every scenario and test is reviewed and executed by me — it does not replace testing.

Automation projects built with this workflow: [playwright-qa-portfolio](https://github.com/Kau07ale/playwright-qa-portfolio) · [playwright-rpa-bot](https://github.com/Kau07ale/playwright-rpa-bot)

## Credits and licenses

Some skills are adaptations of MIT-licensed open-source projects — see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). My own work in this repository is released under the [MIT License](LICENSE).

## Author

**Kauan Melquiades Facioli** — QA Analyst | Test Automation with Playwright
