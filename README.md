<div align="center">

# 🧪 Nation QA

### Automated Cross-Browser End-to-End QA Suite for [nation.dev](https://nation.dev)

A maintainable Playwright test suite built with **TypeScript**, the **Page Object Model**, reusable **storageState** sessions, and automated **GitHub Actions CI** — covering authentication, onboarding, profile validation, accessibility, and core regressions across **Chromium** and **WebKit**.

<sub>Built during my **IT & DevOps internship (LIA) at nation.dev** (2026).</sub>

<p>
  <img alt="Playwright" src="https://img.shields.io/badge/Playwright-%5E1.63.0-2EAD33?style=flat-square&logo=playwright&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-E2E_Suite-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="Browsers" src="https://img.shields.io/badge/Browsers-Chromium_%7C_WebKit-0f172a?style=flat-square" />
  <img alt="Test Files" src="https://img.shields.io/badge/Test_Specs-19_files-10b981?style=flat-square" />
  <img alt="GitHub Actions" src="https://img.shields.io/badge/CI-GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
  <img alt="dotenv" src="https://img.shields.io/badge/Config-dotenv-ECD53F?style=flat-square&logo=dotenv&logoColor=0f172a" />
</p>

<p>
  <a href="https://nation.dev"><strong>🌐 Target App</strong></a> •
  <a href="#-test-coverage">Coverage</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-playwright-projects">Projects</a> •
  <a href="#-engineering-workflow--outcomes">Workflow</a> •
  <a href="#-security--data-hygiene">Security</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-project-structure">Structure</a>
</p>

</div>

---

## ✨ Overview

