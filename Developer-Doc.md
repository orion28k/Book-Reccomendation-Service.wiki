# Developer Guide (v1.0)

> For developers working on or maintaining the current version of the Book Recommendation Service

---

## Overview
This **Book Recommendation Service** is a backend-driven web application designed to store book and user information, track reading behavior, and provide personalized book recommendations. While the current user-facing web pages are simple, the backend architecture is robust, modular, and ready for expansion.

## How It Works 

### 1. **Architecture**
The application now follows a Clean Architecture structure:

BookRec.Api/ → API layer (Minimal APIs, Swagger)
BookRec.Application/ → Business logic, DTOs, services
BookRec.Domain/ → Core domain entities & validation
BookRec.Infrastructure/ → Database, EF Core, repositories

**Domain Layer**
Contains Book and User entities with validation rules—enforcing title requirements, length limits, IDs,
preferred genres, and read-book lists.

**Application Layer**
Contains services: BookService, UserService, RecommendationService. These manage workflows like adding books, updating users, tracking reads, and generating recommendations. Uses DTOs to avoid exposing domain models directly.

**Infrastructure Layer**
Provides database access through EF Core and PostgreSQL. Includes AppDbContext, repository implementations, entity configurations, and migrations.

**API Layer**
Implements Minimal API endpoints in Program.cs. Routes are defined directly there and connected to the application services. Swagger auto-generates documentation

### 2. **Backend Capabilities**
**Books:**
 • Create, update, delete books
 • Search by ID, title, author, genre
 • Retrieve all books
**Users:**
 • Create, update, delete users
 • Search by ID, username, email
**Reading Activity:**
  • Mark books as read
  • Remove books from read lists
  • Retrieve a user’s read history

### 3. **API Overview**

**BOOK ENDPOINTS:**
 GET /books
 GET /books/{id}
 GET /books/by-title/{title}
 GET /books/by-author/{author}
 GET /books/by-genre/{genre}
 POST /books
 PUT /books/{id}
 DELETE /books/{id}

**USER ENDPOINTS:**

GET /users/{id}
GET /users/by-email/{email}
GET /users/by-username/{username}
POST /users
PUT /users/{id}
DELETE /users/{id}
READING ACTIVITY ENDPOINTS:
POST /users/{id}/read/{bookId}
DELETE /users/{id}/read/{bookId}
GET /users/{id}/read

 **RECOMMENDATIONS:**

GET /users/{id}/recommendations?limit=10

 Full request/response schemas appear in Swagger:
 http://localhost:5000/swagge

#### `Books.cs`
Defines the `Books` entity used to represent book data.

```csharp
public class Books
{
    [Key]
    public string Isbn { get; set; } = string.Empty;

    [Required]
    public string Title { get; set; } = string.Empty;

    public string? Author { get; set; }
    public string? Genre { get; set; }
    public string? Description { get; set; }
    public string? Publisher { get; set; }
    public string? ThumbnailUrl { get; set; }
    public DateTime? PublishedDate { get; set; }
    public int? PageCount { get; set; }
    public float? AverageRating { get; set; }
}
```

Currently, this model is **not connected** to any database or service layer.

---

### 4. **Views**
- `Views/Home/Index.cshtml` → Home page  
- `Views/Home/Privacy.cshtml` → Privacy information  
- `Views/Shared/_Layout.cshtml` → Common HTML layout template  
- `Views/Shared/Error.cshtml` → Error display page  

---

## Dependencies
This project uses:
- **.NET 8.0 (or .NET 7.0)** SDK  
- **ASP.NET Core MVC Framework**  
- **Entity Framework (planned for next version)**  

---

## How to Run (Developer Setup)

### Prerequisites
- .NET 8.0 SDK installed
- Visual Studio 2022 or VS Code with C# extension

### Steps
1. Clone or unzip the project:
   ```bash
   git clone https://github.com/<your-repo>/Book-Reccomendation-Service.git
   ```
2. Open the project folder in Visual Studio or VS Code.
3. Run the project:
   ```bash
   dotnet run
   ```
4. Open your browser and go to:
   ```
   https://localhost:5001
   ```

---

## Updated Solution Architecture

The project now follows a multi-layer Clean Architecture approach. The project structure includes:
Updated Solution Architecture
```src/
 ├── BookRec.Api/              → Main ASP.NET MVC application & Swagger setup
 ├── BookRec.Application/      → Business logic layer (currently empty scaffolding)
 ├── BookRec.Domain/           → Domain entity classes (Book.cs, User.cs)
 ├── BookRec.Infrastructure/   → Foundation for database connectivity and service providers
Dockerfile
docker-compose.yml
```


### Architecture Layer Responsibilities

| Layer         | Responsibility                                                                                 |
|--------------|-------------------------------------------------------------------------------------------------|
| Domain       | Core entities and business rules independent of other layers.                                   |
| Application  | Business logic, services, and use-case orchestration (planned).                                 |
| Infrastructure | Database interactions, persistence, and external APIs (planned).                              |
| API          | Routing, controllers, views, and Swagger configuration.                                         |

## Swagger / API Documentation

Swagger / Swashbuckle support has been successfully added to the project.

### Swagger Access

Start the application and open:
```bash

http://localhost:5000/swagger
```

### Current State:
* Swagger UI loads correctly
* No endpoints appear yet because no controllers have been implemented

## Docker Support
The application now supports containerized execution.

### To Run With Docker
```bash
docker compose up
```
Then visit
```bash
http://localhost:5000
```