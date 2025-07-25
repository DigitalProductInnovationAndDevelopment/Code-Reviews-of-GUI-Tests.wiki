# Academic Context & References

This page provides the academic background, research context, and references for the GUI-Based Testing Code Review GitHub Action project.

## Project Origin

### Course Information

- **Course**: Digital Product Innovation and Development Seminar
- **Institution**: Technical University of Munich (TUM), Germany
- **Semester**: Summer 2025
- **Submission Date**: August 6, 2025
- **Academic Supervisor**: Prof. Andrea Stocco, Florian Angermeir (PhD Student, fortiss)
- **Industry Stakeholder**: Andreas Bauer (Blekinge Institute of Technology, Sweden)

### Project Motivation

This project emerged from the observation that GUI-based testing artifacts are poorly integrated into the GitHub code review process. While developers have rich tools for reviewing code changes, understanding what GUI tests actually verify often requires running tests locally, creating friction in the review process.

## Research Background

### Literature Review

The project builds upon several key research areas:

#### 1. GUI Testing Challenges

Research has shown that GUI tests are particularly challenging to review because:
- Visual changes are difficult to describe in text
- Test intentions may not be clear from code alone
- Execution context is lost in static code review

#### 2. Code Review Effectiveness

Studies on code review effectiveness highlight:
- Visual information improves defect detection rates
- Contextual information reduces review time
- Automated checks allow reviewers to focus on logic

#### 3. CI/CD Integration

Modern software development practices emphasize:
- Shift-left testing approaches
- Continuous feedback loops
- Developer experience optimization

### Related Work

#### "Code review guidelines for GUI-based testing artifacts"
*Bauer et al. (2023)*

Key findings:
- Reviewers spend 40% more time understanding GUI tests vs unit tests
- Visual context reduces review time by up to 60%
- Automated checks improve review consistency

#### "When GUI-based Testing Meets Code Reviews"
*Bauer et al. (unpublished)*

Contributions:
- Taxonomy of GUI test review challenges
- Framework for visual test documentation
- Guidelines for effective GUI test reviews

#### "Integrated Visual Software Analytics on the GitHub Platform"
*Scheibel et al. (2024)*

Relevant insights:
- GitHub Actions as a platform for visual analytics
- Integration patterns for third-party visualizations
- Performance considerations for large-scale adoption

## Problem Analysis

### Identified Pain Points

Through stakeholder interviews and literature review, we identified:

1. **Information Gap**
   - Reviewers lack visual context
   - Test purpose unclear from code
   - Changes in test behavior not visible

2. **Process Inefficiency**
   - Manual test execution required
   - Context switching between tools
   - Delayed feedback cycles

3. **Quality Concerns**
   - Visual regressions missed
   - Test coverage unclear
   - Review standards inconsistent

## Solution Design

### Design Principles

1. **Seamless Integration**
   - Zero configuration for basic use
   - Respects existing workflows
   - Progressive enhancement approach

2. **Visual First**
   - Screenshots and comparisons prominent
   - Interactive dashboards over static reports
   - Mobile-friendly visualizations

3. **Developer Experience**
   - Fast feedback loops
   - Clear error messages
   - Extensible architecture

### Technical Decisions

#### Why GitHub Actions?

- Native platform integration
- No external services required
- Leverages existing permissions model
- Free for open source projects

#### Why Playwright?

- Modern testing framework
- Built-in screenshot capabilities
- Strong TypeScript support
- Active community

#### Why Composite Action?

- No Docker overhead
- Better debugging experience
- Easier to extend
- Faster execution

### Innovation Points

1. **Modular Architecture**
   - Separable components
   - Integration with existing CI/CD
   - Flexible deployment options

2. **Visual Comparison**
   - Automatic PR vs main testing
   - Side-by-side result display
   - Regression detection

3. **Smart Dashboards**
   - Responsive design
   - Interactive elements
   - Accessibility compliant

## Project Team

### Team Members

#### Alice Mota

#### Amarilda Memushaj

#### Baris Arslan(CI/CD)

#### Kalp Aghada(Project Manager)

#### Xiaomin Qiu

### Stakeholder

#### Andreas Bauer
- **Institution**: Blekinge Institute of Technology, Sweden

## References

1. Bauer, A., Elsner, D., Braun, S., Cabrera, O., & Pretschner, A. (2023). **Code review guidelines for GUI-based testing artifacts**. *Information and Software Technology*, 163, 107281.

2. Bauer, A., et al. (2024). **When GUI-based Testing Meets Code Reviews** [Unpublished manuscript]. Department of Software Engineering, Blekinge Institute of Technology.

3. Scheibel, W., Döllner, J., & Trapp, M. (2024). **Integrated Visual Software Analytics on the GitHub Platform**. *Computers*, 13(2), 33.


### Standards and Guidelines

8. **GitHub Actions Documentation**. (2024). GitHub, Inc. https://docs.github.com/actions

9. **Playwright Documentation**. (2024). Microsoft Corporation. https://playwright.dev

10. **Web Content Accessibility Guidelines (WCAG) 2.1**. (2018). W3C. https://www.w3.org/WAI/WCAG21/

## Future Research

### Potential Extensions

1. **Multi-Framework Support**
   - Adapt to Cypress, Selenium, Puppeteer
   - Framework-agnostic artifact format
   - Universal dashboard components

2. **AI-Powered Insights**
   - Automatic change detection
   - Suggested review focus areas
   - Anomaly detection in test results

3. **Performance Analytics**
   - Test execution trends
   - Flakiness detection
   - Resource usage optimization

### Research Questions

1. How does visual context impact review quality for different types of GUI tests?
2. What is the optimal amount of visual information to prevent cognitive overload?
3. How can we automatically identify the most relevant screenshots for review?
4. What metrics best predict GUI test maintainability?


---

*This project represents the intersection of academic research and practical software engineering, demonstrating how theoretical insights can be transformed into tools that improve developer productivity and software quality.*