The Book Recommendation Service is a backend-driven application built with ASP.NET Core (.NET 8), designed to store book and user information, track reading behavior, and generate personalized book recommendations. While the current frontend is minimal, the backend implements a complete Clean Architecture with full API support, database persistence, and a recommendation engine.

## Overview

* The Book Recommendation Service key features include:
* A structured data model for books and users
* Database storage using PostgreSQL
* Tracking of reading history
* Identification of preferred genres
* A recommendation engine that suggests books based on user behavior
* Documented API using Swagger

Although the UI is currently limited to basic landing pages, all core features required for a functional recommendation system are implemented in the backend.


## 🛠 Tech Stack

| 🔧 Component        | 🧠 Technology                                  |
|--------------------|--------------------------------------------------|
| Frontend | Minimal Razor Views (Home, Privacy, Error) — placeholder UI only |
|  Backend          | ASP.NET Core (.NET 8), Minimal APIs             |
|  Architecture     | Clean Architecture                              |
|  Language         | C#                                              |
|  Database         | PostgreSQL                                      |
|  ORM / Data Layer | Entity Framework Core                           |
|  Documentation    | Swagger / Swashbuckle                           |
|  Containers       | Docker, Docker Compose                          |
| IDE              | Visual Studio 2022 / VS Code                   |
| Version Control | Git / GitHub                                    |


# Setup & Installation

Follow these steps to get the **Book Recommendation Service** running locally on your machine.

---

## Requirements
* .NET 8 SDK
* Visual Studio 2022 or VS Code (or your preferred IDE)
* A local instance of PostgreSQL (if not using Docker)
* Docker Desktop (recommended)
* Git

---

## Steps

### Clone the Repository
```bash
git clone https://github.com/orion28k/Book-Reccomendation-Service.git
cd Book-Recomendation-Service
```

### Open the solution file in visual studio (or preferred IDE)

## From here there are 2 ways you can the microservice:

### Option 1: Run with Docker (Recommended)

This runs the API and PostgreSQL together without any extra setup.

**1.** Make sure Docker Desktop is installed and running.

**2.** From the project root, run
```bash
docker compose up --build
```
**3.** Run the API

**4.** Go to:

http://localhost:5079/swagger

You will see API documentation and can test the endpoints there.

**5.** To stop, press **Ctrl + C**

---

### Option 2: Run Locally without Docker
This method lets you run the API directly onto your machine.

**1.** Ensure PostgreSQL Is Running

Create a database for the service if you have not already:
```sql
CREATE DATABASE bookrec;
```

Make sure the connection string in appsettings.json (or environment variables) points to your PostgreSQL instance.


**2.** Restore Dependencies

From the project root:
```bash
dotnet restore
```

**3.** Apply Database Migrations

From the API project folder (e.g. src/BookRec.Api):
```bash
dotnet ef database update
```

**4.** Run the API

Still in the API project folder:
```bash
dotnet run
```

**5.** Open your browser to swagger: 

http://localhost:5079/swagger


## What’s Next?

The backend supports:

* User accounts
* Book storage
* Reading history tracking
* Personalized recommendations

Future work will expose these features through a frontend interface.




