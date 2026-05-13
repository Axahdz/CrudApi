# CrudApi

RESTful ASP.NET Core Web API for product and inventory management using SQL Server and Entity Framework Core.

This API allows users to perform CRUD operations for products, including:

- Create products
- Retrieve products
- Update product information
- Delete products

The project was developed following a layered backend architecture commonly used in professional environments.

---

## Technologies Used

- ASP.NET Core Web API
- C#
- Entity Framework Core
- SQL Server
- Swagger / OpenAPI
- Git and GitHub

---

## Features

### Product Management
- Add new products
- Retrieve all products
- Retrieve products by ID
- Update existing products
- Delete products

### RESTful API
The API follows REST principles and uses standard HTTP methods:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products` | Get all products |
| GET | `/api/products/{id}` | Get product by ID |
| POST | `/api/products` | Create a product |
| PUT | `/api/products/{id}` | Update a product |
| DELETE | `/api/products/{id}` | Delete a product |

---

## Project Structure

```text
InventoryHub
│
├── Controllers/
├── Models/
├── Data/
├── Services/
├── DTOs/
├── Program.cs
└── appsettings.json
