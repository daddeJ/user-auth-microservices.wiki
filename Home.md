# 🧩 User Service Overview

**Purpose:**  
Handles all user-related data (name, email, roles, registration info) in a clean, centralized DDD structure.

**Project Path:**  
`user-auth-microservices/user-service`

**Architecture Pattern:**  
- Domain-Driven Design (DDD)  
- Onion Architecture  
- Clean Architecture principles  

---

## 📁 Folder Structure
```bash
user-auth-microservices/ 
│
├── user-service/              # ✅ Centralized user info (name, email, etc.)
│   ├── src/
│   │   ├── Domain/            # Entities, ValueObjects, Enums
│   │   ├── Application/       # Use cases (CreateUser, GetUser)
│   │   ├── Infrastructure/    # EF Core setup, DbContext, Repos
│   │   └── Api/               # Controllers, DTOs
│   ├── tests/                 # Unit + integration tests
│   ├── Dockerfile
│   └── azure-pipelines.yml
│
├── auth-service/              # 🔐 JWT-based auth (login, register, token)
│   ├── src/                   # Same DDD layout
│   ├── tests/
│   ├── Dockerfile
│   └── azure-pipelines.yml
│
├── tracking-service/          # 📊 Logs check-in, check-out, activity history
│   ├── src/
│   │   ├── Domain/            # CheckInRecord entity
│   │   ├── Application/       # Use cases: LogCheckIn, LogCheckOut
│   │   ├── Infrastructure/    # DB persistence
│   │   └── Api/               # POST /checkin, /checkout, GET /logs
│   ├── tests/
│   ├── Dockerfile
│   └── azure-pipelines.yml
│
├── admin-portal/              # 🖥 Angular frontend for staff dashboard
│   ├── frontend/              # Auth, user list, activity viewer
│   ├── Dockerfile
│   └── azure-pipelines.yml
│
├── docker-compose.yml         # Local orchestration (services + DBs)
├── README.md
├── docs/
│   ├── architecture-diagram.png
│   ├── sequence-diagram.png
│   └── user-service-contract.md
```
---

## 🧱 Core DDD Components

- **Entity:** `User.cs`  
  Represents a system user with identity and state.

- **Value Objects:**  
  Could include `EmailAddress`, `PhoneNumber`, etc.

- **Use Cases (Application Layer):**  
  - `CreateUserHandler.cs`  
  - `GetUserHandler.cs`  
  - Each use case has a command/query + handler pair.

- **DTOs:**  
  Used for input/output in the `Api/Controllers`.

---

## 🔐 Authentication Relationship

This service connects with `auth-service` to handle registration and login flows.  
Data is **synced**, but **responsibilities are separated**:

| Concern             | Handled by        |
|---------------------|-------------------|
| User data storage   | `user-service`    |
| Token management    | `auth-service`    |

---

## 🔍 Testing Strategy

- **Unit Tests:** Domain models, application logic (use cases)
- **Integration Tests:** Repository, controller, and API-level tests using EF Core In-Memory or SQL Docker
- Follows Arrange–Act–Assert (AAA) pattern

---

## 🛠️ Tools & Technologies

- **.NET 8 / ASP.NET Core Web API**
- **Entity Framework Core**
- **xUnit** for testing
- **Docker**
- **Azure Pipelines** for CI/CD


