# CampusFlow

CampusFlow is a student admission and fee management application. It brings together branch, academic program, course, student, payment, collection, and due-report workflows.

This README describes the source snapshot reviewed for these documents. It does not claim that every assignment requirement is complete; known gaps are listed below.

## Technology

**Backend:** .NET 9 / ASP.NET Core Web API, C#, Entity Framework Core, PostgreSQL (Npgsql), Redis distributed cache, xUnit and Moq.

**Frontend:** React 19, TypeScript, Vite, React Router, Axios, Lucide React, and SweetAlert2.

The backend is separated into three projects:
- `StudentLedger`: API startup, controllers, middleware, and HTTP endpoints.
- `BLL`: business rules, DTOs, and application services.
- `DAL`: EF Core context, entities, repositories, migrations, and persistence configuration.

## Main modules

- **Branches:** create, view, and update branches.
- **Programs:** create, view, update, activate/deactivate, and delete programs subject to usage restrictions.
- **Courses:** manage courses, update fees and status, and delete courses when allowed.
- **Students:** admit students, search/list students, view details, and update basic student information.
- **Payments:** record Cash, Cheque, Bank Transfer, and Mobile Banking payments; view payment history and due balance; update pending cheque status; and record reversals.
- **Collections:** retrieve a branch's daily collection for a selected date.
- **Reports:** retrieve branch-wise student due information.

## Requirements

Install .NET 9 SDK, Node.js/npm, PostgreSQL, and Redis.

The current backend HTTP launch profile is `http://localhost:5271`. The frontend fallback API URL is `http://localhost:5271/api`.

## Configuration

### Backend

The backend reads configuration from .NET configuration providers. Set these environment variables before starting the API:

```bash
ConnectionStrings__DefaultConnection=Host=localhost;Port=5432;Database=CampusFlow;Username=postgres;Password=your_password
Redis__ConnectionString=localhost:6379
```

The double underscore (`__`) maps to nested .NET configuration keys. These values override `ConnectionStrings:DefaultConnection` and `Redis:ConnectionString` in `appsettings.json`. The checked-in appsettings has an empty database connection string and a Redis default of `localhost:6379`. Use your own credentials and do not commit secrets.

### Frontend

Set `VITE_API_BASE_URL` in `frontend/.env`:

```env
VITE_API_BASE_URL=http://localhost:5271/api
```

Vite exposes variables prefixed with `VITE_` to frontend code. Restart the Vite server after changing the file.

## Run locally

1. Start PostgreSQL and Redis and confirm the connection settings.
2. From the repository root, apply migrations:

```bash
dotnet ef database update --project backend/src/DAL --startup-project backend/src/StudentLedger
```

If needed, install EF tooling compatible with EF Core 9:

```bash
dotnet tool install --global dotnet-ef --version 9.*
```

3. Start the backend:

```bash
dotnet restore backend/src/StudentLedger/StudentLedger.csproj
dotnet run --project backend/src/StudentLedger/StudentLedger.csproj
```

The HTTP profile uses `http://localhost:5271`. OpenAPI is mapped in Development at `http://localhost:5271/openapi/v1.json`.

4. In another terminal, start the frontend:

```bash
cd frontend
npm install
npm run dev
```

Vite normally serves the frontend at `http://localhost:5173`. The current backend CORS policy allows this origin.

## Useful API routes

| Module | Route | Purpose |
|---|---|---|
| Branches | `GET /api/branches` | List branches |
| Branches | `GET /api/branches/{id}` | Get a branch |
| Branches | `POST /api/branches` | Create a branch |
| Branches | `PUT /api/branches/{id}` | Update a branch |
| Programs | `/api/programs` | Program CRUD and status operations |
| Courses | `/api/courses` | Course CRUD, fee, and status operations |
| Students | `GET /api/students?search=` | Search/list students |
| Students | `GET /api/students/{id}` | Get student details |
| Students | `POST /api/students` | Admit a student |
| Students | `PUT /api/students/{id}` | Update student information |
| Payments | `POST /api/students/{studentId}/payments` | Record a payment |
| Payments | `GET /api/students/{studentId}/payments` | Get payment history |
| Payments | `GET /api/students/{studentId}/due` | Get due balance |
| Payments | `PATCH /api/payments/{paymentId}/cheque-status` | Update cheque status |
| Payments | `POST /api/payments/{paymentId}/reversal` | Reverse a payment |
| Collections | `GET /api/branches/{branchId}/collections?date=yyyy-MM-dd` | Get daily collection |
| Due report | `GET /api/branches/{branchId}/students/due?onlyDue=true` | Get branch due report |

For exact request/response fields, refer to the DTOs and controller actions under `backend/src`.

## Tests

Two test projects are present: `backend/tests/StudentLedger.UnitTests` and `backend/tests/StudentLedger.IntegrationTests`.

Run them with:

```bash
dotnet test backend/tests/StudentLedger.UnitTests/StudentLedger.UnitTests.csproj
dotnet test backend/tests/StudentLedger.IntegrationTests/StudentLedger.IntegrationTests.csproj
```

The payment integration test expects an API instance and seeded student data. Review its base URL and test data before running it. Test files being present does not mean they have passed; run them and review the actual output.

## Known implementation gaps in this snapshot

1. **Payment branch attribution:** the payment repository assigns the student's admission branch to the payment. It does not currently accept a separately selected cashier/collection branch, so paying at a different branch is not fully supported.
2. **Student/program response completeness:** compare student list/detail DTO mappings and program responses with the assignment's required paid/due totals, course information, and current course fees. These response shapes may need further work.
3. **Authentication:** startup calls authentication middleware, but the current startup code does not register an authentication scheme. Do not consider this an authenticated production system.
4. **Verification:** concurrency, receipt sequencing under parallel requests, date-boundary behavior, and all UI workflows should be tested against a running PostgreSQL/Redis environment.
5. **Port:** the source launch profile currently uses `5271`. If the assignment specification requires another port, reconcile that requirement consistently across backend, frontend, tests, and documentation instead of silently changing the local setup.

## Project structure

```text
backend/
  src/
    StudentLedger/     # ASP.NET Core API
    BLL/                # Business logic and DTOs
    DAL/                # EF Core, entities, repositories, migrations
  tests/
    StudentLedger.UnitTests/
    StudentLedger.IntegrationTests/
frontend/
  src/
    api/ components/ layouts/ pages/ routes/ services/
```

Keep environment-specific settings out of source control and update this README when setup steps or API behavior change.
