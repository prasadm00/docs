# docs

Personal and work documentation.

## Structure

```
docs/
├── personal/
│   ├── 001-projects/
│   │   └── 001-salary-management/
│   │       └── docs/
│   │           ├── README.md      # project overview
│   │           ├── product/       # requirements, user stories, task plan
│   │           ├── design/        # high-level design, low-level design, API, decisions
│   │           ├── operations/    # deployment, performance, quality
│   │           ├── assets/        # screenshots
│   │           └── scripts/       # QA and performance scripts
│   └── 002-itr/
│       └── 001-itr-2026/          # iteration notes, one file per topic
└── work/
    └── fluidra/
```

## Projects

- [Salary management](personal/001-projects/001-salary-management/docs/README.md)

## Iteration notes

Notes in [`personal/002-itr/001-itr-2026`](personal/002-itr/001-itr-2026), named `itr-<number>-<topic>.md`:

| File | Topic |
| --- | --- |
| `itr-001-push-notification-alert.md` | Push notification alerts |
| `itr-002-push-notification.md` | Push notification |
| `itr-003-auth.md` | Authentication |
| `itr-003-oauth-google.md` | Google OAuth |
| `itr-005-stripe.md` | Stripe |
| `itr-006-stripe.md` | Stripe |
| `itr-007-rotation.md` | Rotation |
| `itr-008-registration.md` | Registration |
| `itr-009-graphql-appsync.md` | GraphQL AppSync |
| `itr-010-js.md` | JavaScript |
| `itr-011-node.md` | Node.js |

## Naming

- Folders and files use lowercase kebab-case, with no spaces.
- Iteration notes follow `itr-<3-digit number>-<topic>.md`.
- Numeric prefixes (`001-`, `002-`) set the order.

## Branches

- `main`: stable, reviewed content.
- `dev`: day-to-day work. Merge into `main` through a pull request.
