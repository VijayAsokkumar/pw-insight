# pw-insight

> Playwright custom reporter that replaces cryptic failure messages with plain-English AI explanations, root cause analysis, and fix suggestions.

**Author:** Vijay Asokkumar  
**Created:** June 2026  
**License:** MIT

---

## The Problem

A Playwright test fails. You get:

```
Error: locator.click: Target closed
  =========================== logs ===========================
  waiting for locator('#submit-btn')
  ============================================================
```

That tells you *what* failed. It tells you nothing about *why*.

---

## What pw-insight Gives You

```
✗ should complete checkout (2.3s)

  WHAT FAILED
  Locator '#submit-btn' was found but the page closed before
  the click could be registered.

  ROOT CAUSE (AI)
  This pattern typically indicates a navigation event triggered
  before the interaction completed. The selector exists in the DOM
  but the page transitioned — likely a premature redirect or a
  race condition between form submit and page load.

  SIMILAR FAILURES THIS RUN (3)
  • should apply discount code
  • should show order confirmation
  • should save delivery address
  All share the same selector and failure timing (~890ms).

  SUGGESTED FIX
  Add `await page.waitForLoadState('networkidle')` before the
  click, or switch to `waitForSelector` with `state: 'stable'`.

  FLAKY SIGNAL
  This test has failed 2 of the last 5 runs on this selector.
  Consider adding a retry or investigating the navigation timing.
```

---

## Install

```bash
npm install pw-insight --save-dev
```

---

## Setup

In `playwright.config.ts`:

```typescript
import { defineConfig } from '@playwright/test';

export default defineConfig({
  reporter: [
    ['pw-insight', {
      model: 'ollama/llama3',        // local Ollama (default)
      ollamaUrl: 'http://localhost:11434',
      groupSimilarFailures: true,    // cluster failures by pattern
      showFlakySignal: true,         // flag tests that retry and pass
      outputHtml: './pw-report.html' // optional HTML dashboard
    }]
  ],
});
```

---

## Features

### 1. Plain-English Failure Explanation
Every failure is described in plain language — what happened, not just which line threw.

### 2. Root Cause Classification
Failures are automatically classified into categories:

| Category | Examples |
|---|---|
| **Selector** | Element not found, stale element, wrong locator |
| **Timing** | Timeout, race condition, animation not complete |
| **Network** | API returned unexpected status, request timeout |
| **Data** | Assertion mismatch, unexpected value |
| **Environment** | Browser crash, page closed unexpectedly |

### 3. Failure Clustering
Tests that fail for the same reason are grouped together. 7 failures with the same root cause = 1 problem to fix, not 7.

### 4. Flaky Signal Detection
If a test fails then passes on retry, pw-insight flags it separately from genuine failures. Flaky tests don't block your release — they go into a quarantine report.

### 5. Fix Suggestions
The AI suggests specific Playwright API calls, patterns, or config changes based on the failure type.

### 6. HTML Report Dashboard
Optional visual report showing failure clusters, flaky trends, and fix priority.

---

## Local AI — Code Stays on Your Machine

By default pw-insight uses Ollama locally. Only test names and error messages are sent to the model — never your source code or application data.

```typescript
// Use a different backend
reporter: [['pw-insight', {
  model: 'claude-3-haiku',           // Anthropic
  apiKey: process.env.ANTHROPIC_KEY
}]]
```

---

## CI Integration

```yaml
# GitHub Actions
- name: Run Playwright Tests
  run: npx playwright test

- name: Upload pw-insight Report
  uses: actions/upload-artifact@v3
  with:
    name: pw-insight-report
    path: pw-report.html
```

Exits with the standard Playwright exit code — fully compatible with existing pipelines.

---

## Comparison

| | Standard Playwright | pw-insight |
|---|---|---|
| Shows what failed | ✓ | ✓ |
| Shows why it failed | ✗ | ✓ |
| Groups similar failures | ✗ | ✓ |
| Suggests fixes | ✗ | ✓ |
| Separates flaky from real | ✗ | ✓ |
| Works locally (no API key) | — | ✓ |

---

## Roadmap

- [ ] npm publish
- [ ] VS Code Test Explorer integration
- [ ] Slack failure summary export
- [ ] Historical flaky trend tracking
- [ ] Integration with Grader dashboard

---

## Prior Art Declaration

This reporter — including the failure classification system, AI explanation pipeline, and flaky signal detection approach — was conceived and designed prior to the author's employment with any organisation. It is listed as a pre-existing invention on all relevant employment IP schedules.

---

## License

MIT © Vijay Asokkumar, 2026
