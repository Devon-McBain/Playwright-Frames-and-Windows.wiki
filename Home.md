# Playwright Frames and Windows

Welcome to the comprehensive Wiki for the **Playwright Frames and Windows** test suite. This project demonstrates enterprise-grade automation patterns for testing complex browser interactions including iframes, nested frames, cross-origin frames, new tabs, and popup windows using the Playwright framework.

## 📋 Quick Navigation

### Getting Started
- **[Setup & Installation](./1-Setup-Installation.md)** – Prerequisites, environment setup, and first run
- **[Quick Start Commands](./1-Setup-Installation.md#quick-start-commands)** – Common npm scripts and how to use them
- **[Project Structure](./2-Project-Structure.md)** – Directory layout and file organization

### Core Architecture & Design
- **[Architecture Overview](./3-Architecture.md)** – System design, component interactions, and data flow
- **[Design Conventions](./3-Architecture.md#design-conventions)** – Code standards, naming patterns, and best practices
- **[Technology Stack](./3-Architecture.md#technology-stack)** – Dependencies and their roles

### Test Implementation
- **[Test Strategy](./4-Test-Strategy.md)** – Test coverage, naming, and organization philosophy
- **[Playwright Framework Guide](./5-Playwright-Framework.md)** – Core Playwright APIs and patterns used
- **[Page Objects](./6-Page-Objects.md)** – How page objects are structured and used
- **[Fixtures & Setup](./7-Fixtures-Setup.md)** – Custom fixtures and test initialization

### Configuration & Execution
- **[Playwright Configuration](./8-Configuration.md)** – `playwright.config.ts` deep-dive
- **[TypeScript Configuration](./8-Configuration.md#typescript-configuration)** – `tsconfig.json` settings
- **[Running Tests](./9-Running-Tests.md)** – All test execution patterns and options

### Advanced Topics
- **[Frames Deep Dive](./10-Frames-Deep-Dive.md)** – Same-origin, nested, cross-origin iframe handling
- **[Windows & Contexts](./11-Windows-Contexts.md)** – New tabs, popups, and browser context management
- **[CI/CD Integration](./12-CI-CD.md)** – GitHub Actions, Docker, and continuous integration
- **[Troubleshooting](./13-Troubleshooting.md)** – Common issues and solutions
- **[Development Workflow](./14-Development-Workflow.md)** – Pull request process and development patterns

## 🎯 What This Project Does

This is an **enterprise-style test suite** for the [PlayLab sandbox](https://playwrightlab.github.io/), an interactive Playwright learning environment. The project demonstrates:

1. **Frame Automation** – Interacting with form elements inside single-origin iframes, navigating nested frame hierarchies, and reading content from cross-origin frames
2. **Window Management** – Opening and interacting with new tabs and popup windows
3. **Page Objects & Fixtures** – Labeled, semantic components that make tests readable and maintainable
4. **Enterprise Patterns** – CI/CD integration, configuration management, and professional test organization

## 🏗️ Project at a Glance
```bash
DevOps & Configuration ├── playwright.config.ts ← Test execution, retries, reporters, timeouts ├── tsconfig.json ← TypeScript compilation settings ├── package.json ← Dependencies & scripts └── .github/workflows/ ← CI/CD (if configured)

Test Suites ├── e2e/frames.spec.ts ← Same-origin, nested, and cross-origin frame tests └── e2e/windows.spec.ts ← New tab and popup window tests

Infrastructure ├── e2e/fixtures/test.ts ← Custom test fixture extending @playwright/test └── e2e/pages/ ← Page objects for semantic test code ├── playlab-home.ts ← Main navigation and frame/window entry points ├── iframe-form.ts ← Form interaction abstraction └── login-page.ts ← Secondary destination for new tabs/popups
```


## 🚀 Quick Start

**For existing team members:**
```bash
npm install
npx playwright install --with-deps chromium
npm test
```
<html><body>
<!--StartFragment--><p><strong>For new developers:</strong></p>
<ol>
<li node="[object Object]">Read <strong><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/1-Setup-Installation.md" target="_blank" rel="noopener noreferrer">Setup &amp; Installation</a></strong> – 5 min</li>
<li node="[object Object]">Read <strong><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/2-Project-Structure.md" target="_blank" rel="noopener noreferrer">Project Structure</a></strong> – 3 min</li>
<li node="[object Object]">Read <strong><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/3-Architecture.md" target="_blank" rel="noopener noreferrer">Architecture Overview</a></strong> – 10 min</li>
<li node="[object Object]">Run <code node="[object Object]">npm test</code> and review <strong><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/4-Test-Strategy.md" target="_blank" rel="noopener noreferrer">Test Strategy</a></strong> – 5 min</li>
<li node="[object Object]">Pick a test, trace through <strong><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/6-Page-Objects.md" target="_blank" rel="noopener noreferrer">Page Objects</a></strong> – 10 min</li>
</ol>
<h2>📚 Understanding the Project by Role</h2>
<h3><strong>QA Engineer / Test Developer</strong></h3>
<p>Start with:</p>
<ol>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/1-Setup-Installation.md" target="_blank" rel="noopener noreferrer">Setup &amp; Installation</a></li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/4-Test-Strategy.md" target="_blank" rel="noopener noreferrer">Test Strategy</a></li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/6-Page-Objects.md" target="_blank" rel="noopener noreferrer">Page Objects</a></li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/9-Running-Tests.md" target="_blank" rel="noopener noreferrer">Running Tests</a></li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/10-Frames-Deep-Dive.md" target="_blank" rel="noopener noreferrer">Frames Deep Dive</a></li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/11-Windows-Contexts.md" target="_blank" rel="noopener noreferrer">Windows &amp; Contexts</a></li>
</ol>
<p>Then explore individual tests and modify page objects as needed.</p>
<h3><strong>DevOps / CI Engineer</strong></h3>
<p>Start with:</p>
<ol>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/1-Setup-Installation.md" target="_blank" rel="noopener noreferrer">Setup &amp; Installation</a></li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/8-Configuration.md" target="_blank" rel="noopener noreferrer">Playwright Configuration</a></li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/12-CI-CD.md" target="_blank" rel="noopener noreferrer">CI/CD Integration</a></li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/13-Troubleshooting.md" target="_blank" rel="noopener noreferrer">Troubleshooting</a></li>
</ol>
<p>Focus on configuration, environment setup, and test execution patterns.</p>
<h3><strong>Tech Lead / Architect</strong></h3>
<p>Start with:</p>
<ol>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/3-Architecture.md" target="_blank" rel="noopener noreferrer">Architecture Overview</a></li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/3-Architecture.md#design-conventions" target="_blank" rel="noopener noreferrer">Design Conventions</a></li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/4-Test-Strategy.md" target="_blank" rel="noopener noreferrer">Test Strategy</a></li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/5-Playwright-Framework.md" target="_blank" rel="noopener noreferrer">Playwright Framework Guide</a></li>
</ol>
<p>Review design decisions, architectural patterns, and extension points.</p>
<h3><strong>New Team Member (Full Path)</strong></h3>
<ol>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/1-Setup-Installation.md#quick-start-commands" target="_blank" rel="noopener noreferrer">Quick Start Commands</a> – 2 min</li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/2-Project-Structure.md" target="_blank" rel="noopener noreferrer">Project Structure</a> – 5 min</li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/3-Architecture.md" target="_blank" rel="noopener noreferrer">Architecture Overview</a> – 15 min</li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/4-Test-Strategy.md" target="_blank" rel="noopener noreferrer">Test Strategy</a> – 10 min</li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/5-Playwright-Framework.md" target="_blank" rel="noopener noreferrer">Playwright Framework Guide</a> – 20 min</li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/6-Page-Objects.md" target="_blank" rel="noopener noreferrer">Page Objects</a> – 15 min</li>
<li node="[object Object]">Run tests and trace through code – 30 min</li>
<li node="[object Object]"><a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/14-Development-Workflow.md" target="_blank" rel="noopener noreferrer">Development Workflow</a> – 10 min</li>
</ol>
<h2>🔑 Key Concepts</h2>

Concept | Page | What It Is
-- | -- | --
Page Object | Page Objects | A class that encapsulates selectors and interactions for a page or component
Fixture | Fixtures & Setup | A reusable test dependency (e.g., pre-configured page objects) injected per test
FrameLocator | Frames Deep Dive | Playwright API for scoping selectors inside iframes
Context | Windows & Contexts | A browser session with isolated cookies, local storage, and pages
Popup | Windows & Contexts | A new page opened by window.open() in the same context
Test Project | Playwright Configuration | A browser/device configuration for running the full test suite


<h2>🆘 Getting Help</h2>
<ul>
<li node="[object Object]"><strong>Test won't run?</strong> → <a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/13-Troubleshooting.md" target="_blank" rel="noopener noreferrer">Troubleshooting</a></li>
<li node="[object Object]"><strong>Don't understand a test?</strong> → <a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/4-Test-Strategy.md" target="_blank" rel="noopener noreferrer">Test Strategy</a> + <a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/5-Playwright-Framework.md" target="_blank" rel="noopener noreferrer">Playwright Framework Guide</a></li>
<li node="[object Object]"><strong>Need to add a test?</strong> → <a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/14-Development-Workflow.md" target="_blank" rel="noopener noreferrer">Development Workflow</a></li>
<li node="[object Object]"><strong>Frame selector timing out?</strong> → <a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/10-Frames-Deep-Dive.md#troubleshooting" target="_blank" rel="noopener noreferrer">Frames Deep Dive</a></li>
<li node="[object Object]"><strong>Popup not detected?</strong> → <a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/11-Windows-Contexts.md#popup-handling" target="_blank" rel="noopener noreferrer">Windows &amp; Contexts</a></li>
<li node="[object Object]"><strong>CI is failing?</strong> → <a href="https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/12-CI-CD.md" target="_blank" rel="noopener noreferrer">CI/CD Integration</a></li>
</ul>
<h2>📖 Document Conventions</h2>
<p>Throughout this Wiki:</p>
<ul>
<li node="[object Object]"><strong>Code blocks</strong> show actual file contents or example commands</li>
<li node="[object Object]"><strong>Bold text</strong> highlights key terms defined in the glossary</li>
<li node="[object Object]"><strong>Links</strong> point to related sections for deeper understanding</li>
<li node="[object Object]"><strong>Examples</strong> use real selectors and test data from this project</li>
<li node="[object Object]"><strong>⚠️ Warnings</strong> flag common mistakes and gotchas</li>
</ul>
<hr>
<p><strong>Last updated:</strong> 2026<br>
<strong>Project version:</strong> 1.0.0<br>
<strong>Playwright version:</strong> 1.52.0</p><!--EndFragment-->
</body>
</html>For new developers:

    Read [Setup & Installation](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/1-Setup-Installation.md) – 5 min
    Read [Project Structure](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/2-Project-Structure.md) – 3 min
    Read [Architecture Overview](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/3-Architecture.md) – 10 min
    Run npm test and review [Test Strategy](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/4-Test-Strategy.md) – 5 min
    Pick a test, trace through [Page Objects](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/6-Page-Objects.md) – 10 min

📚 Understanding the Project by Role
QA Engineer / Test Developer

Start with:

    [Setup & Installation](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/1-Setup-Installation.md)
    [Test Strategy](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/4-Test-Strategy.md)
    [Page Objects](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/6-Page-Objects.md)
    [Running Tests](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/9-Running-Tests.md)
    [Frames Deep Dive](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/10-Frames-Deep-Dive.md)
    [Windows & Contexts](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/11-Windows-Contexts.md)

Then explore individual tests and modify page objects as needed.
DevOps / CI Engineer

Start with:

    [Setup & Installation](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/1-Setup-Installation.md)
    [Playwright Configuration](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/8-Configuration.md)
    [CI/CD Integration](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/12-CI-CD.md)
    [Troubleshooting](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/13-Troubleshooting.md)

Focus on configuration, environment setup, and test execution patterns.
Tech Lead / Architect

Start with:

    [Architecture Overview](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/3-Architecture.md)
    [Design Conventions](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/3-Architecture.md#design-conventions)
    [Test Strategy](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/4-Test-Strategy.md)
    [Playwright Framework Guide](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/5-Playwright-Framework.md)

Review design decisions, architectural patterns, and extension points.
New Team Member (Full Path)

    [Quick Start Commands](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/1-Setup-Installation.md#quick-start-commands) – 2 min
    [Project Structure](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/2-Project-Structure.md) – 5 min
    [Architecture Overview](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/3-Architecture.md) – 15 min
    [Test Strategy](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/4-Test-Strategy.md) – 10 min
    [Playwright Framework Guide](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/5-Playwright-Framework.md) – 20 min
    [Page Objects](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/6-Page-Objects.md) – 15 min
    Run tests and trace through code – 30 min
    [Development Workflow](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/14-Development-Workflow.md) – 10 min

🔑 Key Concepts
Concept	Page	What It Is
Page Object	[Page Objects](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/6-Page-Objects.md)	A class that encapsulates selectors and interactions for a page or component
Fixture	[Fixtures & Setup](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/7-Fixtures-Setup.md)	A reusable test dependency (e.g., pre-configured page objects) injected per test
FrameLocator	[Frames Deep Dive](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/10-Frames-Deep-Dive.md)	Playwright API for scoping selectors inside iframes
Context	[Windows & Contexts](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/11-Windows-Contexts.md)	A browser session with isolated cookies, local storage, and pages
Popup	[Windows & Contexts](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/11-Windows-Contexts.md)	A new page opened by window.open() in the same context
Test Project	[Playwright Configuration](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/8-Configuration.md)	A browser/device configuration for running the full test suite
✅ Test Coverage Summary
Area	Tests	Details
Same-Origin Frames	1	Form entry, selection, checkbox state, submission, result text
Nested Frames	1	Frame hierarchy traversal from outer to inner frame
Cross-Origin Frames	1	Content access via FrameLocator without DOM access from Node.js
New Tabs	1	Navigation, URL verification, element interaction
Popup Windows	1	Window.open() handling, context isolation, page assertion

All tests use data-testid selectors (not CSS) and assert business-visible behavior rather than implementation details.
🔗 Important Files Quick Reference
File	Purpose	Lines
playwright.config.ts	Test execution config, timeouts, reporters	21
e2e/fixtures/test.ts	Custom test base with page objects	18
e2e/pages/playlab-home.ts	Entry point navigation & frame locators	42
e2e/pages/iframe-form.ts	Form interaction abstraction	27
e2e/pages/login-page.ts	Secondary destination validation	10
e2e/frames.spec.ts	3 frame tests (same-origin, nested, cross-origin)	39
e2e/windows.spec.ts	2 window tests (new tab, popup)	31
🆘 Getting Help

    Test won't run? → [Troubleshooting](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/13-Troubleshooting.md)
    Don't understand a test? → [Test Strategy](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/4-Test-Strategy.md) + [Playwright Framework Guide](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/5-Playwright-Framework.md)
    Need to add a test? → [Development Workflow](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/14-Development-Workflow.md)
    Frame selector timing out? → [Frames Deep Dive](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/10-Frames-Deep-Dive.md#troubleshooting)
    Popup not detected? → [Windows & Contexts](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/11-Windows-Contexts.md#popup-handling)
    CI is failing? → [CI/CD Integration](https://github.com/Devon-McBain/Playwright-Frames-and-Windows/edit/main/12-CI-CD.md)

📖 Document Conventions

Throughout this Wiki:

    Code blocks show actual file contents or example commands
    Bold text highlights key terms defined in the glossary
    Links point to related sections for deeper understanding
    Examples use real selectors and test data from this project
    ⚠️ Warnings flag common mistakes and gotchas

Last updated: 2026
Project version: 1.0.0
Playwright version: 1.52.0
