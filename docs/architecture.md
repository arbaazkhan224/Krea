# Architecture Notes

## Application overview

Krea Menu is a campus dining information application. The codebase includes React and TypeScript, Vite tooling, TanStack Start/Router, Supabase integration, Drizzle schema and migrations, and Firebase messaging packages.

## Main areas

- src/: application routes, components, integrations, and shared logic
- public/: static assets and web app metadata
- drizzle/ and supabase/: database schema and migrations
- .lovable/: Lovable project metadata and planning material

## Configuration

Environment variable names are documented in [`.env.example`](../.env.example). Keep actual values in a local .env file or deployment secret store.

## Security principles

- Never expose server-side keys to browser code.
- Treat Supabase service-role credentials and Telegram bot tokens as server-only secrets.
- Keep authorization checks on the server and enforce database access policies.
- Avoid collecting or logging unnecessary personal information.
- Review migrations before applying them to production.
