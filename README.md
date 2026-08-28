# ParaBank Automation POC

## Overview

This POC demonstrates a **BDD-based web automation framework** built using **Playwright and TypeScript** for automating the **ParaBank** website.

The framework follows the **Page Object Model (POM)** approach and uses **Cucumber BDD** to define test scenarios in a business-readable format.

The project is also structured as a **Monorepo Skeleton**, allowing Web, Mobile, and API automation teams to work within a common repository while maintaining separate automation components.

## Technology Stack

- **Automation Tool:** Playwright
- **Language:** TypeScript
- **BDD Framework:** Cucumber
- **Design Pattern:** Page Object Model (POM)
- **Test Runner:** Playwright
- **Application Under Test:** ParaBank
- **Architecture:** Monorepo

## Monorepo Structure

```text
anz-automation-poc/
│
├── api/
│   ├── features/
│   ├── hooks/
│   ├── mock-server/
│   ├── models/
│   ├── services/
│   ├── steps/
│   └── support/
│
├── mobile/
│   ├── features/
│   ├── pages/
│   ├── steps/
│   └── support/
│
├── web/
│   ├── features/
│   ├── hooks/
│   ├── pages/
│   ├── specs/
│   ├── steps/
│   ├── support/
│   └── test_data/
│
├── core/
├── fixtures/
├── tests/
├── utils/
│
├── cucumber.js
├── playwright.config.ts
├── package.json
└── tsconfig.json
