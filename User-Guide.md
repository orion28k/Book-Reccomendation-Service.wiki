User Guide

# Introduction

The Book Recommendation Service is a simple web-based tool that allows users to view and manage information about books. You can use it to view book details, add new books, and learn about book recommendations (future feature).

This is an early version of the website that demonstrates the layout and structure of the system that will later provide book recommendations.

At this stage, it includes only:
- A home page
- A privacy page
- A simple error page

There is no active recommendation engine yet, but you can explore the interface.

## How to Access

See prerequisites and install instructions before accessing

### If you are running locally:

1. Open a terminal or Visual Studio.

2. Navigate to the project directory.
3. Run the project using:
   ```bash
   dotnet run
   ```
4. Once it builds, open your browser and go to:
   ```
   https://localhost:5001
   ```
   or
   ```
   http://localhost:5000
   ```

## Navigation

| Page | Path | Description |
|------|------|--------------|
| **Home** | `/Home/Index` | The landing page for the service. Currently contains placeholder content. |
| **Privacy** | `/Home/Privacy` | Shows information about privacy and data policy. |
| **Error Page** | `/Home/Error` | Displays an error message when something goes wrong. |

## Using the Application

1. Launch the web app.
2. Use the top navigation bar to switch between **Home** and **Privacy**.
3. If an error occurs (for example, a missing page), the app will redirect to `/Home/Error`.





