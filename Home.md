This Book Recommendation Service is a web-based application built with ASP.NET Core MVC that allows users to browse, view, and manage information about books. This project lays the groundwork for a soon to be complete recommendation engine, where book data (ISBN, author, genre, etc.) is stored in a structured PostgreSQL database.

## Overview
The Book Recommendation Service stores and manages book data (such as title, author, genre, and ISBN) using a Model–View–Controller (MVC) structure.  

It also supports CRUD operations (Create, Read, Update, Delete) which prepares the groundwork for future feature implementation such as randomized book recommendations and API integration.

**Tech Stack**

Frontend | Razor Views (HTML/CSS)
Backend | ASP.NET Core MVC (.NET 8)
Database | PostgreSQL
Language | C#
Version Control | Git / GitHub
Environment | Visual Studio or VS Code
Containerization | Docker and Docker Compose

# Setup & Installation

Follow these steps to get the **Book Recommendation Service** running locally on your machine.

---

## Requirements
- [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download)
- Visual Studio or Visual Studio Code
- SQL Server / SQLite
- Git / Github

---

## Steps

### Clone the Repository
```bash
git clone https://github.com/orion28k/Book-Reccomendation-Service.git
cd Book-Reccomendation-Service
```

### 2. Open the solution file in visual studio (or preferred IDE)

### 3. Restore Dependencies
```bash
   dotnet restore
```
### 4. Set up Database
```bash
dotnet ef database update
```

### 5. Start the app
```bash
    Run: dotnet run
```


## Docker Setup Instructions
To run the application in Docker:

1. Build the image:
   ```bash
   docker build -t book-recommendation-service .
   ```
2. Run the container:
   ```bash
   docker run -d -p 8080:80 book-recommendation-service
   ```
3. Or use Docker Compose for a full environment:
   ```bash
   docker-compose up --build
   ```
   


 




