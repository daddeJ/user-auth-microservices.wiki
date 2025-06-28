# 📊 Tracking Service Overview

**Purpose:**  
Handles activity logging, tracking user actions and system events for auditing and reporting purposes.

**Project Path:**  
`user-auth-microservices/tracking-service`

**Architecture Pattern:**  
- Domain-Driven Design (DDD)  
- Onion Architecture  
- Clean Architecture principles  

---

## 🧱 Core DDD Components

- **Entity:** `ActivityLog.cs`  
  Represents an action/event done by a user in the system.

- **Value Objects:**  
  - `ActivityType` (e.g., LOGIN, REGISTER, DELETE_ACCOUNT)  
  - `Timestamp`

- **Use Cases (Application Layer):**  
  - `LogActivityHandler.cs`  
  - `GetActivityLogsByUserHandler.cs`  
  - `GetActivityLogsByDateRangeHandler.cs`

- **DTOs:**  
  Used for POST log entries and GET query results.

---

## 🔄 Service Relationships

| Concern                        | Service             |
|--------------------------------|---------------------|
| Logging user activity          | `tracking-service`  |
| Authenticating user session    | `auth-service`      |
| Fetching user details (if needed) | `user-service`   |

---

## 🧪 Testing Strategy

- **Unit Tests:** Core logging logic and filters  
- **Integration Tests:** Activity log database operations  
- Test format follows Arrange–Act–Assert (AAA)

---

## 🛠️ Tools & Technologies

- **.NET 8 / ASP.NET Core Web API**  
- **Entity Framework Core**  
- **xUnit**  
- **Docker**  
- **Azure Pipelines** for CI/CD  

---

## 🔁 Sample Use Cases

- Log when a user logs in or out  
- Track user profile edits  
- Fetch logs for a specific user for the last 30 days  
- Admin audit logs for security reviews  

