# Braian Vidal

Software Engineer at **Tramontina**, building mobile apps with **React Native** and **TypeScript** and backend services with **C# / .NET**. Based in Brazil (UTC-3).

## What I work on

- **Mobile (React Native, bare CLI):** built a shared mobile foundation for iOS and Android (Yarn Workspaces monorepo, shared UI packages, Jest tests, Fastlane releases) that cut new app setup from weeks to hours.
- **Backend & Systems (C# / .NET):** ASP.NET Core APIs with Clean Architecture, integrating internal enterprise systems over PostgreSQL, Oracle and Kafka.
- **Delivery:** GitLab CI/CD and Fastlane pipelines for mobile releases, plus Docker and Kubernetes for services.

## Featured project

### [rn-ai-starter](https://github.com/Braian555/rn-ai-starter) · [Live Design System Demo](https://braian555.github.io/rn-ai-starter/showcase)

A React Native (Expo) starter template focused on strict architecture, maintainability, and consistency across iOS, Android, and Web:

- **Enforced module boundaries:** `no-restricted-imports` ESLint rules stop `shared` from importing `features` and block cross-feature internal imports in CI.
- **Accessible design system:** shared UI primitives with dark/light theming, screen reader roles and labels, and automated WCAG AA contrast checks.
- **Typed contracts and resilient networking:** Zod validation for API responses and environment variables, typed `ApiError` handling with `AbortController` timeouts, and platform-specific token storage.
- **Documented decisions and quality gates:** 7 Architecture Decision Records (`docs/adr/`), Jest + React Native Testing Library, CodeQL, secret scanning, and automated web demo deployment via GitHub Actions.

## Core stack

| Area | Technologies |
| --- | --- |
| **Mobile** | React Native (bare CLI), TypeScript, Expo Router, NativeWind |
| **State & Data** | TanStack Query, Zustand, Zod |
| **Backend** | C#, .NET / ASP.NET Core, PostgreSQL, Oracle SQL, Kafka |
| **Quality & CI/CD** | Jest, React Native Testing Library, ESLint, Fastlane, GitLab CI, GitHub Actions |

## Connect

- [LinkedIn](https://www.linkedin.com/in/braian-ec-vidal)