# DECISIONS

This document records the main technical choices visible in the current CampusFlow codebase and why they were made. It is written in plain language for someone who needs to understand the project without reverse-engineering every file.

## 1. Separate API, business logic, and data access

The backend has three projects. `StudentLedger` handles HTTP requests through ASP.NET Core controllers; `BLL` contains business rules, DTOs, and application services; `DAL` owns database entities, EF Core configuration, repositories, and migrations. This keeps database work out of controllers and gives business rules a dedicated place.

## 2. PostgreSQL is the primary database

Entity Framework Core with the Npgsql provider is used to persist branches, programs, courses, students, payments, reversals, and branch receipt counters. EF Core migrations in `backend/src/DAL/Migrations` track schema changes.

## 3. Redis caches frequently requested reference lists

Redis is registered through `IDistributedCache`. The current services cache the all-branches, all-programs, and all-courses list responses. Cache keys are versioned and entries expire after ten minutes. Successful create/update/status/delete operations invalidate the relevant list key. PostgreSQL remains the source of truth; Redis is a performance cache.

## 4. DTOs define the API contract

Controllers accept and return DTOs instead of exposing EF Core entities directly. This separates the HTTP contract from database structure and gives the business layer a place to validate incoming values. DTOs are under `backend/src/BLL/DTOs`.

## 5. Admission-time course fee snapshots

At admission, the service calculates the selected courses' total fee, discount, and payable amount. It stores course-level fee snapshots and discount allocations with the student's enrollment. A later change to a course's current fee should not silently alter an existing student's agreed fee.

## 6. Whole-number discount rounding

The admission service rounds the calculated total discount to a whole number using `MidpointRounding.AwayFromZero`, then allocates the discount across the course snapshots. The final course receives the remaining amount so the allocations add up to the saved total discount.

## 7. Payment methods and audit-friendly reversals

The current payment service supports Cash, Cheque, Bank Transfer, and Mobile Banking, with method-specific field validation. Cheque payments start as `Pending`; the status operation supports `Cleared` and `Bounced`. The repository only allows a cheque payment to be reversed after it is cleared.

A reversal is stored as a separate `PaymentReversal` record with a reason and timestamp. The original payment is retained rather than deleted, which preserves the transaction history.

## 8. Branch-specific receipt counters

A `BranchReceiptCounters` table stores a separate sequence for each branch. The payment repository increments the counter inside the payment transaction and formats the receipt as a two-digit branch prefix followed by an eight-digit sequence. The current code therefore requires branch IDs from 1 through 99 and caps the sequence at eight digits.

## 9. Transactions and student-row locking

Payment creation, cheque-status updates, and reversals use database transactions and lock the affected student's row before applying balance-sensitive changes. The intention is to serialize operations for the same student and reduce the risk of two concurrent requests using the same outstanding balance. This behavior still needs dedicated concurrency tests against PostgreSQL.

## 10. Bangladesh local dates

A date/time submitted without a UTC offset is interpreted by the payment service as Bangladesh local time and converted to UTC for storage. Daily collection reporting determines the start and end of the requested date in the `Asia/Dhaka` time zone, converts both boundaries to UTC, and queries within that interval. This avoids depending on the machine's local time zone.

## 11. Environment-based configuration

The frontend reads `VITE_API_BASE_URL` and falls back to `http://localhost:5271/api`. The backend reads its PostgreSQL connection from `ConnectionStrings:DefaultConnection` and Redis from `Redis:ConnectionString`; .NET environment variables can override these nested settings using double underscores.

## 12. Gaps that still need attention

These are known limitations in the reviewed source, not intentional design choices:

- Payment creation assigns the student's admission branch to the payment. The current payment flow does not pass a separately selected cashier branch.
- Student list/detail and program DTO mappings should be checked against the assignment's required paid/due totals, program courses, and current course fees.
- Startup calls `UseAuthentication()` but does not register an authentication scheme.
- Add and run tests for concurrent payment/reversal operations, receipt counter behavior, and Dhaka date boundaries.
- The launch profile currently uses port `5271`; any different assignment requirement needs to be applied consistently to backend, frontend, tests, and docs.
