# Troubleshooting Guide

This guide helps resolve common issues with the GUI-Based Testing Code Review action.

## Table of Contents

- [[Common Issues](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#common-issues)](#common-issues)
- [[Error Messages](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#error-messages)](#error-messages)
- [[Performance Issues](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#performance-issues)](#performance-issues)
- [[Integration Problems](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#integration-problems)](#integration-problems)
- [[Debug Techniques](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#debug-techniques)](#debug-techniques)
- [[FAQ](https://claude.ai/chat/a91c2083-525c-460e-a45b-8019e3329882#faq)](#faq)

## Common Issues

### 1. No PR Comment Appears

**Symptoms:**
- Action succeeds but no comment on PR
- Dashboard generates but no summary

**Solutions:**

```yaml
# Check permissions
permissions:
  pull-requests: write  # Required for comments

# Verify PR context
- name: Debug PR context
  run: |
    echo "Event: ${{ github.event_name }}"
    echo "PR Number: ${{ github.event.pull_request.number }}"

# Ensure token has access
with:
  github-token: ${{ secrets.GITHUB_TOKEN }}  # or PAT
```

**Common Causes:**
- Missing `pull-requests: write` permission
- Running on `push` instead of `pull_request` event
- Token lacks required scopes
- PR comes from a fork (limited permissions)

### 2. Visual Comparison Not Working

**Symptoms:**
- Only PR results shown
- No main branch comparison
- "Main branch checkout failed" error

**Solutions:**

```yaml
# 1. Enable fetch-depth
- uses: actions/checkout@v4
  with:
    fetch-depth: 0  # REQUIRED for comparison

# 2. Verify main branch name
with:
  main-branch: 'master'  # If not using 'main'

# 3. Check key test file exists
with:
  key-test-file: 'tests/smoke.spec.ts'  # Must exist on main
```

**Debug Steps:**
```bash
# Add debug step
- name: Debug branches
  run: |
    git branch -a
    git log --oneline -10
    ls -la tests/
```

### 3. Dashboard Not Deploying to Pages

**Symptoms:**
- "Error: No artifacts named github-pages found"
- Pages URL not available
- 404 on dashboard link

**Solutions:**

```yaml
# 1. Enable GitHub Pages in repo settings
# Settings → Pages → Source: GitHub Actions

# 2. Add required permissions
permissions:
  contents: read
  pages: write
  id-token: write

# 3. Add environment
environment:
  name: github-pages
  url: ${{ steps.review.outputs.dashboard-url }}

# 4. Ensure Pages is enabled
with:
  enable-github-pages: 'true'  # Default, but check
```

### 4. Playwright Tests Not Found

**Symptoms:**
- "No tests found"
- 0 tests executed
- Empty test results

**Solutions:**

```yaml
# 1. Check test file pattern
with:
  test-files: 'e2e/**/*.spec.ts'  # Adjust to your structure

# 2. Verify playwright.config.js
testDir: './tests',  # Must match your structure

# 3. Debug test discovery
- name: Debug tests
  run: |
    find . -name "*.spec.ts" -o -name "*.spec.js"
    npx playwright test --list
```

### 5. ESLint/Prettier Not Running

**Symptoms:**
- No lint results in dashboard
- Reviewdog comments missing
- "ESLint not found" errors

**Solutions:**

```bash
# 1. Ensure dependencies installed
{
  "devDependencies": {
    "eslint": "^8.0.0",
    "prettier": "^3.3.2",
    "@typescript-eslint/parser": "^8.35.0",
    "@typescript-eslint/eslint-plugin": "^8.35.0"
  }
}

# 2. Check config files exist
.eslintrc.json or eslint.config.js
.prettierrc or prettier.config.js

# 3. Force lint execution
with:
  mode: 'full'
  enable-lint: 'true'
```

## Error Messages

### "Cannot find module 'marked'"

**Cause:** Dashboard generation dependency missing

**Fix:**
```yaml
with:
  extra-npm-dependencies: 'marked@15.0.12'
```

### "reviewdog: command not found"

**Cause:** Running outside GitHub Actions environment

**Fix:** This is normal in local testing. Reviewdog only works in GitHub Actions.

### "Artifact not found: playwright-summary-pr.json"

**Cause:** Test phase failed or was skipped

**Fix:**
```yaml
# Ensure tests run even if lint fails
- uses: DigitalProductInnovationAndDevelopment/Code-Reviews-of-GUI-Tests@v1
  continue-on-error: true  # Let dashboard generate anyway
```

### "ENOSPC: System limit for number of file watchers reached"

**Cause:** Linux file watcher limit

**Fix:**
```yaml
# Increase watchers limit
- name: Increase watchers
  run: echo fs.inotify.max_user_watches=524288 | sudo tee -a /etc/sysctl.conf && sudo sysctl -p
```

## Performance Issues

### Slow Test Execution

**Solutions:**

1. **Enable Caching:**
```yaml
- uses: actions/setup-node@v4
  with:
    cache: 'npm'

- name: Cache Playwright Browsers
  uses: actions/cache@v3
  with:
    path: ~/.cache/ms-playwright
    key: ${{ runner.os }}-playwright-${{ hashFiles('**/package-lock.json') }}
```

2. **Run Tests in Parallel:**
```yaml
# In playwright.config.js
workers: process.env.CI ? 2 : undefined,
```

3. **Use Larger Runners:**
```yaml
runs-on: ubuntu-latest-4-cores  # or self-hosted
```

### Dashboard Generation Timeout

**Cause:** Large test suites generating huge flowcharts

**Solutions:**
```yaml
# 1. Increase timeout
- uses: DigitalProductInnovationAndDevelopment/Code-Reviews-of-GUI-Tests@v1
  timeout-minutes: 30

# 2. Limit flowchart size
# Modify generate-flowchart.js to limit nodes
```

### Out of Memory Errors

**Symptoms:** "JavaScript heap out of memory"

**Fix:**
```yaml
- name: Increase Node memory
  run: echo "NODE_OPTIONS=--max-old-space-size=4096" >> $GITHUB_ENV
```

## Integration Problems

### Fork PR Limitations

**Issue:** PRs from forks have limited permissions

**Workaround:**
```yaml
# Use pull_request_target (carefully!)
on:
  pull_request_target:
    types: [opened, synchronize]

# Or use two workflows
# 1. Test workflow (pull_request)
# 2. Comment workflow (workflow_run)
```

### Monorepo Issues

**Problem:** Multiple package.json files

**Solution:**
```yaml
# Run from specific directory
- uses: DigitalProductInnovationAndDevelopment/Code-Reviews-of-GUI-Tests@v1
  with:
    working-directory: packages/web
```

### Custom Reporters Conflict

**Issue:** Custom Playwright reporters interfere

**Fix:**
```javascript
// playwright.config.js
reporter: process.env.CI ? [
  ['json', { outputFile: 'playwright-metrics.json' }],
  ['html', { outputFolder: 'playwright-report' }]
] : 'list'
```

## Debug Techniques

### Enable Verbose Logging

```yaml
env:
  ACTIONS_STEP_DEBUG: true
  DEBUG: 'pw:*'  # Playwright debug
  
- name: Debug environment
  run: |
    echo "=== Environment ==="
    env | sort
    echo "=== GitHub Context ==="
    echo '${{ toJSON(github) }}'
```

### Check Intermediate Outputs

```yaml
- name: Debug artifacts
  if: always()
  run: |
    echo "=== Artifacts directory ==="
    find artifacts -type f -name "*.json" -exec echo {} \; -exec head -20 {} \;
    echo "=== Playwright report ==="
    ls -la playwright-report/ || echo "No report"
```

### Manual Dashboard Generation

```bash
# Run locally for testing
mkdir -p artifacts
echo '{"total":5,"passed":4,"failed":1}' > artifacts/playwright-summary-pr.json
node scripts/generate-webpage.js
open artifacts/web-report/index.html
```

## FAQ

### Q: Can I use this with Jest/Cypress/other frameworks?

**A:** Not directly, but you can:
1. Generate compatible JSON output from your framework
2. Use `dashboard-only` mode with custom artifacts

### Q: How do I disable specific features?

**A:** Use the enable flags:
```yaml
with:
  enable-lint: 'false'        # Skip ESLint/Prettier
  enable-dashboard: 'false'   # Skip dashboard
  enable-pr-comments: 'false' # Skip PR comments
```

### Q: Can I customize the dashboard styling?

**A:** Yes, fork the repo and modify `scripts/generate-webpage.js`

### Q: Why are my screenshots not showing?

**A:** Check Playwright config:
```javascript
use: {
  screenshot: 'on',  // or 'only-on-failure'
}
```

### Q: How do I run this locally?

**A:** You can test components:
```bash
# Test lint
node scripts/lint.js

# Test flowchart
npx playwright test --reporter=json
node scripts/generate-flowchart.js

# Test dashboard
node scripts/generate-webpage.js
```

### Q: Is there a size limit for artifacts?

**A:** GitHub limits:
- Individual files: 25MB
- Total artifacts: 500MB per workflow run
- Retention: 90 days maximum

### Getting Help

1. **Check logs** - Enable debug mode first
2. **Search issues** - Common problems often already solved
3. **Minimal reproduction** - Create simple test case
4. **Ask in Discussions** - Community help available

### Reporting Bugs

Include:
- Action version used
- Relevant workflow YAML
- Error messages/logs
- Expected vs actual behavior