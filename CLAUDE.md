# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Modular Monolith application template demonstrating clean architecture with vertical slices. The project consists of a .NET backend API and a React frontend, deployed together using Docker Compose.

**Main Modules:**
- **Users Module**: JWT-based authentication and authorization
- **Invoices Module**: Full invoice lifecycle management with PDF export
- **Common Packages**: Shared abstractions, utilities, and infrastructure

## Development Commands

### Backend (.NET)

Working directory for all backend commands: `src/backend/`

```bash
# Build the solution
dotnet build InvoiceBuilder.sln

# Run the backend locally (requires PostgreSQL running)
dotnet run --project InvoiceBuilder.Host/InvoiceBuilder.Host.csproj

# Run tests (when implemented)
dotnet test InvoiceBuilder.sln

# Add EF Core migrations (replace MODULE_NAME)
dotnet ef migrations add MigrationName --project MODULE_NAME/MODULE_NAME.Infrastructure/MODULE_NAME.Infrastructure.csproj --startup-project InvoiceBuilder.Host/InvoiceBuilder.Host.csproj

# Apply migrations manually
dotnet ef database update --project MODULE_NAME/MODULE_NAME.Infrastructure/MODULE_NAME.Infrastructure.csproj --startup-project InvoiceBuilder.Host/InvoiceBuilder.Host.csproj
```

### Frontend (React + Vite)

Working directory for all frontend commands: `src/frontend/`

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Lint code
npm run lint

# Preview production build
npm run preview
```

### Docker

Working directory: `src/backend/`

```bash
# Start all services (app, postgres, seq, jaeger)
docker-compose up -d

# Stop all services
docker-compose down

# View logs
docker-compose logs -f shipping-invoice-builder

