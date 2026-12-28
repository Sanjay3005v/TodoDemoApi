# TodoDemoApi

An ASP.NET Core 8.0 Web API for role-based ToDo task management with JWT authentication, BCrypt password hashing, Entity Framework Core (SQL Server), and Swagger/OpenAPI support.

## Overview

`TodoDemoApi` provides user authentication and task management endpoints with two roles:

- **Manager**: Can view all users and ToDos, create and assign tasks, update any task, and delete tasks.
- **Employee**: Can view their own user profile and view or update tasks assigned to them.

## Tech Stack & Dependencies

- **Runtime & Framework**: .NET 8.0 (`net8.0`), ASP.NET Core Web API (`Microsoft.NET.Sdk.Web`)
- **Database & ORM**:
  - `Microsoft.EntityFrameworkCore` (`8.0.25`)
  - `Microsoft.EntityFrameworkCore.SqlServer` (`8.0.25`)
  - `Microsoft.EntityFrameworkCore.Tools` (`8.0.25`)
  - `Microsoft.EntityFrameworkCore.InMemory` (`8.0.25`)
- **Authentication & Security**:
  - `Microsoft.AspNetCore.Authentication.JwtBearer` (`8.0.25`)
  - `BCrypt.Net-Next` (`4.1.0`)
- **API Documentation**:
  - `Swashbuckle.AspNetCore` (`6.6.2`) for Swagger / OpenAPI UI with JWT Bearer authorization
- **Root `package.json`**: Includes `bootstrap` (`^5.3.8`) and `react-router-dom` (`^7.13.2`)

## Project Structure

```text
TodoDemoApi/
├── TodoDemoApi.slnx                     # .NET solution file
├── package.json                         # Node dependencies (bootstrap, react-router-dom)
├── package-lock.json
└── TodoDemoApi/
    ├── TodoDemoApi.csproj               # Project configuration and NuGet packages
    ├── Program.cs                       # App startup, DI, JWT auth, Swagger, DB initialization
    ├── appsettings.json                 # Connection string and JWT configuration
    ├── appsettings.Development.json     # Development logging settings
    ├── TodoDemoApi.http                 # Sample HTTP request file
    ├── WeatherForecast.cs               # Default template model
    ├── Properties/
    │   └── launchSettings.json          # Launch profiles (http, https, IIS Express)
    ├── Controllers/
    │   ├── AuthController.cs            # /api/auth register & login endpoints
    │   ├── ToDosController.cs           # /api/todos role-based CRUD endpoints
    │   ├── UsersController.cs           # /api/users user query endpoints
    │   └── WeatherForecastController.cs # /weatherforecast sample endpoint
    ├── Data/
    │   └── AppDbContext.cs              # EF Core DbContext, entity relations, and seed data
    ├── Migrations/
    │   ├── 20260325063954_DBFirst.cs    # Initial database migration
    │   ├── 20260325063954_DBFirst.Designer.cs
    │   └── AppDbContextModelSnapshot.cs
    ├── Models/
    │   ├── ToDo.cs                      # ToDo entity
    │   └── User.cs                      # User entity
    ├── DTOs/
    │   ├── AuthDtos.cs                  # RegisterDto, LoginDto, AuthResponseDto
    │   ├── ToDoDtos.cs                  # CreateToDoDto, UpdateToDoDto, ToDoDto
    │   └── UserDtos.cs                  # UserDto
    └── Services/
        ├── IToDoService.cs / ToDoService.cs
        └── IUserService.cs / UserService.cs
```

## API Endpoints

### Authentication (`/api/auth`)

| Method | Route | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Public | Register a new user (`Username`, `Password`, `Role`). |
| `POST` | `/api/auth/login` | Public | Authenticate credentials and return a JWT token (`Token`, `UserId`, `Username`, `Role`). |

### ToDos (`/api/todos`)

All endpoints require a valid JWT Bearer token (`[Authorize]`).

| Method | Route | Role / Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/todos` | `Manager` / `Employee` | Managers retrieve all ToDos; Employees retrieve only tasks assigned to them. |
| `GET` | `/api/todos/{id}` | `Manager` or Assignee | Retrieve a specific ToDo by ID. |
| `POST` | `/api/todos` | `Manager` | Create and optionally assign a new ToDo item. |
| `PUT` | `/api/todos/{id}` | `Manager` or Assignee | Update a ToDo (`Title`, `Description`, `DueDate`, `IsCompleted`, `AssignedToUserId`). |
| `DELETE` | `/api/todos/{id}` | `Manager` | Delete a ToDo item by ID. |

### Users (`/api/users`)

All endpoints require a valid JWT Bearer token (`[Authorize]`).

| Method | Route | Role / Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/users` | `Manager` / `Employee` | Managers retrieve all users; Employees retrieve only their own user record. |
| `GET` | `/api/users/me` | Authenticated | Retrieve the currently authenticated user's details. |
| `GET` | `/api/users/{id}` | `Manager` or Self | Retrieve a user by ID. |

### Sample Endpoint

- `GET /weatherforecast` — Default ASP.NET Core WeatherForecast endpoint.

## Configuration & Seed Data

### App Settings (`TodoDemoApi/appsettings.json`)

- **`ConnectionStrings:constr`**: Configured for SQL Server LocalDB (`Server=(localdb)\MSSQLLocalDB;Database=ToDoappDB;Trusted_Connection=True;TrustServerCertificate=True;`).
- **`JwtSettings`**: Configures `Secret`, `Issuer` (`todo-demo`), and `Audience` (`todo-demo-audience`). Tokens expire after 4 hours.

### Seeded Users (`AppDbContext`)

On database creation (`db.Database.EnsureCreated()` in `Program.cs`), two demo users are seeded with BCrypt-hashed passwords:

| ID | Username | Password | Role |
| :--- | :--- | :--- | :--- |
| `1` | `manager1` | `Password123!` | `Manager` |
| `2` | `employee1` | `Password123!` | `Employee` |

## Setup & Running Locally

### Prerequisites

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server / SQL Server LocalDB (or update `ConnectionStrings:constr` in `TodoDemoApi/appsettings.json`)

### Run the API

```powershell
dotnet restore TodoDemoApi/TodoDemoApi.csproj
dotnet run --project TodoDemoApi/TodoDemoApi.csproj
```

By default (per `TodoDemoApi/Properties/launchSettings.json`):

- **HTTP profile**: `http://localhost:5299` (Swagger UI at `http://localhost:5299/swagger`)
- **HTTPS profile** (`dotnet run --project TodoDemoApi/TodoDemoApi.csproj --launch-profile https`): `https://localhost:7165` and `http://localhost:5299` (Swagger UI at `https://localhost:7165/swagger`)

`Program.cs` calls `db.Database.EnsureCreated()` on startup to create the database and seed the default users. An EF Core migration (`20260325063954_DBFirst`) is also present under `TodoDemoApi/Migrations/`.
