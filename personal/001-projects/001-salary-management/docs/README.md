# ACME Salary Management

A web app for an HR manager to manage the salaries of 10,000 employees across 10 countries, and to answer
"how does the organisation pay people?" without spreadsheets.

> **Live app:** https://salary-management-u6qe.onrender.com · **API docs:** [/api/docs](https://salary-management-u6qe.onrender.com/api/docs/) · **Demo video:** [Watch on Loom](https://www.loom.com/share/462b7ba9b46a4702aa02d61a8fb46b05)
>
> The free server sleeps when idle, so the first visit can take up to a minute.

![Dashboard](screenshots/dashboard.png)

## What it does

- **Find people:** search by name, email or code. Filter by country, department, level, status and currency. Sort and page through 10,000 employees. The address bar holds your filters, so a link can be shared.
- **See and change pay:** each employee has a profile and a salary history. A salary change needs a reason, and every change is kept.
- **Add people:** a form that sets the currency from the country.
- **Understand pay:** headcount, minimum, median, average and maximum salary by country, department and level. A salary histogram, the highest and lowest paid, and the latest changes.
- **Never mixes currencies by accident.** Statistics are grouped by currency. An optional "US dollars" view uses fixed, clearly labelled, illustrative exchange rates.

| Employees | Employee | Add employee |
| --- | --- | --- |
| ![Employees](screenshots/employees.png) | ![Employee](screenshots/employee.png) | ![Add employee](screenshots/add-employee.png) |

## Documentation

| Read this | To learn |
| --- | --- |
| [Requirements](REQUIREMENTS.md) | The goal, what is in scope, and what was left out and why |
| [User stories](USER_STORIES.md) | What the HR manager can do, with acceptance criteria |
| [Design](DESIGN.md) and [Low-level design](LLD.md) | Diagrams, data model, rules, how each part works |
| [API](API.md) | Every endpoint. Live Swagger page at `/api/docs`, with a Postman collection to download |
| [Decisions](DECISIONS.md) | Why PostgreSQL, why no login, the currency policy, and more |
| [Deployment](DEPLOYMENT.md) | How to put it online on Neon and Render |
| [Performance](PERFORMANCE.md) | Measured response times and the index review |
| [Quality report](QUALITY.md) | Coverage, security review and the end-to-end smoke test |
| [Browser checks](qa/README.md) | Accessibility, keyboard and screenshot checks |
| [Task plan](TASKS_PLAN.md) | The step-by-step plan, ticked off as it was built |
| [Project overview](PROJECT_OVERVIEW.md) | The brief: scope, constraints and what was asked for |

## Technology

React, TypeScript, Vite, Tailwind CSS, shadcn/ui and Recharts in the browser. Node, Express and Prisma on the server.
PostgreSQL for data. Vitest, Testing Library and Supertest for tests. Free hosting: Render and Neon.

## Source code and setup

This folder holds the documentation only. The source code (`api/`, `web/`, `shared/`), the setup steps, the npm commands
and the test instructions are in the app repository. The scripts in [`qa/`](qa/README.md) and [`performance/`](PERFORMANCE.md)
are copies kept here for reference. They run from the app repository root.
