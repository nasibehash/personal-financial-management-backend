# SpendWise

[![Build Status](https://img.shields.io/github/actions/workflow/status/Productive-Build-Cycle/SpendWise/ci.yml?branch=main)](https://github.com/Productive-Build-Cycle/SpendWise/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=.net)](https://dotnet.microsoft.com/download/dotnet/10.0)

> A modern, AI-enhanced personal finance management system built with Clean Architecture principles and enterprise-grade patterns.

## 📋 Overview

SpendWise is a comprehensive personal finance platform that empowers users to manage, analyze, and optimize their financial situation through intelligent transaction tracking, goal setting, and AI-driven insights. Built with maintainability, scalability, and extensibility as first-class concerns, SpendWise demonstrates production-ready software engineering practices.

### Core Features

- **Transaction Management** — Record and categorize income, expenses, and transfers with integrity verification
- **Multi-Account Support** — Manage multiple account types (Cash, Digital Wallet, Credit Card, Savings, Investment, Chequing)
- **Financial Goals & Budgets** — Set targets, track progress, and monitor budget health across spending categories
- **Comprehensive Reporting** — Income vs. expense analysis, monthly summaries, and trend visualization
- **AI-Powered Insights** — Voice-to-text transaction input and intelligent financial recommendations
- **Secure Authentication** — Token-based authentication with refresh and logout mechanisms

## 🏗️ Architecture

SpendWise follows **Clean Architecture** principles, ensuring separation of concerns and testability across four independent layers:

```
┌─────────────────────────────────────────────────────────────┐
│           SpendWise.Api (Presentation Layer)                │
│  ASP.NET Core Web API | Controllers | Middleware | DTOs     │
└────────────────┬────────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────────────────┐
│       SpendWise.Application (Business Logic Layer)          │
│  MediatR Handlers | Validation | Use Cases | Abstractions   │
└────────────────┬────────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────────────────┐
│      SpendWise.Domain (Core Business Rules Layer)           │
│  Entities | Value Objects | Domain Logic | Interfaces      │
└────────────────┬────────────────────────────────────────────┘
                 │
┌────────────────▼────────────────────────────────────────────┐
│      SpendWise.Infrastructure (Data Access Layer)           │
│  Entity Framework Core | Repositories | Persistence         │
└─────────────────────────────────────────────────────────────┘
```

### Design Patterns

- **CQRS (Command Query Responsibility Segregation)** — Queries and commands separated for clarity and optimization
- **MediatR Pipeline** — Cross-cutting concerns via behaviors (domain exception translation, logging, validation)
- **Dependency Injection** — Composition root at API tier; extension methods for testability
- **Repository Pattern** — Abstracted data access with PostgreSQL (Npgsql) via EF Core
- **Domain-Driven Design** — Rich entities with validation and business logic

### Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| **Runtime** | .NET | 10.0 |
| **Web Framework** | ASP.NET Core | 10.0.12 |
| **Database** | PostgreSQL (Npgsql) | 16+ |
| **ORM** | Entity Framework Core | 10.0.12 |
| **CQRS/Mediation** | MediatR | 14.2.0 |
| **Validation** | FluentValidation | 12.1.1 |
| **Identity** | ASP.NET Core Identity | 10.0 |
| **Auth tokens** | JWT (RS256) + refresh cookie | — |

## 🚀 Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0) or later
- PostgreSQL 14+ (local, Docker, or a hosted instance such as Supabase)
- `dotnet-ef` tool (`dotnet tool install --global dotnet-ef`)
- Git

### Local Development Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Productive-Build-Cycle/SpendWise.git
   cd SpendWise
   ```

2. **Configure the database connection:**
   
   Create `src/SpendWise.Api/appsettings.Local.json` (git-ignored):
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Host=localhost;Port=5432;Database=spendwise;Username=postgres;Password=postgres"
     },
     "MediatR": {
       "LicenseKey": "your-mediatr-community-license-key"
     }
   }
   ```
   
   JWT signing needs an RSA key pair (PEM) configured under the `Jwt` section (`ActiveKeyId`, `ValidationKeys`); see `appsettings.json` for the expected shape. Use `Jwt__...` environment variables in production.

   **Note:** MediatR 13+ requires a free [Community License](https://mediatrsoftware.com/licensing).

3. **Restore dependencies and build:**
   ```bash
   dotnet restore
   dotnet build
   ```

4. **Apply database migrations:**
   ```bash
   cd src/SpendWise.Infrastructure
   dotnet ef database update --project ../SpendWise.Infrastructure --startup-project ../SpendWise.Api
   ```

5. **Run the API:**
   ```bash
   cd src/SpendWise.Api
   dotnet run
   ```
   
   The API listens on `http://localhost:5120` and `https://localhost:7193` with the default launch profile (see `Properties/launchSettings.json`).

6. **Verify health:**
   ```bash
   curl http://localhost:5120/api/health -H "Authorization: Bearer <access-token>"
   ```
   Expected response: `{"status":"ok","checkedAtUtc":"2026-10-11T..."}`

   Every endpoint except register, login, refresh and logout requires a valid access token (the API uses a fallback policy that requires an authenticated user), so `/api/health` returns `401` without one.

### Docker

A multi-stage `Dockerfile` at the repository root builds and runs the API image:

```bash
docker build -t spendwise-api .
```

Provide the connection string and `Jwt__*` settings as environment variables when running the container. The `deploy` workflow publishes the image to Docker Hub when a `v*` tag is pushed.

## 📚 API Documentation

### Available Endpoints

#### Authentication
- `POST /api/auth/register` — User registration (`201 Created`)
- `POST /api/auth/login` — User login; returns the access token (15 minutes) and sets the refresh token as the `__Secure-RefreshToken` cookie (HttpOnly, Secure, SameSite=Strict, path `/api/auth`, 7 days)
- `POST /api/auth/refresh` — Issue a new access token from the refresh cookie
- `POST /api/auth/logout` — Revoke the refresh token and clear the cookie (`204`)

Passwords need at least 8 characters with an upper-case letter, a lower-case letter, a digit and a symbol. An account is locked for 15 minutes after 5 failed logins.

#### Accounts
- `GET /api/accounts` — List current user's accounts
- `GET /api/accounts/{accountId}` — Retrieve account details
- `GET /api/accounts/{accountId}/balance` — Get account balance
- `POST /api/accounts` — Create new account
- `PUT /api/accounts/{accountId}` — Update account
- `DELETE /api/accounts/{accountId}` — Delete account

#### Transactions
- `GET /api/transactions` — List transactions (paginated, filterable)
- `GET /api/transactions/{transactionId}` — Retrieve transaction
- `POST /api/transactions` — Record transaction (`Income`, `Expense` or `Transfer`)
- `POST /api/transactions/income` — Record income
- `POST /api/transactions/expense` — Record expense
- `DELETE /api/transactions/{transactionId}` — Delete transaction and restore the affected account balances

**Query Parameters:** `pageNumber` (default `1`), `pageSize` (default `20`, max `100`), `fromDate`, `toDate`, `categoryId`, `type` (`Income`, `Expense` or `Transfer`)

The list is ordered from the newest transaction to the oldest and returns `items`, `pageNumber`, `pageSize`, `totalCount` and `totalPages`.

**Request bodies:**

```json
// POST /api/transactions
{
  "transactionType": "Transfer",
  "sourceAccountId": "00000000-0000-0000-0000-000000000000",
  "destinationAccountId": "00000000-0000-0000-0000-000000000000",
  "categoryId": null,
  "amount": 100.00,
  "description": "Move to savings",
  "transactionDate": "2026-11-01T10:00:00Z"
}

// POST /api/transactions/income
{ "destinationAccountId": "...", "categoryId": "...", "amount": 2500.00, "description": "Salary", "transactionDate": null }

// POST /api/transactions/expense
{ "sourceAccountId": "...", "categoryId": "...", "amount": 42.50, "description": "Groceries", "transactionDate": null }
```

**Behavior:**

- `transactionDate` is optional and defaults to the current UTC time; it cannot be in the future.
- Income needs a destination account and an income category, expense needs a source account and an expense category, and a transfer needs both accounts and no category.
- Accounts and categories must belong to the current user, otherwise `404` is returned.
- Creating a transaction updates account balances in the same save: income increases the destination, expense decreases the source, and a transfer does both. Insufficient funds (or a credit limit that would be exceeded) is rejected with `400` and nothing is saved.
- For credit cards the balance is the outstanding debt, so spending from a card increases it and money going into a card pays it down.
- All amounts are in USD with at most two decimal places.
- Transactions cannot be edited. To correct a mistake, delete the transaction and record it again.

**Deleting a transaction:**

```http
DELETE /api/transactions/{transactionId}
```

Returns `204 No Content` on success. Deleting a transaction undoes its effect on the account balances in the same save: the amount of an income is taken back from the destination account, the amount of an expense returns to the source account, and a transfer moves the money back from the destination to the source. For credit cards the direction is reversed, because the balance is the outstanding debt.

| Status | When |
|--------|------|
| `204` | The transaction was deleted and balances were restored |
| `400` | The money can no longer be taken back, for example the income was already spent, or the purchase on a credit card was already paid off. Nothing is changed |
| `401` | The request is not authenticated |
| `404` | The transaction does not exist or belongs to another user |

#### Categories
- `GET /api/categories` — List expense/income categories
- `GET /api/categories/{categoryId}` — Retrieve category
- `POST /api/categories` — Create category
- `PUT /api/categories/{categoryId}` — Update category
- `DELETE /api/categories/{categoryId}` — Delete category

#### Financial Goals
- `GET /api/financial-goals` — List goals
- `GET /api/financial-goals/{goalId}` — Retrieve goal
- `POST /api/financial-goals` — Create goal
- `PUT /api/financial-goals/{goalId}` — Update goal
- `POST /api/financial-goals/{goalId}/archive` — Archive goal
- `GET /api/financial-goals/{financialGoalId}/Contribution` — List contributions of a goal

#### Goal Contributions
- `POST /api/goal-contributions` — Contribute money to a goal from an account
- `GET /api/goal-contributions/{goalId}` — List contributions of a goal

#### Goal Contribution Releases
- `POST /api/goal-contribution-release` — Release previously contributed money back to an account
- `GET /api/goal-contribution-release/{releaseId}` — Retrieve a release

#### Reports
- `GET /api/reports/income-vs-expense` — Total income, total expense and net balance for a period
- `GET /api/reports/monthly-summery` — Income and expense per month for a given `year` (the route is spelled `summery` in the code)
- `GET /api/reports/category-breakdown` — Totals per category for a period

> Budgets, standalone transfers (transfers are recorded through `POST /api/transactions`) and AI features are modelled in the domain or planned, but have no HTTP endpoints yet.

### OpenAPI / Swagger

In the Development environment the OpenAPI document is served at `/openapi/v1.json` and Swagger UI at `/swagger`. For example, `http://localhost:5120/openapi/v1.json`.

## 🧪 Testing

### Running Tests

Test projects live at the repository root (`SpendWise.Domain.Tests` and `SpendWise.Application.Test`) and are part of `SpendWise.slnx`. To run all tests:

```bash
dotnet test
```

### Testing Strategy

- **Domain Tests** — Entities and value objects (`SpendWise.Domain.Tests`)
- **Application Tests** — Handlers and validators (`SpendWise.Application.Test`)
- **Integration and API contract tests** — not written yet

## 📋 Project Structure

```
SpendWise/
├── src/
│   ├── SpendWise.Api/                    # Presentation layer
│   │   ├── Controllers/                  # HTTP endpoint handlers
│   │   ├── Middleware/                   # Cross-cutting concerns
│   │   ├── Program.cs                    # Startup & DI configuration
│   │   └── appsettings*.json             # Environment configuration
│   │
│   ├── SpendWise.Application/            # Business logic layer
│   │   ├── Features/                     # CQRS handlers (Queries/Commands)
│   │   ├── Common/                       # Shared behaviors, DTOs
│   │   └── Interfaces/                   # Service contracts
│   │
│   ├── SpendWise.Domain/                 # Domain model layer
│   │   ├── Entities/                     # Domain entities (User, Account, etc.)
│   │   └── Common/                       # Shared domain logic
│   │
│   └── SpendWise.Infrastructure/         # Data access layer
│       ├── Persistence/                  # DbContext, migrations, repositories
│       └── DependencyInjection.cs        # Infrastructure service registration
│
├── SpendWise.Domain.Tests/               # Domain unit tests
├── SpendWise.Application.Test/           # Application unit tests
├── docs/                                 # Domain rules, DevOps roadmap
├── Dockerfile                            # API container image
├── postgresql-initial.sql                # Generated PostgreSQL schema
├── .github/                              # GitHub Actions workflows
├── SpendWise.slnx                        # Solution manifest
├── README.md                             # This file
├── CONTRIBUTING.md                       # Contribution guide
└── .gitignore
```

## 🔒 Security Considerations

### Current State
- JWT (RS256) access tokens with rotating validation keys, plus a refresh token in an HttpOnly cookie
- ASP.NET Core Identity with a password policy and account lockout
- All endpoints require authentication by default (fallback policy)
- Entity-level ownership checks (users can only access their own data)
- Input validation via FluentValidation
- Central error handling that returns RFC 7807 problem details

### Planned Enhancements
- Role-based access control (RBAC)
- Rate limiting on API endpoints
- Audit logging for financial transactions

## 📈 Roadmap

### Phase 1: MVP Foundation (Current)
- [x] Clean Architecture setup
- [x] Domain entity definitions
- [x] Authentication (register, login, refresh, logout)
- [x] Accounts, categories and transactions (including delete with balance restore)
- [x] Financial goals, contributions and releases
- [x] Reports (income vs expense, monthly summary, category breakdown)
- [x] PostgreSQL persistence and migrations
- [x] CI, CodeQL and Docker image publishing
- [ ] Budgets endpoints
- [ ] Integration and API tests

### Phase 2: Feature Richness
- [ ] Advanced reporting and analytics
- [ ] Budget tracking and alerts
- [ ] Recurring transactions
- [ ] Data export (PDF, CSV)

### Phase 3: AI & Intelligence
- [ ] Voice transaction recording
- [ ] Transaction categorization via ML
- [ ] Spending pattern analysis
- [ ] Personalized financial insights
- [ ] Anomaly detection

### Phase 4: Scale & Performance
- [ ] Distributed caching (Redis)
- [ ] Event sourcing for transactions
- [ ] Background job processing (Hangfire)
- [ ] Database query optimization
- [ ] Load testing and benchmarking

## 🤝 Contributing

SpendWise is mentored by a Microsoft engineer and follows enterprise software engineering practices.

### Before You Start
1. Familiarize yourself with [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) and [CQRS patterns](https://docs.microsoft.com/en-us/azure/architecture/patterns/cqrs)
2. Review existing handlers in `SpendWise.Application/Features/`
3. Ensure all code follows C# coding conventions and runs through formatters

### Development Workflow

1. **Create a branch from `main`** (see [CONTRIBUTING.md](CONTRIBUTING.md) for naming):
   ```bash
   git checkout -b ja-add-transfer-validation
   ```

2. **Make your changes** following Clean Architecture principles:
   - Domain logic in `Domain/Entities/`
   - Use cases in `Application/Features/Queries` or `Application/Features/Commands/`
   - Validation in `Application/Common/Validators/`
   - Data access in `Infrastructure/Persistence/`

3. **Build and test locally:**
   ```bash
   dotnet build
   dotnet test
   ```

4. **Commit with clear messages:**
   ```bash
   git commit -m "Add transfer integrity validation"
   ```

5. **Push and create a Pull Request:**
   ```bash
   git push origin ja-add-transfer-validation
   ```

### Code Standards

- **Naming:** PascalCase for classes, properties; camelCase for parameters
- **Validation:** Use FluentValidation for all DTOs and commands
- **Error Handling:** Centralized via ExceptionHandlingMiddleware
- **Logging:** Use ILogger<T> injected via DI
- **Documentation:** XML comments on public API methods

### Pull Request Checklist

- [ ] Tests pass locally (`dotnet test`)
- [ ] Code builds without warnings (`dotnet build`)
- [ ] Follows Clean Architecture principles
- [ ] Includes XML documentation for public members
- [ ] Updates CHANGELOG.md if applicable
- [ ] Addresses any linting issues

## 📄 License

SpendWise is licensed under the [MIT License](LICENSE).

## 👥 Team
- **Organization:** [Productive Build Cycle](https://github.com/Productive-Build-Cycle)

## 📞 Support

For issues, questions, or feature requests:

1. **Check [existing issues](https://github.com/Productive-Build-Cycle/SpendWise/issues)** to avoid duplicates
2. **[Create a new issue](https://github.com/Productive-Build-Cycle/SpendWise/issues/new)** with:
   - Clear title and description
   - Steps to reproduce (for bugs)
   - Expected vs. actual behavior
   - Environment details (.NET version, OS, PostgreSQL version)

## 📚 Additional Resources

- [.NET Best Practices](https://docs.microsoft.com/en-us/dotnet/standard/design-guidelines/)
- [Entity Framework Core Documentation](https://docs.microsoft.com/en-us/ef/core/)
- [MediatR Documentation](https://github.com/jbogard/MediatR)
- [FluentValidation](https://docs.fluentvalidation.net/)
- [Clean Architecture Guide](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [CQRS Pattern](https://docs.microsoft.com/en-us/azure/architecture/patterns/cqrs)

---

**Last Updated:** December 2026  
**Status:** Active Development
