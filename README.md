# Invoice Builder (Modular Monolith Template)

## Project Description

This project is a modern, well-structured template for building maintainable Modular Monolith applications in .NET. It demonstrates how to organize code into separate modules that are loosely coupled yet deployed as a single application. The template shows proper domain modeling, clean separation of concerns, and smart handling of cross-module communication - all without overwhelming complexity. 

## Modules Description

The application consists of 2 main modules:

- **Users Module**: Handles user authentication and authorization using JWT tokens
- **Invoice Builder Module**: Manages the full invoice lifecycle from creation to delivery (with PDF export)

**Common Packages:** Contains shared libraries, utilities, and interfaces used across modules

## NuGet Packages

- **FluentValidation**: Provides a fluent interface for building strongly-typed validation rules
- **Entity Framework Core**: ORM for database access with clean separation of persistence concerns
- **ASP.NET Core**: Web framework for building REST APIs (Minimal APIs are being used)
- **OpenTelemetry**: Collects metrics, logs, and traces for observability
- **Swagger/OpenAPI**: Generates API documentation with a testable UI

## Docker Setup

The application uses Docker Compose to run all required services:

1. **shipping-invoice-builder**: Main application container built from the ./InvoiceBuilder.Host/Dockerfile
2. **postgres**: PostgreSQL database for storing all module data
3. **seq**: Structured logging platform for centralized log collection and analysis
4. **jaeger**: Distributed tracing system for tracking requests across modules

### Running the Project

1. Ensure Docker and Docker Compose are installed
2. Navigate to the project root directory
3. Run `docker-compose up -d`
4. Access the API at http://localhost:5000/swagger
5. Access Seq dashboard at http://localhost:8081
6. Access Jaeger UI at http://localhost:16686

The configuration includes:
- OpenTelemetry export to Jaeger for distributed tracing
- PostgreSQL with persistent volume mounted at ./docker_data/pgdata
- Seq with persistent volume mounted at ./docker_data/seq
- All services connected via a bridge network named docker-web

## Project Structure

- **/src**: Main source code directory
  - **/InvoiceBuilder.Host**: Entry point for the application that configures and runs all modules
  - **/Common**: Shared abstractions, extensions, and utilities
  - **/Users**: Authentication and user management
  - **/Invoices**: Invoices management 

Each module follows a consistent structure with dedicated projects for:
- **Domain**: Core business logic, entities, and rules
- **Features**: Application use cases organized as vertical slices
- **Infrastructure**: External dependencies and persistence
- **Tests.Unit**: Unit tests for isolated components
- **Tests.Integration**: Integration tests for complete features

## API Endpoints

### Users Module
- `POST /api/users/register`: Register a new user
- `POST /api/users/login`: Authenticate and receive JWT token

### Invoices Module
- `POST /api/invoices`: Create a new invoice
- `GET /api/invoices/{id}`: Get invoice by id


## Seeding & Migrations

The application includes development seeding to populate test data:

- **UserSeedService**: Creates default users for testing (admin@test.com/Test1234!)

Migrations run automatically in development mode with `context.Database.Migrate()` ensuring the database schema is up-to-date when the application starts.

## Architecture

### Vertical Slices with Clean Architecture

The project uses a combination of Vertical Slices and Clean Architecture:

- **Vertical Slices**: Features are organized by business functionality rather than technical layers
- **Clean Architecture**: Core domain is isolated from infrastructure concerns

### Key Architecture Decisions

- **Manual Handlers**: Simple handler pattern used instead of MediatR to reduce unnecessary abstractions
- **Direct EF Core Usage**: Entity Framework Core is used directly in use cases without Repository and Unit of Work patterns
  - Features: Simpler code, better query optimization, natural transaction boundaries
  - EF Core already provides a unit of work and repository pattern

- **Manual Mapping**: Direct mapping between DTOs and domain objects for simplicity and control
- **Result Pattern**: Custom implementation that returns success or detailed errors without exceptions
- **Fluent Validation**: Provides clear, strongly-typed validation rules for all inputs

### Observability

- **OpenTelemetry (OTEL)**: Instrument code for metrics, logs, and traces
- **Seq**: Centralized structured logging
- **Jaeger**: Visualize request flows across modules

## Development Configuration

The project includes several key configuration files that standardize development practices:

- **.editorconfig**: Enforces consistent coding styles across different editors and IDEs
  - Sets tab/space preferences, line endings, and trailing whitespace rules
  - Configures C# code style and formatting rules
  - Customizes code analyzer severity levels

- **Directory.Build.props**: Centralizes common build properties for all projects
  - Enables nullable reference types, implicit usings, and warning-as-error settings
  - Adds code analyzers (Meziantou, SonarAnalyzer, Roslynator) to improve code quality
  - Enforces code style rules during build

- **Directory.Packages.props**: Centralizes NuGet package version management
  - Ensures consistent package versions across all projects
  - Simplifies updates by changing versions in a single location

### Documentation
```bash
# Generate architecture documentation (requires docToolchain)
./docs/dtcw generateHTML
./docs/dtcw generatePDF
```
