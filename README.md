# SmartHome — IoT Smart Home Management System

A full-stack web application for managing smart home devices, rooms, and users across multiple homes and companies. Built with a clean, layered architecture using .NET 8 and Angular 18.

## Tech Stack

**Backend:** C# · .NET 8 · ASP.NET Core Web API · Entity Framework Core 8 · SQL Server  
**Frontend:** Angular 18 · TypeScript · Bootstrap 5  
**Infrastructure:** Docker · GitHub Actions (CI/CD) · NDepend (code analysis)

## Features

- **Multi-tenant homes** — admins can manage multiple homes, each with rooms and members
- **Device management** — supports cameras, lamps, sensors, and custom IoT devices
- **Role-based access control** — separate roles for home owners, company owners, and admins with a fine-grained permission matrix
- **Notifications** — real-time device state notifications per room
- **Plugin-based validators** — extensible validator system via reflection and dynamic assembly loading
- **Importers** — plugin architecture for importing devices from external sources
- **Company management** — multi-company support with device catalog per company

## Architecture

The backend follows a **Clean Architecture** layered approach:

```
SmartHome.WebApi          → REST API controllers, filters, DTOs
SmartHome.LogicaNegocio   → Business logic (Strategy + Factory patterns)
SmartHome.Persistencia    → EF Core repository, migrations, DbContext
SmartHome.CargarImplementacion → Dynamic plugin loader via reflection
```

The frontend is organized into feature modules (homes, devices, companies, etc.) with a dedicated service layer for all HTTP communication.

## Running Locally

### Prerequisites
- [.NET 8 SDK](https://dotnet.microsoft.com/download)
- [Node.js 20+](https://nodejs.org) and [Angular CLI](https://angular.io/cli)
- SQL Server (or Docker)

### Backend

1. Update the connection string in `src/SmartHome.WebApi/appsettings.json`
2. Apply migrations:
   ```bash
   cd src/SmartHome.WebApi
   dotnet ef database update
   ```
3. Run the API:
   ```bash
   dotnet run --project src/SmartHome.WebApi
   ```

### Using Docker

```bash
docker compose up
```

### Frontend

```bash
cd SmartHomeWeb
npm install
ng serve
```

The app will be available at `http://localhost:4200`.

## Running Tests

```bash
dotnet test
```

Tests are split across three projects covering business logic, persistence, and the API layer.

## My Role

I contributed across the full stack — backend API design and implementation, business logic with the Strategy and Factory patterns, EF Core persistence layer, Angular frontend (components, services, routing), and the plugin-based validator and importer systems.