| Area | Details |
| :--- | :--- |
| **Target Environment** | [`https://nation.dev`](https://nation.dev) — tested live against real user flows |
| **Cross-Browser Coverage** | **Chromium** (Desktop Chrome) and **WebKit** (Desktop Safari) across **11 Playwright projects** |
| **Architecture** | Page Object Model (`LoginPage`, `ProfilePage`) with shared `storageState` auth (`playwright-auth/user.json`) |
| **Execution Strategy** | Sequential (`workers: 1`, `fullyParallel: false`) to prevent race conditions on the shared test account |
| **CI & Reporting** | GitHub Actions workflow on `main`/`master` with `retries: 2`, `trace: 'on-first-retry'`, and 30-day HTML report artifacts |

---

## 🧩 Test Coverage

| Suite | Files | What It Verifies |
| :--- | :--- | :--- |
| **🔐 Authentication** | `login.spec.ts`, `logout.spec.ts`, `register.spec.ts`, `session-resilience.spec.ts` | Sign-in and sign-out flows; required fields, malformed emails, and mismatched passwords rejected without creating accounts; unauthenticated redirects from protected routes; session persistence across reloads, protected navigation, and new tabs. |
| **🧭 Onboarding** | `onboarding-flow.spec.ts` | Verifies each profile onboarding section renders cleanly without persisting mutations. |
| **👤 Profile Validation** | `salary-*.spec.ts`, `birthday-*.spec.ts`, `future-birthday.spec.ts` | Boundary & negative testing for compensation (`0`, negative values, decimals, overflow) and date of birth (saved selection persistence, no future years beyond current calendar year, historical reload persistence) with automatic state restoration. |
| **🔄 Core Regressions** | `smoke.spec.ts`, `navigation.spec.ts`, `session-persistence.spec.ts` | Application health smoke check, cross-page navigation integrity, and authenticated session persistence after reload. |
| **📰 Feed & Jobs** | `home.feed.spec.ts`, `jobs.spec.ts` | Feed filter rendering and jobs tab state transitions without mutating account data or submitting applications. |
| **📱 Mobile & A11y** | `mobile-accessibility.spec.ts` | Accessible sign-in labels with zero horizontal overflow, mobile sidebar primary navigation routes, and keyboard-operable jobs tabs. |

---

## 🏗️ Architecture

```mermaid
flowchart LR
  subgraph CI["Local / GitHub Actions CI"]
    Env[".env / GitHub Secrets\nTEST_EMAIL & TEST_PASSWORD"]
    Setup["setup project\n(auth.setup.ts)"]
    State["Shared Session\nplaywright-auth/user.json"]
  end

  subgraph Suites["Playwright Projects (workers: 1)"]
    Auth["Isolated Auth Projects\nlogin · register · session · logout\n(Chromium & WebKit)"]
    App["Authenticated Projects\nonboarding · profile · regression\n(Chromium & WebKit)"]
  end

  subgraph Target["nation.dev"]
    Web["Web App & Auth Flows\n(/signin · /home · /profile)"]
  end

  subgraph Output["Artifacts"]
    Report["HTML Report\n(playwright-report/)"]
    Trace["Trace Viewer\n(on-first-retry)"]
  end

  Env --> Setup
  Env --> Auth
  Setup --> State
  State --> App
  Auth --> Web
  App --> Web
  Auth --> Report
  App --> Report
  App --> Trace
```

---

## 🌐 Playwright Projects

Configured in [`playwright.config.ts`](./playwright.config.ts):

| Project | Browser | Scope |
| :--- | :--- | :--- |
| `setup` | Desktop Chrome | Authenticates once and writes `playwright-auth/user.json` |
| `chromium` | Desktop Chrome | All non-auth specs (`onboarding`, `profile`, `regression`), reusing `storageState` |
| `webkit` | Desktop Safari | All non-auth specs (`onboarding`, `profile`, `regression`), reusing `storageState` |
| `chromium-auth` / `webkit-auth` | Chrome / Safari | `tests/auth/login.spec.ts` |
| `chromium-register` / `webkit-register` | Chrome / Safari | `tests/auth/register.spec.ts` |
| `chromium-session` / `webkit-session` | Chrome / Safari | `tests/auth/session-resilience.spec.ts` |
| `chromium-logout` / `webkit-logout` | Chrome / Safari | `tests/auth/logout.spec.ts` |

> **Note:** Firefox is temporarily commented out in `playwright.config.ts` due to a local Playwright startup issue (`"Could not find profile folder"`). Chromium and WebKit are actively tested.

---

## 🧪 Engineering Workflow & Outcomes

Designed for **stability**, **repeatability**, and **zero test pollution** against a shared QA account:

| Focus | Decision & Outcome |
| :--- | :--- |
| **Session Reuse** | Extracted `auth.setup.ts` + `storageState` so authenticated Chromium & WebKit suites reuse one login instead of hammering `/signin`. |
| **Safe Mutations** | Built `ProfilePage.withPreferenceState()` and `ProfilePage.withDateOfBirth()` to snapshot original values and restore them inside `finally` blocks after every profile test. |
| **Page Object Model** | Centralized selectors and flows in `LoginPage.ts` and `ProfilePage.ts` across auth, profile, and regression specs to minimize duplication. |
| **Deterministic Runs** | Enforced `workers: 1` and `fullyParallel: false` so stateful profile tests never collide on the same account. |
| **CI Automation** | Configured [`.github/workflows/playwright.yml`](./.github/workflows/playwright.yml) to inject `TEST_EMAIL` and `TEST_PASSWORD` via GitHub Secrets, retry flaky network calls (`retries: 2`), and retain `playwright-report/` artifacts for **30 days**. |

---

## 🔐 Security & Data Hygiene

| Layer | Protection |
| :--- | :--- |
| **Credentials** | `TEST_EMAIL` and `TEST_PASSWORD` are loaded via `dotenv` locally and injected as **GitHub Secrets** in CI — never hardcoded in source files. |
| **Session State** | Generated auth state (`playwright-auth/`), `.env`, `.env.*`, `test-results/`, and `playwright-report/` are excluded via [`.gitignore`](./.gitignore). |
| **Account Safety** | Read-only assertions on feed/jobs/onboarding; destructive profile tests validate rejections or restore exact pre-test state in `finally` blocks. |
| **CI Guardrails** | `forbidOnly: !!process.env.CI` prevents stray `.only` tests from silently passing in pull requests. |

---

## 🚀 Quick Start

### Prerequisites
- **Node.js** (LTS) and **npm**
- A valid **nation.dev** test account

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/Chrisztopher-dot/Nation-QA.git
cd Nation-QA

# 2. Install dependencies
npm ci

# 3. Install Playwright browsers
npx playwright install --with-deps

# 4. Configure credentials in .env (gitignored)
cat << 'EOF' > .env
TEST_EMAIL=your-test-account@example.com
TEST_PASSWORD=your-test-password
EOF
```

---

## 🛠️ Commands

| Command | Description |
| :--- | :--- |
| `npx playwright test` | Run the full cross-browser suite (`setup`, Chromium & WebKit) |
| `npx playwright test --project=chromium` | Run authenticated Chromium suite only |
| `npx playwright test --project=webkit` | Run authenticated WebKit suite only |
| `npx playwright test tests/profile/` | Run all profile validation specs |
| `npx playwright test tests/regression/smoke.spec.ts` | Run the application health smoke test |
| `npx playwright test --ui` | Open interactive Playwright UI mode |
| `npx playwright test --headed` | Run tests with visible browser windows |
| `npx playwright show-report` | Open the generated HTML report (`playwright-report/`) |

---

## 📂 Project Structure

```text
nation-qa/
├── .github/
│   └── workflows/
│       └── playwright.yml              # GitHub Actions CI pipeline
├── tests/
│   ├── auth/
│   │   ├── LoginPage.ts                # Page Object for authentication
│   │   ├── auth.setup.ts               # Generates shared storageState session
│   │   ├── login.spec.ts               # Sign-in verification
│   │   ├── logout.spec.ts              # Sign-out verification
│   │   ├── register.spec.ts            # Registration validation checks
│   │   └── session-resilience.spec.ts  # Redirects & multi-tab persistence
│   ├── onboarding/
│   │   └── onboarding-flow.spec.ts     # Non-mutating onboarding section checks
│   ├── profile/
│   │   ├── ProfilePage.ts              # Page Object with auto-restore helpers
│   │   ├── birthday-boundary.spec.ts   # Saved birthday selector state
│   │   ├── birthday-validation.spec.ts # Historical birthday persistence
│   │   ├── future-birthday.spec.ts     # Future-year picker restriction
│   │   ├── salary-current-value.spec.ts
│   │   ├── salary-decimal.spec.ts
│   │   ├── salary-negative.spec.ts
│   │   ├── salary-overflow.spec.ts
│   │   └── salary-validation.spec.ts
│   └── regression/
│       ├── home.feed.spec.ts           # Feed filter states
│       ├── jobs.spec.ts                # Jobs tab states
│       ├── mobile-accessibility.spec.ts
│       ├── navigation.spec.ts          # Cross-page navigation
│       ├── session-persistence.spec.ts # Reload session check
│       └── smoke.spec.ts               # Application health check
├── playwright.config.ts                # Multi-project & browser configuration
├── package.json
└── .gitignore
```

> **QA Evidence:** Screenshots (`*.png`) stored in the repository root document visual evidence from salary and birthday validation runs.

---

<div align="center">

<sub>**Troubleshooting tip:** If an authenticated run fails with stale state, delete `playwright-auth/user.json` and re-run `npx playwright test` so the `setup` project refreshes the session.</sub>

</div>
