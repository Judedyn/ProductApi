# ProductApi

![.NET](https://img.shields.io/badge/.NET-7.0-blue)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Web%20API-green)
![EF Core](https://img.shields.io/badge/Entity%20Framework-Core-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

## Description

This project is an **ASP.NET Core Web API** that allows users to manage products.

The API supports basic operations such as:

* Getting all products
* Getting a product by ID
* Adding a new product
* Deleting a product

The project also includes **JWT Authentication** to secure the endpoints.

---

## ⚙️ Technologies Used

* ASP.NET Core Web API
* C#
* Entity Framework Core
* SQL Server
* Swagger (API Testing)
* JWT Authentication

---

##  Project Structure

```text
ProductApi
 ├── Controllers
 │   └── ProductsController.cs
 ├── Models
 │   └── Product.cs
 ├── Data
 │   └── AppDbContext.cs
 ├── Program.cs
 └── appsettings.json
```

---

## 🔗 API Endpoints

| Method | Endpoint             | Description        |
| ------ | -------------------- | ------------------ |
| GET    | `/api/products`      | Get all products   |
| GET    | `/api/products/{id}` | Get product by ID  |
| POST   | `/api/products`      | Create new product |
| DELETE | `/api/products/{id}` | Delete product     |
| POST   | `/api/login`         | Generate JWT token |

---

## Authentication

This API uses **JWT Bearer Authentication**.

### How it works:

1. Call `/api/login`
2. Copy the token
3. Use the token in requests

Example:

```text
Authorization: Bearer YOUR_TOKEN_HERE
```

---

## How to Run

1. Open project in Visual Studio
2. Run the project
3. Swagger will open automatically

If not, go to:

```text
https://localhost:7219/swagger
```

---

## Testing the API

### 1. Generate Token

Use:

```text
POST /api/login
```

Copy the token from response.

---

### 2. Test Endpoints

Example POST:

```json
{
  "name": "Laptop",
  "description": "Sample product",
  "price": 999.99
}
```

---

## Assignment Summary

This project demonstrates:

* Creating a Web API using controllers
* Implementing CRUD operations
* Using Entity Framework Core with SQL Server
* Securing endpoints with JWT Authentication
* Testing APIs using Swagger

---

## Status

✔ Completed and tested
✔ All endpoints working
✔ JWT authentication implemented

---

## Author

Frans

---
