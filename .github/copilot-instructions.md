# Copilot Workspace Instructions

---

## Project Architecture

This workspace contains two separate applications that work together. Always be aware of which layer you are editing.

### Frontend — Angular (`Dashboard/insights-non-integrated-dashboard`)
- **Framework**: Angular 9 (TypeScript)
- **Key folders**:
  - `src/app/blast-form/` — blast creation/editing forms
  - `src/app/blast/` — blast view and print view
  - `src/app/core/` — shared services, utilities (`utils.ts`), base classes
  - `src/environments/` — environment config (API URL, feature flags)
- **State**: Reactive Forms (`FormGroup`, `FormArray`) — always use `patchValue`/`setValue`, never mutate form values directly
- **HTTP**: Angular `HttpClient` — all API calls go through service classes in `src/app/core/`
- **Date handling**: `moment.js` with UTC encoding — do not use `new Date()` for time manipulation

### Backend — ASP.NET Core (`Services/insights-non-integrated-service`)
- **Framework**: ASP.NET Core + Entity Framework Core (C#)
- **Key folders**:
  - `InsightsService.WebApi/Controllers/` — REST API endpoints
  - `InsightsService.WebApi/DomainServices/` — business logic
  - `InsightsService.WebApi/Data/` — EF Core DbContext and repositories
  - `InsightsService.WebApi/AppServices/` — application-level orchestration
- **DateTime**: The backend stores `DateTime` without timezone (`DateTimeKind.Unspecified`) — the frontend is responsible for encoding times correctly
- **API pattern**: RESTful — GET/POST/PUT/DELETE; responses use standard HTTP status codes

### Cross-layer rules
- A change to an API contract (request/response shape, field name, endpoint URL) **must** be reflected in both the frontend service and the backend controller.
- Never assume a frontend field name matches the backend property name — always verify the DTO mapping.
- When a bug could be on either side, check the Network tab / backend logs before editing code.

---

## Commit After Every Change

After completing any code change, **always stage and commit** using `git` with a clear, descriptive commit message.

### Commit message format
```
<type>(<scope>): <short description>

<optional body explaining why the change was made>
```

Types: `fix`, `feat`, `refactor`, `chore`, `docs`, `style`, `test`

### Example workflow
After editing files, run:
```bash
git add <changed files>
git commit -m "fix(environmentals): support Vibra-Tech PDF format in seismograph parser"
```

### Rules
- Always commit **only the files you changed** — do not `git add .` blindly.
- Write the commit message in the **imperative mood** ("fix bug" not "fixed bug").
- If multiple unrelated files were changed, use separate commits.
- Never amend or force-push without explicit user confirmation.

---

## Preventing Regressions

Before making any fix or change, follow this workflow:

### 1. Understand before editing
- Read the full function/component being changed, not just the target lines.
- Identify all callers of any method you modify — check for side effects.
- If renaming or retyping a field, search the entire codebase for usages first.

### 2. Surgical changes only
- Change **only what is necessary** to fix the reported problem.
- Do not refactor, rename, or restructure code outside the scope of the fix.
- Do not remove logic unless you are certain it is dead code or explicitly asked to.

### 3. Preserve existing behaviour
- If a method had a specific return value, signature, or side effect — keep it unless it is the bug.
- When adding a new code path (e.g. a new format parser), the existing path must remain **identical** to before.
- Never change shared utilities (`utils.ts`, base classes, shared services) without checking all consumers.

### 4. Verify after every change
- After editing, re-read the modified file to confirm the change looks correct in context.
- Check for compile/lint errors using the editor diagnostics panel before committing.
- If tests exist, note whether the change could affect them and flag it to the user.

### 5. Flag risk to the user
- If a fix touches a shared/critical file, state which other features may be affected.
- If a change cannot be made safely without a broader refactor, say so rather than making a risky edit.

---

## Testing

- There are **no automated unit or integration tests** currently in this project — do not spend time searching for or running test suites.
- End-to-end specs exist under `Dashboard/insights-non-integrated-dashboard/e2e/` but are not actively maintained — do not modify them unless explicitly asked.
- After any change, manually verify the affected feature compiles and the UI behaves correctly before committing.

---

## Build & Local Dev Commands

### Frontend (Angular)
```bash
cd Dashboard/insights-non-integrated-dashboard
npm install          # install dependencies
ng serve             # dev server at http://localhost:4200 (proxies API via proxy.conf.json)
ng build --prod      # production build
```

### Backend (ASP.NET Core)
```bash
cd Services/insights-non-integrated-service
dotnet restore
dotnet run --project InsightsService.WebApi
```

### How the two apps connect locally
- `proxy.conf.json` in the Angular root routes `/api/**` requests from `localhost:4200` to the backend.
- Do not change `proxy.conf.json` or `proxy.conf.js` without understanding the impact on the local dev environment.

---

## Code Style

### Angular (TypeScript)
- Follow the existing `tslint.json` rules — do not introduce new lint warnings.
- Use `async`/`await` only if the rest of the file already uses it; otherwise use RxJS `Observable` patterns.
- Do not add `console.log` statements to production code paths (debug logs in PDF parsers are acceptable temporarily).

### Backend (C#)
- Follow the existing file's naming and indentation style exactly.
- Use `async`/`await` throughout — do not introduce synchronous blocking calls.
- Do not use `var` where the type is not immediately obvious from the right-hand side.

---

## Authentication & Security

- The app uses **Azure Entra ID (formerly Azure AD)** for authentication — configured in `EntraClientOptions.cs` and `Startup.cs`.
- **Never modify auth guards, auth interceptors, or security middleware** without explicit instruction.
- Do not log, expose, or echo tokens, secrets, or connection strings anywhere in the code.
- All sensitive config (connection strings, client secrets) lives in `appsettings.Local.json` (gitignored) — never hardcode credentials.

---

## Protected / High-Risk Files

Extra caution required when editing these — always check all consumers before making changes:

| File | Risk |
|------|------|
| `src/app/core/base/utils.ts` | Shared utilities used across the entire frontend |
| `src/app/core/` base classes | Inherited by many components and services |
| `InsightsService.WebApi/Startup.cs` | App-wide middleware, DI registration, auth config |
| `InsightsService.WebApi/Data/` DbContext | Database schema and EF mappings |
| `src/environments/environment*.ts` | API URLs and feature flags for all environments |

---

## Database & Migrations

- The database is **SQL Server**, accessed via EF Core.
- **Never auto-generate or run EF migrations** without explicit user confirmation — migrations affect the live database schema.
- Migration files live in `InsightsService.WebApi/Data/Migrations/` — do not edit them manually.
- If a model change requires a migration, flag it to the user and stop — do not run `dotnet ef migrations add` automatically.

---

## Branch Strategy

- The active working branch is **`angular-6-upgrade`**.
- **Never create new branches, switch branches, or push to remote** without explicit user confirmation.
- `git add` only the files changed for the current task — never stage unrelated files.
- `git push`, `git rebase`, and `git reset --hard` always require explicit user approval before running.
