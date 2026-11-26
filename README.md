# Expense Tracker – Client Web App

A responsive single-page app for tracking personal expenses, built with **Angular**. It talks to the [Expense Tracker Web API](https://github.com/Thilrash/expense-tracker-web-api) (.NET 10 + PostgreSQL).

This is a learning and portfolio project, built step by step.

> **Status:** 🚧 In development. See the [issues](../../issues) for the roadmap.

## Features (planned)

- Register and log in
- Manage expense categories
- Add, edit, delete and list expenses with filters
- Dashboard with monthly totals and a category chart
- Loading and error states, responsive layout

## Tech stack

| Area | Choice |
|---|---|
| Framework | Angular (latest stable), standalone components |
| Language | TypeScript |
| Forms | Reactive Forms |
| HTTP | `HttpClient` with an auth interceptor |
| Routing | Angular Router with route guards |
| Tests | Unit tests, optional Playwright end-to-end tests |
| Containers | Docker (nginx) |
| CI/CD | GitHub Actions |

## Security practices

- Route guards and an HTTP interceptor for the JWT
- Angular's built-in output escaping (no unsafe HTML binding)
- Content Security Policy and security headers on the web server
- Automated checks: `npm audit`, Dependabot, CodeQL, Gitleaks, Trivy

## Prerequisites

- Node.js 24
- npm
- The [Web API](https://github.com/Thilrash/expense-tracker-web-api) running locally

## Getting started

Setup instructions will be added once the Angular app is scaffolded (see the first issues).

## Related repositories

- Backend: [expense-tracker-web-api](https://github.com/Thilrash/expense-tracker-web-api) (.NET 10)

## License

To be decided.
