# Developer Guide (v1.0)

> For developers working on or maintaining the current version of the Book Recommendation Service

---

# Overview
This **Book Recommendation Service** is a backend-driven web application designed to store book and user information, track reading behavior, and provide personalized book recommendations. While the current user-facing web pages are simple, the backend architecture is robust, modular, and ready for expansion.

## How It Works 

## 1. **Architecture**
The application now follows a Clean Architecture structure:

```src/
 ├── BookRec.Api/              → API layer (Minimal APIs, Swagger)
 ├── BookRec.Application/      → Business logic, DTOs, service
 ├── BookRec.Domain/           → Core domain entities & validation
 ├── BookRec.Infrastructure/   → Database, EF Core, repositories
Dockerfile
docker-compose.yml
```


| Layer               | Responsibilities                                           
|---------------------|-----------------------------------------------------------------------|
| **API Layer**       | Implements Minimal API endpoints in Program.cs. Routes are defined directly there and connected to the application services. Swagger auto-generates documentation          
| **Application Layer** | Contains services: BookService, UserService, RecommendationService. These manage workflows like adding books, updating users, tracking reads, and generating recommendations. Uses DTOs to avoid exposing domain models directly. 
| **Domain Layer**    | Contains Book and User entities with validation rules—enforcing title requirements, length limits, IDs, preferred genres, and read-book lists.   
| **Infrastructure Layer** | Provides database access through EF Core and PostgreSQL. Includes AppDbContext, repository implementations, entity configurations, and migrations.           
---


## 2. **Backend Capabilities**
### **Books:**
* Create, update, delete books
* Search by ID, title, author, genre
* Retrieve all books
---

### **Users:**
* Create, update, delete users
* Search by ID, username, email
---

### **Reading Activity:**
* Mark books as read
* Remove books from read lists
* Retrieve a user’s read history
---

### **RECOMMENDATIONS:**
* Suggest books based on preferred genres & unread titles
* Uses RecommendationService with filtering and recency sorting
---

## 3. **API Overview**

### API Endpoints

**Book Endpoints**
```http
GET    /books
GET    /books/{id:guid}
GET    /books/by-title/{title}
GET    /books/by-author/{author}
GET    /books/by-genre/{genre}
POST   /books
PUT    /books/{id:guid}
DELETE /books/{id:guid}
```

---

**User Endpoints**
```http
GET    /users/{id:guid}
GET    /users/by-email/{email}
GET    /users/by-username/{username}
POST   /users
PUT    /users/{id:guid}
DELETE /users/{id:guid}
```

---

**Reading Activity Endpoints**
```http
POST   /users/{id:guid}/read/{bookId:guid}
DELETE /users/{id:guid}/read/{bookId:guid}
GET    /users/{id:guid}/read
```

---

**Recommendations**
```http
GET /users/{id:guid}/recommendations?limit=10
```

Full request/response schemas appear in Swagger:
```bash
http://localhost:5079/swagger
```

---


### 4. **Database/Migrations**
PostgreSQL is used for persistence. AppDbContext manages entities. On startup:

```csharp
dbContext.Database.Migrate();
```
This ensures schema updates are automatically applied.

---

## How to Run (Developer Setup)

### Prerequisites
- .NET 8.0 SDK installed
- Visual Studio 2022 or VS Code with C# extension
- PostgreSQL or Docker
- Entity Framework Core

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
5. **If Running with docker: **

```bash
docker compose up
```

5. Open your browser and go to:
```
https://localhost:5079
```