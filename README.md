# Student Management Web API

A RESTful Web API built using ASP.NET Core Web API controllers and Entity Framework Core InMemory.

## Technologies Used
- C#
- ASP.NET Core Web API
- .NET 10
- Entity Framework Core
- InMemory Database
- Visual Studio 2026

## Features
- Create a product (POST)
- Retrieve all products (GET)
- Retrieve a product by ID (GET)
- Update a product (PUT)
- Delete a product (DELETE)

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products` | Get all products |
| GET | `/api/products/{id}` | Get product by ID |
| POST | `/api/products` | Create a product |
| PUT | `/api/products/{id}` | Update a product |
| DELETE | `/api/products/{id}` | Delete a product |

## Database
Uses Entity Framework Core InMemory. Data is temporary and resets when the application restarts.

## Run the Project
1. Open `StudentManagementApi.csproj` in Visual Studio.
2. Restore NuGet packages.
3. Build the project.
4. Run using F5.

## Learning Reference
Microsoft Learn – Create a Web API with ASP.NET Core Controllers.

https://learn.microsoft.com/en-in/training/modules/build-web-api-aspnet-core/