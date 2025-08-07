This guide explains the internal architecture and workflow of the GUI-Based Testing Code Review GitHub Action, providing comprehensive technical documentation for developers and contributors.

## System Overview

The GUI-Based Testing Code Review action implements a composite GitHub Action architecture that orchestrates multiple testing and review components without Docker overhead. The system integrates seamlessly with GitHub's native features including Pull Request reviews, GitHub Pages, and artifact management.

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

The composite action serves as the orchestration layer, managing the sequential execution of all components. The action definition specifies inputs, outputs, and the execution sequence of composite steps.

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

The mode controller implements a flexible execution strategy that allows users to run specific components based on their needs. The system supports four primary execution modes:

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

The test runner component manages Playwright test execution across multiple branches when visual comparison is enabled. It captures comprehensive test artifacts including screenshots, traces, and detailed JSON metrics. The runner implements intelligent branch management for comparing PR results against the main branch baseline.

#### Lint Engine

The lint engine integrates ESLint and Prettier checks with reviewdog for inline PR feedback. It supports both TypeScript and JavaScript codebases, automatically detecting configuration files and applying appropriate rule sets. The engine generates structured JSON output for dashboard integration while simultaneously providing real-time feedback through PR comments.

#### Report Generator

The report generator creates interactive HTML dashboards that visualize test results, generate flow diagrams using Mermaid, build review checklists, and produce comprehensive PR comment summaries. The generator implements responsive design patterns ensuring accessibility across devices.

### 3. Script Components

The action includes several specialized scripts that handle specific aspects of the review process:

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

The complete execution flow encompasses all testing and review components, providing comprehensive feedback through multiple channels:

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

The dashboard-only mode enables integration with existing CI/CD pipelines by processing pre-generated artifacts:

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

The action expects a standard project structure with Playwright tests and optional linting configurations:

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

The action produces a comprehensive set of artifacts that support both immediate review and historical analysis:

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

The test metrics flow transforms raw Playwright output into structured data for visualization:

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

The lint results flow integrates static analysis with PR review workflows:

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

The visual comparison flow enables regression detection through branch comparison:

```
PR Tests → Results A
                    ↘
                     Compare → Regression Detection
                    ↗
Main Tests → Results B
```

## Extension Points

### 1. Custom Test Reporters

The architecture supports custom Playwright reporters for specialized metrics collection:

```javascript
// custom-reporter.js
class CustomReporter {
  onBegin(config, suite) {
    console.log(`Starting ${suite.allTests().length} tests`);
  }
  
  onTestEnd(test, result) {
    // Custom processing for each test result
  }
  
  onEnd(result) {
    // Generate custom metrics for dashboard integration
  }
}

module.exports = CustomReporter;
```

Integration with the configuration:

```javascript
// playwright.config.js
reporter: [
  ['./custom-reporter.js'],
  ['json', { outputFile: 'playwright-metrics.json' }]
]
```

### 2. Custom Lint Rules

Project-specific ESLint rules can be integrated to enforce team standards:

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

The dashboard generator supports extensions for project-specific visualizations:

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

Custom artifact processors enable integration with non-standard test frameworks:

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

The composite action architecture provides several advantages over container-based approaches. The action runs directly on the runner without Docker overhead, maintaining full access to the GitHub context and environment variables. Each step remains visible in logs, facilitating debugging and troubleshooting. The architecture supports flexible composition with other GitHub Actions.

### Performance Considerations

Performance optimization focuses on three key areas:

**Parallel Execution**: The architecture supports simultaneous execution of lint and test phases when appropriate. Job matrices enable test sharding for large suites.

**Caching Strategy**: The action leverages GitHub's caching mechanisms for Node modules through `actions/setup-node`, Playwright browser binaries, and build artifacts to minimize redundant downloads.

**Resource Usage**: The flowchart generation typically consumes approximately 100MB of RAM, while dashboard building requires around 50MB. Standard execution completes within 2-5 minutes for typical test suites.

### Security Model

The security model implements principle of least privilege:

**Token Scopes**: The action requires read access to repository content and write access to pull requests and Pages. No access to secrets or variables is needed for standard operation.

**Artifact Isolation**: Each workflow run maintains a unique artifact namespace preventing cross-PR data leakage. Artifacts expire according to the configured retention policy.

### Error Handling

The action implements graceful error handling to ensure maximum value delivery even when components fail:

**Non-blocking Failures**: Lint or test failures do not prevent dashboard generation. Missing artifacts are handled gracefully with appropriate fallbacks. Network errors trigger automatic retries with exponential backoff.

**Graceful Degradation**: When optional components fail, the system continues with reduced functionality. Missing flowcharts do not prevent dashboard generation. Absence of main branch results produces single-branch reports. Disabled GitHub Pages falls back to local artifact storage.

## Debugging

### Enable Debug Logging

Verbose logging assists in troubleshooting complex issues:

```yaml
env:
  ACTIONS_STEP_DEBUG: true
  ACTIONS_RUNNER_DEBUG: true
```

### Common Issues

**No PR Comments**: Verify `pull-requests: write` permission is granted. Confirm PR context exists in the workflow trigger. Check that the GitHub token has appropriate scope.

**Missing Artifacts**: Ensure artifact names match between upload and download steps. Verify paths are correct for both operations. Confirm previous jobs completed successfully.

**Flowchart Generation Fails**: Check mermaid-cli installation completed successfully. Verify puppeteer dependencies are available. Ensure adequate disk space for temporary files.

### Diagnostic Commands

Include diagnostic steps in your workflow for troubleshooting:

```yaml
- name: Debug environment
  if: failure()
  run: |
    echo "Current directory: $(pwd)"
    echo "Directory contents:"
    ls -la
    echo "Artifacts directory:"
    ls -la artifacts/ || echo "No artifacts directory"
    echo "Node version: $(node --version)"
    echo "NPM version: $(npm --version)"
```