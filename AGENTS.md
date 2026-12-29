# Guidelines for AI Agents (Map-OS)

This document provides instructions and technical guidelines for AI agents working in the Map-OS repository.

## Project Overview

Map-OS is an open-source Service Order and Business Management system built in PHP using the CodeIgniter 3 framework.

## Tech Stack & Requirements

- **Language:** PHP >= 8.5
- **Framework:** CodeIgniter 3 (`application/`)
- **Database:** MySQL / MariaDB (managed via CodeIgniter Query Builder and Migrations in `application/database/migrations/`)
- **Dependency Manager:** Composer (vendor directory configured at `application/vendor`)
- **Front-end Build:** Tailwind CSS v4 and the JS libraries (Chart.js 4, FullCalendar 6) via npm (`package.json`, Node >= 22). Only needed to change views, CSS or JS libraries; installing Map-OS never requires Node.

## Architecture & Directory Structure

- `application/controllers/`: Request handlers and business logic entry points.
- `application/models/`: Data access layer and database operations.
- `application/views/`: Frontend view templates (Tailwind, v5 components). Print views (`imprimir*.php`) use `assets/dist/imprimir.css` and PDF reports (`relatorios/imprimir/`) use `assets/dist/pdf.css`, both built with Tailwind (see [Front-end Build](docs/frontend.md#front-end-build)).
- `application/libraries/`: Custom libraries, REST controllers, and payment gateway integrations.
- `application/config/`: Configuration files (`config.php`, `database.php`, `routes.php`, etc.).
- `application/database/migrations/`: Database schema migration files.
- `docker/`: Docker Compose configuration for local development.

## Coding Standards & Guidelines

1. **Code Formatting:**
   - Always format PHP code using project standards: `composer format` (which invokes `application/vendor/bin/php-cs-fixer fix`).
2. **Security & Input/Output Handling:**
   - Always validate user input.
   - Always escape output in views with `e()` (`application/helpers/escape_helper.php`): `<?= e($cliente->nome) ?>`. Trusted HTML goes through `printSafeHtml()` (HTMLPurifier), never raw.
   - CI runs `php scripts/check-escape.php`, which fails on any new unescaped `<?= $x ?>`/`echo $x` in `application/views/`. Existing occurrences are counted per file in `escape-baseline.json`; never raise those counts to make CI pass — escape the output instead.
   - Never use raw SQL string concatenation; use CodeIgniter Query Builder or query bindings (`?` or `$this->db->where()`) to prevent SQL injection.
   - Never expose sensitive data (e.g., password hashes) in public models or API responses.
   - Every login entry point goes through `Limite_login` (`application/libraries/Limite_login.php`): check `bloqueado()` before verifying the password, call `registrarFalha()` on a wrong e-mail or password and `registrarSucesso()` on success, and answer with the same generic message for an unknown e-mail and a wrong password.
3. **Database Changes:**
   - Schema modifications must be implemented via migrations (`application/database/migrations/`), never by editing `banco.sql` directly.
   - OS statuses are configurable (table `os_status`, `os.status_id`): never compare a status name in code. Rules read the status **stage** (`etapa`) through `application/helpers/os_status_helper.php` (`osFechada()`, `osCancelada()`, `osGarantiaConta()`, `osStatusDasEtapas()`...), and OS queries join it with `osStatusJuntar()` + `OS_STATUS_CAMPOS`. `php scripts/check-status-literal.php` (run by PHPUnit) fails on new status names in `application/`; sales keep their fixed list (`VENDA_STATUS_VARIANTES`).
4. **Commit Messages:**
   - Follow [Conventional Commits](https://www.conventionalcommits.org/): `feat`, `fix`, `docs`, `refactor`, `chore`, etc.
5. **Tests:**
   - For a focused PHPUnit run, follow [Testes e verificações](CONTRIBUTING.md#testes-e-verificações).
   - Run `composer test` (PHPUnit, `tests/Unit`) and `composer analyse` (PHPStan) before opening a PR. Tests must execute the behavior; a test that only reads the source code does not catch runtime errors. Security changes need a test for the denied case (no permission, another customer's record, invalid value).
6. **Files, API and docs:**
   - Service-order attachments and files from the Arquivos screen live in `STORAGE_PATH` (outside `assets/`) and are served by controllers that check permissions; never link them by a public URL (`docs/armazenamento-de-arquivos.md`).
   - The API (`/api/v2`) only exists with `API_ENABLED=true` (every API route, `/api/docs` included, answers 404 otherwise). It lives in `application/libraries/Api/` (`Libraries\Api`): each module in `Modulos/` declares its routes with permission, input and response schemas, and the same declaration validates requests and generates the OpenAPI spec served at `/api/docs`. A new endpoint is a `Rota` in a module, never a new controller; responses come from a serializer in `Recursos/` (snake_case, never raw DB rows). See `docs/api.md`.
   - A change that alters what an upgrading admin has to do (new `.env` variable, migration, route) updates the upgrade guide of the current major (`docs/migracao-5x-para-6.md`).

## Front-end changes

Before changing views, components, CSS, JS, icons, print or PDF layouts, or the asset pipeline,
read the [front-end guide](docs/frontend.md). Follow [DESIGN.md](DESIGN.md) for v5 UI decisions.
After view or CSS changes, run `npm ci && npm run build` and commit the updated `assets/dist` files.
See the [build rules](docs/frontend.md#front-end-build) for CI checks and generated assets.

## Security & Integrity Mandates

- **Secrets:** Never log, print, or commit `.env` files, credentials, API keys, or database dumps.
- **Vulnerabilities:** Security issues must be handled following `SECURITY.md` (report privately to `contato@mapos.com.br`).
