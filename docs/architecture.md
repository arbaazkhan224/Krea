# Architecture Notes

## Current scope

Krea Menu is a campus dining information platform. Its documented user-facing capabilities include:

- Viewing daily and weekly menus
- Checking meal schedules
- Searching menus and filtering vegetarian/non-vegetarian items
- Receiving Telegram meal reminders
- Providing dish ratings and feedback

## Implementation details to verify

The source code is not yet present in this repository, so the following details are intentionally left unconfirmed:

- Frontend framework and build tooling
- Backend and database services
- Authentication and authorization model
- Menu data source and update workflow
- Telegram bot hosting and webhook configuration
- Deployment and environment configuration

These sections should be completed from the actual source and deployment configuration before contributors rely on them.

## Security and privacy principles

- Keep secrets in environment variables or a dedicated secret manager.
- Do not commit production credentials or bot tokens.
- Collect only the information needed for the product.
- Avoid exposing private student feedback or personal information.
- Restrict administrative operations to authorized maintainers.
