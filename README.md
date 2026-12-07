# Krea Menu 🍽️

Krea Menu is a campus dining information platform built to make meal information easier for students to find.

**Live website:** https://kreamenu.lovable.app/

## What it does

- Daily and weekly dining menus
- Meal schedules for breakfast, lunch, snacks, and dinner
- Menu search and vegetarian/non-vegetarian filters
- Telegram meal reminders and personalized notifications
- Dish ratings and student feedback
- Administrative tools for maintaining dining information

Feature availability and implementation details should be verified against the current deployed application.

## Technology

The application source uses **TanStack Start, React, TypeScript, Vite, Tailwind CSS, Supabase, and Drizzle ORM**, alongside Firebase messaging and other supporting libraries.

## Getting started

Requirements:
- Node.js (use a current LTS release)
- Bun (the repository includes `bun.lock` and `bunfig.toml`)

```bash
git clone https://github.com/arbaazkhan224/Krea.git
cd Krea
bun install
cp .env.example .env
```

Fill in the required environment values in `.env` using your own development services. Do not share or commit this file.

Start the development server:

```bash
bun run dev
```

Build the application:

```bash
bun run build
```

Run lint checks:

```bash
bun run lint
```

## Environment variables

See [`.env.example`](.env.example) for the variable names used by the project. Values are intentionally blank. Obtain credentials from the relevant service dashboards and keep them local or in your deployment platform's secret manager.

Never expose Supabase service-role keys, database passwords, Telegram bot tokens, Firebase service-account credentials, or other server-side secrets in client-side code.

## Database

Database schema and migration files are included in the repository. Review the migration history before applying changes to any database. Use a separate development project for local testing.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Bug reports and feature suggestions can be submitted through GitHub Issues.

## Security

Please read [SECURITY.md](SECURITY.md). Do not publish credentials, private student data, or production configuration.

## License

See [LICENSE](LICENSE). Third-party dependencies and assets remain subject to their respective licenses.
