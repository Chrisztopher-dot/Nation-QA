# Nation.dev – QA Testing & Documentation

This repository contains quality assurance (QA) documentation, test cases, and test reports produced during my internship (LIA) as an **IT & DevOps Intern at nation.dev** (2026). 

The focus of this work was to verify platform stability, validate REST API integrations, and ensure quality across deployments in an AWS-hosted cloud environment.

## Scope of Testing

The QA work covered multiple layers of testing to support reliable releases and CI/CD workflows:

* **Functional Testing:** Verifying that new and existing features behave according to specifications.
* **Regression Testing:** Ensuring that recent code changes and infrastructure updates did not introduce bugs into previously working functionality.
* **Smoke Testing:** Running quick post-deployment checks to confirm critical paths and core services were operational.
* **End-to-End (E2E) Testing:** Validating complete user journeys and system interactions from frontend to backend.
* **API Testing:** Testing and troubleshooting REST API endpoints, payloads, and status codes.

## Documentation & Workflow

A key part of the internship was maintaining clear, structured documentation to bridge the gap between development, QA, and operations:

* **Test Plans & Test Cases:** Structured scenarios detailing preconditions, steps, expected results, and actual outcomes.
* **Bug & Defect Reports:** Clear reproduction steps, severity assessments, and environment details to help developers resolve issues quickly.
* **Test Reports:** Post-test summaries highlighting pass/fail metrics, blockers, and release readiness.

## Tech Stack & Environment

* **Cloud & Monitoring:** AWS (CloudFormation, VPC, CloudWatch)
* **CI/CD & Version Control:** Git, GitHub
* **Testing & API:** REST API integrations, manual & automated QA workflows
* **Tooling:** Visual Studio Code, AI-assisted development and testing tools

## Repository Structure

> *Update the structure below to match your exact folders and files.*

```text
Nation-QA/
├── docs/               # General QA documentation and guidelines
├── test-cases/         # Functional, smoke, and regression test cases
├── test-reports/       # Summarized test results and release sign-offs
└── README.md
