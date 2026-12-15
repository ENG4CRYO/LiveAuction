# LiveAuction

A .NET 10 Clean Architecture REST API backend for a real-time auction platform, featuring PostgreSQL persistence, OTP-verified authentication, Firebase App Check, client version enforcement, rate limiting, background email delivery, and Scalar API documentation.

![.NET 10](https://img.shields.io/badge/.NET-10.0-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Web%20API-512BD4?logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-EF%20Core%2010-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![xUnit](https://img.shields.io/badge/Tests-xUnit%20%2B%20NetArchTest-5C2D91)

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Configuration](#configuration)
  - [Running Locally](#running-locally)
  - [Database Migrations](#database-migrations)
  - [Running with Docker](#running-with-docker)
- [API Documentation & Endpoints](#api-documentation--endpoints)
  - [Authentication](#authentication)
  - [User Profile](#user-profile)
  - [Application Status](#application-status)
  - [System & Documentation](#system--documentation)
  - [Required & Optional Headers](#required--optional-headers)
- [Testing](#testing)
- [CI/CD](#cicd)
- [Author](#author)

## Overview

**LiveAuction** is a layered, production-oriented ASP.NET Core 10 Web API built around Clean Architecture principles. It models core auction domain entities (`ApplicationUser`, `Auction`, `Bid`, `Category`, and `RefreshToken`) on PostgreSQL with EF Core 10 and ASP.NET Core Identity, and separates data access into Read/Write repositories coordinated by a Unit of Work.

The API is designed to serve mobile and web clients with defense-in-depth middleware: Firebase App Check verification, remote app version/maintenance gating, IP-based fixed-window rate limiting, HTTP security headers, Brotli/Gzip response compression, structured Serilog logging, and asynchronous background email processing.

## Key Features

- **Clean Architecture with Architecture Tests**: Strict dependency boundaries across `Core`, `Application`, `Infrastructure`, and `API`, verified automatically with `NetArchTest.Rules`.
- **OTP-Verified Auth & JWT Refresh Rotation**: Two-step OTP email verification for both account registration and password reset, paired with short-lived JWT access tokens and revocable refresh tokens.
- **Read/Write Repository & Unit of Work**: Generic read/write repositories (`IGenericReadRepository<T>`, `IGenericWriteRepository<T>`), specialized `IAuctionReadRepository`, and `IUnitOfWork` over `AppDbContext`.
- **Optimistic Concurrency on Auctions**: `Auction` entities include a `RowVersion` concurrency token alongside `EnAuctionStatus` lifecycle states (`Pending`, `Active`, `Finished`, `Sold`).
- **Firebase App Check Middleware**: Validates `X-Firebase-AppCheck` JWTs against Firebase's JWKS endpoint (cached for 24 hours) in non-Development environments.
- **App Version & Maintenance Gate**: `AppVersionCheckMiddleware` inspects the `X-App-Version` header and enforces maintenance mode (`503`), banned versions (`403`), and mandatory updates (`426`), complemented by `/liveauction/AppStatus/check`.
- **Background Email Queue**: Non-blocking SMTP delivery backed by a bounded `System.Threading.Channels` queue (`EmailQueue`, capacity 100) consumed by `EmailBackgroundWorker`.
- **IP-Based Rate Limiting**: Fixed-window policies returning `429 Too Many Requests`—`AuthLimiter` (5 requests / 30s per IP) on authentication endpoints and `IpLimiter` (200 requests / 10s per IP) on general endpoints.
- **API Versioning & Scalar UI**: URL-segment and `X-Api-Version` header versioning (`v1.0`) with interactive OpenAPI documentation via Scalar at `/scalar/v1`.
- **Observability & Hardening**: Serilog console + daily rolling file logs, `/health` endpoint (server + EF Core `AppDbContext` check), `NetEscapades.AspNetCore.SecurityHeaders` (HSTS + CSP in Production), and Brotli/Gzip response compression.

## Architecture

```mermaid
flowchart LR
    Client["Mobile / Web Client"] --> Pipeline["API Middleware Pipeline"]

    subgraph API["LiveAuction.API"]
        Pipeline --> ErrorMW["GlobalErrorHandlerMiddleware"]
        ErrorMW --> AppCheck["FirebaseAppCheckMiddleware"]
        AppCheck --> Security["CORS, Security Headers & Rate Limiting"]
        Security --> VersionMW["AppVersionCheckMiddleware"]
        VersionMW --> AuthMW["JWT Auth & Controllers (V1)"]
        AuthMW --> Scalar["Scalar / OpenAPI & Health Checks"]
    end

    subgraph App["LiveAuction.Application"]
        Services["Auth, AppStatus & UserProfile Services"]
        Validation["FluentValidation & AutoMapper"]
        Interfaces["Repository, UoW & Email Interfaces"]
    end

    subgraph Core["LiveAuction.Core"]
        Entities["Entities: ApplicationUser, Auction, Bid, Category, RefreshToken"]
        Enums["EnAuctionStatus & AspRoles"]
    end

    subgraph Infra["LiveAuction.Infrastructure"]
        DbContext["AppDbContext (EF Core + Identity)"]
        Repos["Read/Write Repositories & UnitOfWork"]
        MailBg["EmailQueue (Channel) & EmailBackgroundWorker"]
    end

    AuthMW --> Services
    Services --> Validation
    Services --> Interfaces
    Interfaces -.-> Repos
    Interfaces -.-> MailBg
    Repos --> DbContext
    DbContext --> DB[("PostgreSQL")]
    MailBg --> SMTP["SMTP Server"]
    AppCheck --> Firebase["Firebase App Check JWKS"]
    App --> Core
    Infra --> Core
```

## Tech Stack

| Category | Technology |
| --- | --- |
| Runtime & Framework | .NET 10 (`net10.0`), ASP.NET Core Web API |
| Database & ORM | PostgreSQL, Entity Framework Core 10, `Npgsql.EntityFrameworkCore.PostgreSQL` |
| Identity & Auth | ASP.NET Core Identity (`Guid` keys), JWT Bearer, Firebase Admin SDK (`FirebaseAdmin`) |
| Validation & Mapping | `FluentValidation`, `SharpGrip.FluentValidation.AutoValidation.Mvc`, `AutoMapper` |
| API Docs & Versioning | `Microsoft.AspNetCore.OpenApi`, `Scalar.AspNetCore`, `Asp.Versioning.Mvc` |
| Logging & Health | `Serilog.AspNetCore` (Console + File sinks), EF Core Health Checks |
| Security & Performance | `NetEscapades.AspNetCore.SecurityHeaders`, ASP.NET Core Rate Limiting, Brotli/Gzip Compression |
| Background Processing | `System.Threading.Channels`, `BackgroundService`, `System.Net.Mail` (SMTP) |
| Testing | `xUnit`, `FluentAssertions`, `NetArchTest.Rules`, `coverlet.collector` |
| Containerization & CI/CD | Docker (`dotnet/sdk:10.0`, `dotnet/aspnet:10.0`), GitHub Actions |

## Project Structure

```text
LiveAuction/
├── .github/
│   └── workflows/
│       └── deploy.yml                       # Docker build/push + SSH deployment workflow
├── Dockerfile                               # Multi-stage .NET 10 Dockerfile (context: ./LiveAuction)
├── LiveAuction.slnx                         # Root solution (API, App, Core, Infra, Tests)
├── LiveAuction/
│   ├── LiveAuction.API/
│   │   ├── Controllers/V1/                  # AuthController, AppStatusController, UserProfileController
│   │   ├── Extensions/                      # OpenAPI, Versioning, RateLimiter, CORS, Health, Serilog, SecurityHeaders
│   │   ├── Factories/                       # CustomResultFactory (FluentValidation error formatting)
│   │   ├── Middlewares/                     # GlobalErrorHandler, FirebaseAppCheck, AppVersionCheck
│   │   ├── Properties/launchSettings.json   # Local HTTP (5081) & HTTPS (7231) profiles
│   │   ├── appsettings.json                 # Configuration template
│   │   └── Program.cs                       # App bootstrap, auto-migration, middleware pipeline
│   ├── LiveAuction.Application/
│   │   ├── Common/                          # ApiResponse<T>, PagedList
│   │   ├── Dtos/                            # Auth, AppStatus, UserProfile DTOs
│   │   ├── Helpers/                         # JWT, TokenHelper, EmailTemplateHelper, ScalarDocumentInfo
│   │   ├── Interfaces/                      # Service, Repository (Read/Write), UoW, Email interfaces
│   │   ├── Profiles/                        # AutoMapper AuthProfile
│   │   ├── Services/                        # AuthService, AppStatusService, UserProfileService
│   │   └── Validators/                      # FluentValidation validators for Auth DTOs
│   ├── LiveAuction.Core/
│   │   ├── Constants/                       # AspRoles (Admin, User)
│   │   ├── Entities/                        # ApplicationUser, Auction, Bid, Category, RefreshToken, IEntity
│   │   ├── Enums/                           # EnAuctionStatus
│   │   └── Settings/                        # MailSettings
│   └── LiveAuction.Infrastructure/
│       ├── Data/                            # AppDbContext
│       ├── EntityConfigurations/            # EF Core Fluent API configurations
│       ├── Migrations/                      # EF Core migrations (InitialCreate, SeedRole, AddedSearchCountToCategory)
│       ├── Repositories/                    # GenericRead/Write, AuctionReadRepository, UnitOfWork
│       └── Services/                        # EmailService, Background/EmailQueue, EmailBackgroundWorker
└── LiveAuction.Tests/
    └── Architecture/
        └── ArchitectureTests.cs             # NetArchTest Clean Architecture & naming rules
```

## Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [PostgreSQL](https://www.postgresql.org/download/) (14+ recommended)
- (Optional) [Docker](https://www.docker.com/) for containerized execution
- (Optional, Production) Firebase Admin SDK service account JSON placed at `secrets/firebase-adminsdk.json` relative to the API working directory

### Configuration

Configure `LiveAuction/LiveAuction.API/appsettings.json` (or use `dotnet user-secrets` / environment variables) with your values:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Database=liveauction;Username=postgres;Password=YOUR_DB_PASSWORD"
  },
  "JWT": {
    "Key": "YOUR_SUPER_SECRET_JWT_KEY_AT_LEAST_32_CHARS",
    "Issuer": "LiveAuction",
    "Audience": "LiveAuctionClients",
    "AccessTokenValidityInMinutes": 60,
    "RefreshTokenValidityInDays": 7
  },
  "AllowedOrigins": [
    "http://localhost:3000",
    "http://localhost:4200"
  ],
  "EnableScalar": true,
  "SecurityHeaders": {
    "EnableHsts": false
  },
  "DomainUrl": "https://localhost:7231",
  "MailSettings": {
    "Email": "your-email@example.com",
    "DisplayName": "Live Auction Support",
    "Password": "YOUR_SMTP_PASSWORD",
    "Host": "smtp.gmail.com",
    "Port": 587
  },
  "AppStatus": {
    "GlobalMinVersion": "1.0.0",
    "CurrentVersion": "1.2.0",
    "IsMaintenanceMode": false,
    "MaintenanceMessage": "The application is currently under maintenance. Please try again later.",
    "UpdateRequiredMessage": "A new version of the application is available. Please update to continue using the app.",
    "StoreUrlAndroid": "https://play.google.com/store/apps/details?id=YOUR_APP_ID",
    "StoreUrliOS": "https://apps.apple.com/app/YOUR_APP_ID",
    "BannedVersions": "0.3.0, 1.3.1",
    "BannedMessage": "This version contains a technical issue and has been discontinued to protect your account. Please update immediately."
  }
}
```

> **Note:** In `Development`, `FirebaseAppCheckMiddleware` is bypassed automatically and CORS uses the permissive `AllowAll` policy.

### Running Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/ENG4CRYO/LiveAuction.git
   cd LiveAuction
   ```

2. Restore dependencies and run the API:

   ```bash
   dotnet restore LiveAuction.slnx
   dotnet run --project LiveAuction/LiveAuction.API
   ```

3. By default (`launchSettings.json`), the API listens on:
   - **HTTP**: `http://localhost:5081`
   - **HTTPS**: `https://localhost:7231`
   - **Scalar API Reference**: `http://localhost:5081/scalar/v1` (or `https://localhost:7231/scalar/v1`)
   - **Health Check**: `http://localhost:5081/health`

### Database Migrations

On startup, `Program.cs` automatically checks for pending EF Core migrations and applies them to PostgreSQL. To manage migrations manually with the EF Core CLI:

```bash
# Apply existing migrations
dotnet ef database update \
  --project LiveAuction/LiveAuction.Infrastructure \
  --startup-project LiveAuction/LiveAuction.API

# Add a new migration
dotnet ef migrations add <MigrationName> \
  --project LiveAuction/LiveAuction.Infrastructure \
  --startup-project LiveAuction/LiveAuction.API
```

### Running with Docker

The root `Dockerfile` expects `./LiveAuction` as its build context (matching `.github/workflows/deploy.yml`). Run `docker build` from the repository root with `./LiveAuction` as the context:

```bash
docker build -f Dockerfile -t liveauction:v1 ./LiveAuction
```

Run the container with environment variables (or an `.env` file) and mount your Firebase credentials if running in Production:

```bash
docker run -d \
  --name liveauction_api \
  -p 5000:8080 \
  -e ASPNETCORE_URLS=http://+:8080 \
  -e ASPNETCORE_ENVIRONMENT=Production \
  -e ConnectionStrings__DefaultConnection="Host=YOUR_DB_HOST;Port=5432;Database=liveauction;Username=postgres;Password=YOUR_DB_PASSWORD" \
  -e JWT__Key="YOUR_SUPER_SECRET_JWT_KEY_AT_LEAST_32_CHARS" \
  -e JWT__Issuer="LiveAuction" \
  -e JWT__Audience="LiveAuctionClients" \
  -e MailSettings__Email="your-email@example.com" \
  -e MailSettings__Password="YOUR_SMTP_PASSWORD" \
  -v "$(pwd)/secrets:/app/secrets:ro" \
  liveauction:v1
```

## API Documentation & Endpoints

Interactive documentation is available via Scalar at `/scalar/v1` (OpenAPI spec at `/openapi/v1.json`). All endpoints return a standardized `ApiResponse<T>` envelope.

### Authentication

Base route: `/liveauction/Auth` | Rate limit: `AuthLimiter` (5 requests / 30s per IP)

| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/liveauction/Auth/request-register-otp` | Public | Sends a registration OTP to the provided email address |
| `POST` | `/liveauction/Auth/verify-register-otp` | Public | Verifies the registration OTP and returns a registration token |
| `POST` | `/liveauction/Auth/register` | Public | Creates a new user account and returns JWT + refresh token |
| `POST` | `/liveauction/Auth/login` | Public | Authenticates user credentials and issues JWT + refresh token |
| `POST` | `/liveauction/Auth/refresh-token` | Public | Validates and rotates a refresh token, issuing a new token pair |
| `POST` | `/liveauction/Auth/logout` | Public | Revokes the provided refresh token |
| `POST` | `/liveauction/Auth/forgot-password-otp` | Public | Sends a password reset OTP to the user's email |
| `POST` | `/liveauction/Auth/verify-password-otp` | Public | Verifies the password reset OTP and returns a reset token |
| `POST` | `/liveauction/Auth/reset-password` | Public | Resets the user's password using the reset token |

### User Profile

Base route: `/liveauction/UserProfile` | Rate limit: `IpLimiter` (200 requests / 10s per IP)

| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/liveauction/UserProfile` | Bearer JWT | Retrieves the authenticated user's profile and auction statistics (`TotalItems`, `SoldItems`, `AvgPrice`) |

### Application Status

Base route: `/liveauction/AppStatus` | Rate limit: `IpLimiter` (200 requests / 10s per IP) | Exempt from App Check & App Version middleware

| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/liveauction/AppStatus/check` | Public | Checks maintenance mode, banned versions, mandatory updates, and store URLs (`?clientVersion=1.0.0&os=android\|ios`) |

### System & Documentation

| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| `GET` | `/health` | Public | Returns JSON health report for the server and PostgreSQL `AppDbContext` |
| `GET` | `/scalar/v1` | Public | Interactive Scalar API Reference UI |
| `GET` | `/openapi/v1.json` | Public | OpenAPI specification document |

### Required & Optional Headers

| Header | Scope | Description |
| --- | --- | --- |
| `Authorization` | Protected endpoints | `Bearer <JWT>` access token |
| `X-Firebase-AppCheck` | Non-Development environments | Firebase App Check JWT (exempt on `/scalar`, `/openapi`, `/swagger`, `/liveauction/appstatus`) |
| `X-App-Version` | All non-exempt endpoints | Client semver string (defaults to `1.0.0` if omitted) checked by `AppVersionCheckMiddleware` |
| `X-Api-Version` | Optional | API version selector (defaults to `1.0`) |

## Testing

The `LiveAuction.Tests` project uses **xUnit**, **FluentAssertions**, and **NetArchTest.Rules** to enforce Clean Architecture layer isolation and naming conventions:

- `LiveAuction.Core` has no dependencies on `Application`, `Infrastructure`, or `API`
- `LiveAuction.Application` has no dependencies on `Infrastructure` or `API`
- `LiveAuction.Infrastructure` has no dependencies on `API`
- API controllers do not depend directly on `LiveAuction.Infrastructure.Repositories`
- Service implementations follow the `*Service` naming convention

Run the test suite from the repository root:

```bash
dotnet test LiveAuction.slnx
```

## CI/CD

The GitHub Actions workflow in `.github/workflows/deploy.yml` runs automatically on every push to `master`:

1. **Build & Push (`build-and-push`)**: Builds the root `Dockerfile` using `./LiveAuction` as the Docker build context and pushes `<DOCKER_USERNAME>/liveauction:v1` to Docker Hub.
2. **Deploy (`deploy-to-server`)**: Connects to the target server over SSH, generates a `docker-compose.yml` (mapping port `5000:8080`, loading `.env`, mounting `./secrets:/LiveAuction/secrets`), pulls the latest image, restarts the service, and prunes unused images.

Required GitHub repository secrets: `DOCKER_USERNAME`, `DOCKER_PASSWORD`, `HOST_IP`, `HOST_USER`, `SSH_PRIVATE_KEY`.

## Author

**Mustafa Aqeel** - [@ENG4CRYO](https://github.com/ENG4CRYO)
