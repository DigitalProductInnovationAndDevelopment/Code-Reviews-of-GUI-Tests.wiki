# Configuration Reference

This page provides a complete reference for all inputs and outputs of the GUI-Based Testing Code Review action.

## Table of Contents

- [[Inputs](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#inputs)](#inputs)
  - [[Core Inputs](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#core-inputs)](#core-inputs)
  - [[Mode Control](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#mode-control)](#mode-control)
  - [[Feature Toggles](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#feature-toggles)](#feature-toggles)
  - [[Advanced Options](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#advanced-options)](#advanced-options)
- [[Outputs](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#outputs)](#outputs)
- [[Environment Variables](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#environment-variables)](#environment-variables)
- [[Default Behaviors](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#default-behaviors)](#default-behaviors)

## Inputs

### Core Inputs

#### `github-token`
- **Required**: Yes
- **Default**: `${{ github.token }}`
- **Description**: GitHub token for API access and reviewdog integration
- **Example**:
  ```yaml
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
  ```

#### `mode`
- **Required**: No
- **Default**: `full`
- **Options**: 
  - `full` - Run all components (lint, test, dashboard)
  - `lint-only` - Only run ESLint/Prettier checks
  - `test-only` - Only run Playwright tests
  - `dashboard-only` - Only generate dashboard from existing artifacts
- **Example**:
  ```yaml
  with:
    mode: 'test-only'
  ```

### Mode Control

These inputs override the `mode` setting:

#### `enable-playwright`
- **Default**: `true`
- **Description**: Run Playwright tests regardless of mode
- **Use Case**: Disable tests in full mode

#### `enable-lint`
- **Default**: `true`
- **Description**: Run ESLint/Prettier checks regardless of mode
- **Use Case**: Skip linting in full mode

#### `enable-dashboard`
- **Default**: `true`
- **Description**: Generate dashboard regardless of mode
- **Use Case**: Skip dashboard generation

### Feature Toggles

#### `enable-visual-comparison`
- **Default**: `false`
- **Description**: Run tests on main branch for comparison
- **Requirements**: PR context, fetch-depth: 0
- **Example**:
  ```yaml
  steps:
    - uses: actions/checkout@v4
      with:
        fetch-depth: 0  # Required for comparison
    - uses: DigitalProductInnovationAndDevelopment/Code-Reviews-of-GUI-Tests@v1
      with:
        enable-visual-comparison: 'true'
  ```

#### `enable-pr-comments`
- **Default**: `true`
- **Description**: Post summary comment on pull requests
- **Requirements**: PR context, write permissions

#### `enable-github-pages`
- **Default**: `true`
- **Description**: Deploy dashboard to GitHub Pages
- **Requirements**: Pages enabled, deployment permissions

### Advanced Options

#### `test-files`
- **Default**: `tests`
- **Description**: Folder or glob pattern for test files
- **Examples**:
  ```yaml
  test-files: 'tests'                    # All tests in folder
  test-files: 'e2e/**/*.spec.ts'        # Specific pattern
  test-files: 'tests/critical'           # Subset of tests
  ```

#### `playwright-config`
- **Default**: `playwright.config.js`
- **Description**: Path to Playwright configuration
- **Example**:
  ```yaml
  playwright-config: 'configs/playwright.ci.js'
  ```

#### `reviewdog-reporter`
- **Default**: `github-pr-review`
- **Options**:
  - `github-pr-review` - Inline PR comments
  - `github-check` - Check annotations
  - `github-pr-check` - Both PR and check
- **Example**:
  ```yaml
  reviewdog-reporter: 'github-check'
  ```

#### `main-branch`
- **Default**: `main`
- **Description**: Branch name for visual comparison
- **Example**:
  ```yaml
  main-branch: 'master'  # For repos using master
  ```

#### `key-test-file`
- **Default**: `tests/demo-todo-app.spec.ts`
- **Description**: File to verify main branch checkout
- **Use Case**: Set to your most stable test file
- **Example**:
  ```yaml
  key-test-file: 'tests/smoke.spec.ts'
  ```

#### `node-version`
- **Default**: `18`
- **Description**: Node.js version for the action
- **Example**:
  ```yaml
  node-version: '20'  # Use Node.js 20
  ```

#### `web-report-url`
- **Default**: `''` (auto-generated)
- **Description**: Override dashboard URL in PR comment
- **Use Case**: Custom domain or external hosting
- **Example**:
  ```yaml
  web-report-url: 'https://test-results.company.com'
  ```

#### `artifacts-retention-days`
- **Default**: `30`
- **Description**: Days to retain uploaded artifacts
- **Example**:
  ```yaml
  artifacts-retention-days: '7'  # Keep for a week
  ```

#### `fail-on-test-failure`
- **Default**: `false`
- **Description**: Fail the action if tests fail
- **Use Case**: Enforce test passing in CI
- **Example**:
  ```yaml
  fail-on-test-failure: 'true'
  ```

#### `extra-npm-dependencies`
- **Default**: `''`
- **Description**: Additional npm packages to install
- **Format**: Space-separated package names
- **Example**:
  ```yaml
  extra-npm-dependencies: 'dotenv cross-env'
  ```

#### `custom-artifacts-path`
- **Default**: `''`
- **Description**: Path to artifacts (dashboard-only mode)
- **Use Case**: Non-standard artifact location
- **Example**:
  ```yaml
  with:
    mode: 'dashboard-only'
    custom-artifacts-path: 'test-results'
  ```

## Outputs

### Test Results

#### `test-results`
- **Type**: JSON string
- **Description**: Complete Playwright test summary
- **Example**:
  ```json
  {
    "total": 25,
    "passed": 23,
    "failed": 1,
    "skipped": 1,
    "duration": 45000,
    "pass_rate": 92
  }
  ```

#### `test-pass-rate`
- **Type**: Number
- **Description**: Percentage of tests passed
- **Example**: `92`

#### `total-gui-tests`
- **Type**: Number
- **Description**: Total number of tests executed
- **Example**: `25`

### Visual Comparison

#### `pr-test-results`
- **Type**: JSON string
- **Description**: PR branch test summary

#### `main-test-results`
- **Type**: JSON string
- **Description**: Main branch test summary (if comparison enabled)

#### `visual-comparison`
- **Type**: JSON string
- **Description**: Comparison analysis between branches

#### `gui-regression-detected`
- **Type**: Boolean string
- **Description**: `"true"` if regression found
- **Example Usage**:
  ```yaml
  - name: Check for regression
    if: steps.review.outputs.gui-regression-detected == 'true'
    run: echo "Regression detected!"
  ```

### Code Quality

#### `code-quality-score`
- **Type**: Number
- **Description**: Overall lint score (0-100)
- **Calculation**: Based on ESLint errors/warnings

### Dashboard

#### `dashboard-url`
- **Type**: URL string
- **Description**: Deployed dashboard URL
- **Example**: `https://owner.github.io/repo/pr-123/`

#### `visual-artifacts-path`
- **Type**: Path string
- **Description**: Location of generated artifacts
- **Default**: `artifacts`

### Review Process

#### `review-checklist-status`
- **Type**: JSON string
- **Description**: Checklist completion status
- **Example**:
  ```json
  {
    "total": 6,
    "completed": 4,
    "items": ["tests", "lint", "flowchart"]
  }
  ```

## Environment Variables

The action reads these GitHub environment variables:

- `GITHUB_TOKEN` - For API access
- `GITHUB_EVENT_NAME` - To detect PR context
- `GITHUB_REPOSITORY` - For Pages deployment
- `GITHUB_EVENT_PATH` - PR event details
- `GITHUB_SHA` - Current commit
- `GITHUB_REF` - Current ref

## Default Behaviors

### Auto-Detection

The action automatically detects and uses:

1. **ESLint Configs**:
   - `.eslintrc.json`
   - `.eslintrc.js`
   - `eslint.config.js`
   - `eslint.config.mjs`

2. **Prettier Configs**:
   - `.prettierrc`
   - `.prettierrc.json`
   - `.prettierrc.js`
   - `prettier.config.js`

3. **Playwright Config**:
   - `playwright.config.js`
   - `playwright.config.ts`

### Artifact Structure

Generated artifacts follow this structure:

```
artifacts/
├── playwright-summary-pr.json     # PR test summary
├── playwright-summary-main.json   # Main test summary (if comparison)
├── playwright-metrics.json        # Detailed metrics
├── lint-summary.json             # ESLint/Prettier results
├── checklist.md                  # Review checklist
├── checklist.json               # Checklist data
├── flowchart.png                # Test flow diagram
├── pr-report/                   # PR HTML report
├── main-report/                 # Main HTML report
└── web-report/                  # Dashboard
    └── index.html
```

### Error Handling

- Lint/test failures don't fail the action by default
- Missing dependencies are installed automatically
- Network errors are retried with exponential backoff
- Artifact upload failures are logged but don't fail the action