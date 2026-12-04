# Backend Instructions

## Stack
- Language/framework: <name/version>
- Runtime: <version>

## Structure
<!-- Routes/controllers, services, models, middleware, config -->

## Layering
- Controller/route: parse input, call service, return response. No business logic.
- Service: business logic.
- Data access: queries only.

## API conventions
- URL style: <convention>
- Response shape: <standard success/error format>
- Auth: <how requests are authenticated and authorized>
- Validation: <library and where it runs>

## Reuse
- Check existing services, middleware, and helpers before writing new ones.
- Wrap, do not fork, existing services when behavior differs slightly.

## Config and secrets
- <env var handling, never hardcode secrets>