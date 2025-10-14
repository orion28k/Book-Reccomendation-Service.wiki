# Developer Guide (Current Implementation – v0.1)

> For developers working on or maintaining the current version of the Book Recommendation Service

---

## Overview
The **Book Recommendation Service** is a prototype ASP.NET Core MVC web application.  
Currently, it includes:
- A basic MVC structure (`Controllers`, `Models`, `Views`)  
- A simple `Books` model  
- A `HomeController` with basic view routing  
- Configuration through `Program.cs` and `appsettings.json`  

## ⚙️ How It Works (Current State)

### 1. **Entry Point**
The application starts from `Program.cs`, which configures routing and middleware.

```csharp
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}"
);
```

By default, all traffic goes to `HomeController → Index()`.

---

### 2. **Controllers**
#### `HomeController.cs`
Handles navigation between main pages.

| Method | Route | Description |
|--------|--------|-------------|
| `Index()` | `/Home/Index` | Renders the home page |
| `Privacy()` | `/Home/Privacy` | Renders the privacy policy |
| `Error()` | `/Home/Error` | Displays an error page if exceptions occur |

All methods currently **return Razor views**, not JSON responses.

---

### 3. **Models**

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

## 🧩 Dependencies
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
