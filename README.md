# Krea Menu 🍽️

Krea Menu is a campus dining information platform built to make meal information easier for students to find.

**Live website:** https://kreamenu.lovable.app/

## Features

- Daily and weekly dining menus
- Meal schedules for breakfast, lunch, snacks, and dinner
- Menu search and vegetarian/non-vegetarian filters
- Telegram meal reminders and personalized notifications
- Dish ratings and student feedback
- Administrative tools for maintaining dining information

Feature availability may change as the live project evolves.

## Technology

The codebase includes React, TypeScript, Vite, TanStack Start/Router, Tailwind CSS, Supabase, and Drizzle ORM. Firebase messaging packages are also included.

## Getting started

Requirements: Node.js (current LTS recommended) and Bun (the repository includes bun.lock and bunfig.toml).

```bash
git clone https://github.com/arbaazkhan224/Krea.git
cd Krea
bun install
cp .env.example .env
```

Fill in the required values in .env using your own development services. Never commit this file.

Start the development server with `bun run dev`, build with `bun run build`, and run lint checks with `bun run lint`.

## Environment variables

See [.env.example](.env.example) for variable names. Values are intentionally blank. Obtain credentials from the relevant service dashboards and keep them in your local .env file or deployment secret manager.

Treat server-side credentials as secrets. Never expose Supabase service-role keys, database passwords, Telegram bot tokens, Firebase service-account credentials, or signing secrets in browser code.

## Database

Database schema and migration files are included in the repository. Review migrations before applying them to any database and use a separate development project for local testing.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## Security

Please read [SECURITY.md](SECURITY.md). Do not publish credentials, private student data, or production configuration.

## License

See [LICENSE](LICENSE). Third-party dependencies and assets remain subject to their respective licenses.
