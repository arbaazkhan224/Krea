# Krea Menu 🍽️

Krea Menu is a campus dining information platform built to make meal information easier for students to find.

Live website: https://kreamenu.lovable.app/

## Features

- Daily and weekly dining menus
- Meal schedules for breakfast, lunch, snacks, and dinner
- Menu search and vegetarian/non-vegetarian filters
- Telegram meal reminders and personalized notifications
- Dish ratings and student feedback
- Administrative tools for maintaining dining information

## Technology

The supplied source includes React, TypeScript, Vite, TanStack Start, Supabase, Drizzle ORM, Firebase messaging, and Tailwind CSS.

## Requirements

- Node.js (current LTS recommended)
- Bun (the project includes bun.lock and bunfig.toml)

## Local setup

```bash
git clone https://github.com/arbaazkhan224/Krea.git
cd Krea
bun install
cp .env.example .env
bun run dev
```

Fill .env with your own development credentials. Do not commit this file.

Other scripts: bun run build, bun run preview, bun run lint, bun run format.

## Environment variables

.env.example lists variable names only and contains no credentials. Never expose Supabase service-role credentials, database passwords, Telegram bot tokens, Firebase service-account private keys, or other server-side secrets in client-side code. Use separate development services and credentials. Review database migrations before applying them to production.

## Repository structure

- src/ - application routes, components, and integrations
- public/ - static assets and web app metadata
- drizzle/ - Drizzle schema and migration history
- supabase/ - Supabase database migrations
- docs/ - project documentation

## Contributing

See CONTRIBUTING.md before opening a pull request. Remove personal information and secrets from screenshots, logs, and issue reports.

## Security

See SECURITY.md. If a credential has ever been committed publicly, revoke or rotate it. Removing it from the latest version does not remove it from Git history.

## License

See LICENSE. Confirm that you have the rights to distribute the application code and included assets under this license before publishing.
