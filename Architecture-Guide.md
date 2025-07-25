# Architecture Guide

This guide explains the internal architecture and workflow of the GUI-Based Testing Code Review action.

## Table of Contents

- [[System Overview](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#system-overview)](#system-overview)
- [[Component Architecture](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#component-architecture)](#component-architecture)
- [[Execution Flow](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#execution-flow)](#execution-flow)
- [[File Structure](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#file-structure)](#file-structure)
- [[Data Flow](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#data-flow)](#data-flow)
- [[Extension Points](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#extension-points)](#extension-points)

## System Overview

```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│                 │     │                  │     │                 │
│  GitHub Action  │────▶│  Composite Steps │────▶│  Visual Output  │
│   Trigger       │     │                  │     │                 │
└─────────────────┘     └──────────────────┘     └─────────────────┘
        │                        │                         │
        │                        ▼                         ▼
        │               ┌──────────────────┐      ┌─────────────────┐
        │               │                  │      │                 │
        └──────────────▶│  Test Execution  │      │  Dashboard      │
                        │                  │      │                 │
                        └──────────────────┘      └─────────────────┘
```

## Component Architecture

### 1. Action Entry Point (`action.yml`)

The composite action orchestrates the workflow:

```yaml
runs:
  using: composite
  steps:
    - Mode Detection
    - Workspace Setup
    - Lint Execution
    - Playwright Tests (PR)
    - Playwright Tests (Main) 
    - Artifact Processing
    - Dashboard Generation
    - GitHub Pages Deploy
    - PR Comment
```

### 2. Core Components

#### Mode Controller
```bash
# Derives feature flags from inputs
play='${{ inputs.enable-playwright }}'
lint='${{ inputs.enable-lint }}'
dash='${{ inputs.enable-dashboard }}'

# Mode overrides
case '${{ inputs.mode }}' in
  lint-only)      play=false ; dash=false ;;
  test-only)      lint=false ; dash=false ;;
  dashboard-only) play=false ; lint=false ;;
esac
```

#### Test Runner
- Executes Playwright tests
- Captures screenshots and traces
- Generates JSON metrics
- Handles branch comparison

#### Lint Engine
- Runs ESLint with TypeScript support
- Executes Prettier checks
- Integrates with reviewdog
- Generates inline PR feedback

#### Report Generator
- Creates interactive HTML dashboard
- Generates test flow diagrams
- Builds review checklists
- Produces PR comment summaries

### 3. Script Components

```
scripts/
├── lint.js                 # ESLint/Prettier with reviewdog
├── generate-flowchart.js   # Mermaid diagram generation
├── generate-webpage.js     # Dashboard HTML builder
├── checklist.js           # Review checklist generator
└── summary-comment.js     # PR comment poster
```

## Execution Flow

### Full Mode Flow

```mermaid
graph TD
    A[GitHub Action Trigger] --> B{Mode Detection}
    B --> C[Setup Workspace]
    
    C --> D[Lint Phase]
    D --> D1[Run ESLint]
    D --> D2[Run Prettier]
    D1 --> D3[Reviewdog Integration]
    D2 --> D3
    
    C --> E[Test Phase]
    E --> E1[Install Playwright]
    E1 --> E2[Run Tests on PR]
    E2 --> E3{Visual Comparison?}
    E3 -->|Yes| E4[Checkout Main]
    E4 --> E5[Run Tests on Main]
    E5 --> E6[Compare Results]
    E3 -->|No| F
    E6 --> F
    
    D3 --> F[Artifact Collection]
    F --> G[Dashboard Generation]
    G --> G1[Generate Flowchart]
    G1 --> G2[Build HTML]
    G2 --> G3[Create Checklist]
    
    G3 --> H{GitHub Pages?}
    H -->|Yes| H1[Deploy Dashboard]
    H -->|No| I
    H1 --> I
    
    I --> J{PR Comments?}
    J -->|Yes| J1[Post Summary]
    J -->|No| K[Complete]
    J1 --> K
```

### Dashboard-Only Mode Flow

```mermaid
graph TD
    A[Action Trigger] --> B[Download Artifacts]
    B --> C{Custom Path?}
    C -->|Yes| D[Import External]
    C -->|No| E[Use Default]
    D --> F[Process Artifacts]
    E --> F
    F --> G[Generate Dashboard]
    G --> H[Deploy/Comment]
```

## File Structure

### Input Structure
```
project/
├── tests/                      # Playwright tests
│   ├── *.spec.ts
│   └── fixtures/
├── playwright.config.js        # Playwright config
├── .eslintrc.json             # ESLint config (optional)
├── .prettierrc.json           # Prettier config (optional)
└── package.json               # Dependencies
```

### Generated Artifacts
```
artifacts/
├── playwright-summary-pr.json      # PR branch summary
│   └── {total, passed, failed, skipped, duration, pass_rate}
├── playwright-summary-main.json    # Main branch summary
├── playwright-metrics.json         # Detailed test data
│   └── {suites[], stats, config}
├── lint-summary.json              # Lint results
│   └── {prettier: {...}, eslint: {...}}
├── checklist.md                   # Markdown checklist
├── checklist.json                 # Checklist data
├── flowchart.mmd                  # Mermaid source
├── flowchart.png                  # Rendered diagram
├── pr-report/                     # PR HTML report
│   └── index.html
├── main-report/                   # Main HTML report
│   └── index.html
└── web-report/                    # Dashboard
    ├── index.html
    ├── flowchart.png
    ├── pr-report/
    └── main-report/
```

## Data Flow

### 1. Test Metrics Flow

```
Playwright Tests
      ↓
JSON Reporter → playwright-metrics.json
      ↓
Parser → playwright-summary.json
      ↓
Dashboard Generator → HTML/Visualizations
```

### 2. Lint Results Flow

```
ESLint/Prettier
      ↓
JSON Output → lint-summary.json
      ↓                ↓
Reviewdog ←────────────┘
      ↓
PR Inline Comments
```

### 3. Visual Comparison Flow

```
PR Tests → Results A
                    ↘
                     Compare → Regression Detection
                    ↗
Main Tests → Results B
```

## Extension Points

### 1. Custom Test Reporters

Create custom Playwright reporters:

```javascript
// custom-reporter.js
class CustomReporter {
  onBegin(config, suite) {
    console.log(`Starting ${suite.allTests().length} tests`);
  }
  
  onTestEnd(test, result) {
    // Custom processing
  }
  
  onEnd(result) {
    // Generate custom metrics
  }
}

module.exports = CustomReporter;
```

Use in `playwright.config.js`:
```javascript
reporter: [
  ['./custom-reporter.js'],
  ['json', { outputFile: 'playwright-metrics.json' }]
]
```

### 2. Custom Lint Rules

Add project-specific ESLint rules:

```javascript
// .eslint.local.config.js
export default {
  rules: {
    'custom/no-debug-code': 'error',
    'custom/require-test-descriptions': 'error'
  }
};
```

### 3. Dashboard Customization

The dashboard generator can be extended:

```javascript
// In your fork of generate-webpage.js
const customCard = `
  <div class="card custom-metrics">
    <h2>Performance Metrics</h2>
    ${generatePerformanceData()}
  </div>
`;
```

### 4. Artifact Processing

Add custom artifact processors:

```bash
# In dashboard-only mode
- name: Process custom metrics
  run: |
    # Transform your test output
    jq '.customMetrics' test-output.json > artifacts/custom.json
    
- uses: DigitalProductInnovationAndDevelopment/Code-Reviews-of-GUI-Tests@v1
  with:
    mode: 'dashboard-only'
    custom-artifacts-path: 'artifacts'
```

## Technical Details

### Composite Action Benefits

1. **No Docker overhead** - Runs directly on runner
2. **Full GitHub context** - Access to all environment variables
3. **Easy debugging** - Each step visible in logs
4. **Flexible composition** - Mix with other actions

### Performance Considerations

1. **Parallel Execution**
   - Lint and test can run simultaneously
   - Use job matrix for test sharding

2. **Caching Strategy**
   - Node modules cached by `actions/setup-node`
   - Playwright browsers cacheable
   - Build artifacts reusable

3. **Resource Usage**
   - Flowchart generation: ~100MB RAM
   - Dashboard build: ~50MB RAM
   - Typical run time: 2-5 minutes

### Security Model

1. **Token Scopes**
   - Read: Repository content
   - Write: Pull requests, Pages
   - No access to secrets/variables

2. **Artifact Isolation**
   - Each run has unique artifact namespace
   - No cross-PR data leakage
   - Artifacts expire per retention policy

### Error Handling

1. **Non-blocking Failures**
   - Lint/test failures don't block dashboard
   - Missing artifacts handled gracefully
   - Network errors retried

2. **Graceful Degradation**
   - Missing flowchart → Dashboard still works
   - No main branch → Single branch report
   - Pages disabled → Local artifacts only

## Debugging

### Enable Debug Logging

```yaml
env:
  ACTIONS_STEP_DEBUG: true
  ACTIONS_RUNNER_DEBUG: true
```

### Common Issues

1. **No PR Comments**
   - Check `pull-requests: write` permission
   - Verify PR context exists
   - Check token has correct scope

2. **Missing Artifacts**
   - Verify artifact names match
   - Check upload/download paths
   - Ensure previous jobs completed

3. **Flowchart Generation Fails**
   - Check mermaid-cli installation
   - Verify puppeteer dependencies
   - Check available disk space