# Rebuild and restart
docker-compose up -d --build
```

**Service URLs:**
- Backend API: http://localhost:50000
- Swagger UI: http://localhost:50000/swagger
- Frontend: http://localhost:5173 (dev) or configured in deployment
- PostgreSQL: localhost:5432 (user: admin, password: admin, db: modular_monolith)
- Seq (logs): http://localhost:8081
- Jaeger (tracing): http://localhost:16686

## Architecture

### Modular Monolith with Vertical Slices

The codebase uses **Vertical Slice Architecture** organized into independent modules. Each module is self-contained with its own domain, features, and infrastructure.

**Module Structure:**
```
ModuleName/
├── Modules.ModuleName.Domain/          # Core entities, value objects, domain events
├── Modules.ModuleName.Features/        # Use cases organized by feature (vertical slices)
│   ├── Features/
│   │   ├── FeatureName/
│   │   │   ├── Operation.Endpoint.cs   # Minimal API endpoint
│   │   │   ├── Operation.Handler.cs    # Business logic handler
│   │   │   └── Operation.Validators.cs # FluentValidation rules
│   └── DependencyInjection.cs          # Module registration
└── Modules.ModuleName.Infrastructure/  # EF Core DbContext, migrations, repositories
```

### Key Design Patterns

1. **Manual Handlers (No MediatR)**: Each feature has a handler interface/implementation for simplicity
   - Handlers implement `IHandler` marker interface
   - Each handler has a specific interface (e.g., `ILoginUserHandler`)
   - Registered automatically via assembly scanning

2. **Direct EF Core Usage**: No Repository/Unit of Work pattern
   - Features inject `DbContext` directly
   - EF Core already provides UoW through `SaveChangesAsync()`
   - Use transactions via `DbContext.Database.BeginTransactionAsync()` when needed

3. **Result Pattern**: All handlers return `Result<T>` or `Result`
   - Located in `Modules.Common.Domain.Results`
   - Use `Result.Success(value)` or `Result.Failure(error)`
   - Check with `result.IsError` and access `result.Value` or `result.Errors`

4. **Minimal API Endpoints**: Each feature defines its own endpoint
   - Implements `IApiEndpoint` interface
   - Auto-registered via `RegisterApiEndpointsFromAssemblyContaining()`
   - Endpoints handle validation and call handlers

5. **FluentValidation**: Input validation is explicit and strongly-typed
   - Each request has a corresponding validator class
   - Validators are auto-registered from assembly
   - Validation errors return ProblemDetails responses

### Module Registration

Each module must:
1. Define a `ModuleRegistration` class in `DependencyInjection.cs`
2. Register the module in `InvoiceBuilder.Host/Program.cs`:
   ```csharp
   builder.Services
       .AddUsersModule(builder.Configuration)
       .AddInvoicesModule(builder.Configuration);
   ```
3. Module infrastructure registers its `DbContext` and applies naming conventions

### Cross-Module Communication

Modules communicate via domain events:
- Event publishers/subscribers are in `Modules.Common.Domain.Events`
- Use `IEventPublisher` to publish events
- Subscribe to events in feature handlers

## Adding a New Feature

Follow the vertical slice pattern:

1. **Create feature folder** in `ModuleName.Features/Features/EntityName/`
2. **Define request/response** DTOs in `Operation.Endpoint.cs`
3. **Create handler**:
   ```csharp
   internal interface IOperationHandler : IHandler
   {
       Task<Result<Response>> HandleAsync(Request request, CancellationToken ct);
   }

   internal sealed class OperationHandler(Dependencies deps) : IOperationHandler
   {
       // Implementation
   }
   ```
4. **Create endpoint**:
   ```csharp
   public class OperationEndpoint : IApiEndpoint
   {
       public void MapEndpoint(WebApplication app)
       {
           app.MapPost("/api/route", Handle);
       }

       private static async Task<IResult> Handle(/* params */)
       {
           // Validate, call handler, return result
       }
   }
   ```
5. **Add validators** if needed
6. Features are auto-registered - no manual registration needed

## Configuration

### Backend Configuration
- **Database**: Connection strings in `appsettings.json`
- **JWT Auth**: Configure in `appsettings.json` under `AuthConfiguration`
- **Logging**: Serilog configuration writes to Console and Seq
- **Tracing**: OpenTelemetry exports to Jaeger

### Frontend Configuration
- **API URL**: Configured in `src/frontend/.env` as `VITE_API_URL`
- **Environment**: Default points to `http://localhost:50000` (Docker backend)

## Database

- **Provider**: PostgreSQL via EF Core
- **Migrations**: Auto-applied in Development mode on startup (`context.Database.Migrate()`)
- **Seeding**: `UserSeedService` creates default user (admin@test.com / Test1234!) in development
- **Naming**: Snake_case via `EFCore.NamingConventions` package

## Code Quality

The project enforces strict quality rules:
- **Nullable reference types** enabled
- **Warnings as errors** (`TreatWarningsAsErrors=true`)
- **Code analyzers**: Meziantou, SonarAnalyzer, Roslynator
- **Code style** enforced at build time
- **EditorConfig**: Comprehensive C# formatting rules in `.editorconfig`

## Frontend Structure

Built with React 19, TypeScript, Vite, and Tailwind CSS.

```
src/frontend/src/
├── components/     # Reusable UI components
├── pages/          # Page-level components
├── services/       # API clients (axios)
├── store/          # Zustand state management
├── types/          # TypeScript type definitions
├── hooks/          # Custom React hooks
└── utils/          # Helper functions
```

State management uses Zustand. API calls use axios and are centralized in `services/`.

## Common Patterns to Follow

1. **Never use MediatR** - use direct handler interfaces
2. **Never create Repository/UoW abstractions** - inject DbContext directly
3. **Always use Result pattern** - never throw exceptions for business logic failures
4. **Organize by feature, not layer** - keep all files for a feature together
5. **Use FluentValidation** - always validate input at the endpoint level
6. **Manual mapping** - no AutoMapper, map DTOs explicitly for clarity
7. **Async all the way** - all handlers and DB operations are async
