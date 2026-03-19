# Hi, I'm Cíntia 👋

**QA Engineer** thinking about what quality means when the system under test is an AI agent.

I work at [CorralData](https://github.com/CorralData) — a platform that turns company data into insights using AI. My job is making sure the AI actually works.

---

## What I'm thinking about

Boolean testing breaks when you're testing non-deterministic systems.

A chatbot can answer the same question three different ways and all three can be correct — or all three can be subtly wrong in ways a keyword check will never catch. I've been building a framework around **satisfaction scoring**: weighted criteria evaluation where pass/fail is a derived output of a threshold, not a gut call.

```typescript
const score = new SatisfactionScore(0.8)         // 80% threshold
  .check('Response is not empty',         3, response.length > 0)
  .check('Meets minimum length',          2, response.length >= minimum)
  .check('No forbidden phrases',          3, !hasForbiddenContent)
  .check('LLM judge: semantically valid', 2, judgeResult.satisfied);

// Score: 75.0% ❌  →  tells you *which* criterion failed and by how much
// Score: 85.0% ✅  →  passed, with a diagnostic breakdown for the record
```

For non-deterministic agents, this gives you signal where boolean testing gives you noise.

---

## What I build

**[ai-satisfaction-testing](https://github.com/cinpaan/ai-satisfaction-testing)** — open-source framework for weighted satisfaction scoring + LLM-as-judge evaluation for AI agents. Built with Playwright + TypeScript + Claude Haiku.

**[CorralData QA Suite](https://github.com/CorralData/corraldata-qa)** *(private)* — 165+ E2E scenarios covering AI features, dashboard interactions, filters, SQL editor, widget CRUD. Includes a holdout set of AskCorral scenarios kept outside the product codebase to prevent reward hacking.

---

## Concepts I care about

**Holdout sets** — scenarios that live outside the codebase. Devs don't touch them. If the thing being tested can see its own test suite, it can be optimized to pass without actually solving the problem.

**LLM-as-judge** — using a language model to semantically evaluate whether an agent response actually satisfies the intent of a query. Keyword matching can't catch "right length, wrong time period."

**Satisfaction over pass/fail** — a test that scores 60% is not the same as one that scores 20%. Trends over time reveal regression before total failure.

**[Software Factory](https://factory.strongdm.ai) thinking** — specs + scenarios driving validation, feedback loops that compound correctness instead of errors.

---

## Stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=node.js&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=github-actions&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_Haiku-D4A574?style=flat)

---

*cintia@corraldata.com*
