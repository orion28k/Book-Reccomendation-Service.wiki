# API Documentation

---

## Overview

While the foundational components (data models, routing, and MVC setup) are established, the actual **API endpoints** for CRUD operations are not yet implemented.  

This document describes:
- The current API architecture and configurations.
- The foundational setup supporting future RESTful API development.

---

## 1. Application Configuration

### `Program.cs`
This file configures and initializes the web application.

```csharp
var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
builder.Services.AddControllersWithViews();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Home/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseRouting();
app.UseAuthorization();

app.MapStaticAssets();

app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}")
    .WithStaticAssets();

app.Run();
```

### Key Components

| Component | Description |
|------------|-------------|
| `AddControllersWithViews()` | Enables MVC controllers with Razor views. Prepares the project for RESTful API expansion. |
| `UseRouting()` | Sets up routing for incoming HTTP requests. |
| `MapControllerRoute()` | Defines a default route pattern — currently routes to a `Home` controller (MVC). |
| `UseHttpsRedirection()` | Ensures all traffic is secured via HTTPS. |
| `UseAuthorization()` | Placeholder for future role-based authorization (not configured yet). |

---

## 2. Data Model

### `Models/Books.cs`

This class defines the data structure for book records — the foundation for CRUD operations in future API endpoints.

```csharp
using System.ComponentModel.DataAnnotations;

namespace WebApplication1.Models
{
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
}
```

### Model Summary

| Field | Type | Required | Description |
|-------|------|-----------|-------------|
| **Isbn** | `string` | ✅ | Unique book identifier (Primary Key). |
| **Title** | `string` | ✅ | Title of the book. |
| **Author** | `string?` | ❌ | Author of the book. |
| **Genre** | `string?` | ❌ | Book’s genre or category. |
| **Description** | `string?` | ❌ | Short summary or synopsis. |
| **Publisher** | `string?` | ❌ | Publishing company. |
| **ThumbnailUrl** | `string?` | ❌ | URL to the book cover image. |
| **PublishedDate** | `DateTime?` | ❌ | Date the book was published. |
| **PageCount** | `int?` | ❌ | Number of pages in the book. |
| **AverageRating** | `float?` | ❌ | Average user rating (0–5 scale). |

---

## 3. Routing Summary

Currently, all routing is configured via:
```csharp
pattern: "{controller=Home}/{action=Index}/{id?}"
```

This means:
- The default controller is **Home**.
- The default action is **Index**.
- It optionally accepts an `id` parameter (used for specific resource lookups).

---

## 4. Dependencies

| Library / Framework | Version | Description |
|----------------------|----------|--------------|
| **.NET 8+ (ASP.NET Core)** | Latest | Provides web application and MVC framework. |
| **Microsoft.AspNetCore.Mvc.TagHelpers** | Built-in | Enables Razor tag helpers for view rendering. |