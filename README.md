# Product Management API

A RESTful CRUD API for managing products, built with **ASP.NET Core 8** following **Clean Architecture** and the **Generic Repository** pattern.

The project focuses on clean structure: each layer has a single responsibility, and dependencies point inward toward the domain.

---

## Tech Stack

- ASP.NET Core 8 Web API, C#
- Entity Framework Core 8 (Code First, Migrations)
- SQL Server
- Swagger (Swashbuckle)

## Architecture

The solution is split into four projects:

```
ProductManagement.sln
├── ProductManagement.Domain          # Entities (no dependencies)
├── ProductManagement.Application     # DTOs, interfaces, and services (business logic)
├── ProductManagement.Infrastructure  # EF Core DbContext, repositories, and migrations
└── ProductManagement.API             # Controllers, DI setup, and Swagger
```

**Dependency flow**

```
API  →  Application  →  Domain
API  →  Infrastructure  →  Application  →  Domain
```

- **Domain** holds the core `Product` entity and depends on nothing.
- **Application** defines the contracts (`IGenericRepository<T>`, `IProductService`) and the business logic, without depending on EF Core.
- **Infrastructure** implements those contracts with EF Core and SQL Server.
- **API** exposes the endpoints and wires everything together through dependency injection.

## Key Concepts

- **Clean Architecture**: separation of concerns across independent layers
- **Generic Repository Pattern**: one reusable `GenericRepository<T>` for data access
- **Service Layer**: business logic kept out of the controllers
- **DTOs**: `CreateProductDto` and `UpdateProductDto` separate API input from the entity
- **Dependency Injection**: built-in ASP.NET Core DI container
- **Async/Await**: asynchronous data access throughout

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products` | Get all products |
| GET | `/api/products/{id}` | Get a product by ID |
| POST | `/api/products` | Create a new product |
| PUT | `/api/products/{id}` | Update an existing product |
| DELETE | `/api/products/{id}` | Delete a product |

## Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server (LocalDB, Express, or Developer edition)
- EF Core CLI: `dotnet tool install --global dotnet-ef`

### 1. Clone the repository

```bash
git clone https://github.com/malakammar/ProductManagement.git
cd ProductManagement
```

### 2. Set the connection string

Update `DefaultConnection` in `ProductManagement.API/appsettings.json` to point to your SQL Server instance.

### 3. Apply migrations

```bash
dotnet ef database update --project ProductManagement.Infrastructure --startup-project ProductManagement.API
```

### 4. Run the API

```bash
dotnet run --project ProductManagement.API
```

Open `https://localhost:<port>/swagger` to test the endpoints.

## Author

**Malak Ammar**, Junior .NET Backend Developer
[LinkedIn](https://linkedin.com/in/malak-ammar-920a22229) · [GitHub](https://github.com/malakammar)
