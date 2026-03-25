# UrbanCart Backend

A Spring Boot-based REST API for an e-commerce application called **UrbanCart**.

## 🚀 Project Overview

- **Language:** Java 17 (or whichever is configured in `pom.xml`)
- **Framework:** Spring Boot
- **Build Tool:** Maven
- **Database:** H2 (in-memory / file-based during development) or any JPA-compatible DB
- **Features Implemented:**
  - User registration and authentication basics
  - Product CRUD operations
  - Order placement and order-item handling
  - Custom error handling with exception hierarchy
  - DTO mapping layer for clean API contracts

## 🧩 Architecture and Modules

```
src/main/java/com/example/UrbanCart/
  controller/
    - UserController.java
    - ProductController.java
    - OrderController.java

  service/
    - UserService.java
    - ProductService.java
    - OrderService.java

  repository/
    - UserRepository.java
    - ProductRepostiory.java
    - OrderRepository.java

  entity/
    - User.java
    - Product.java
    - Orders.java
    - OrderItems.java

  dto/
    - UserRequestDTO.java
    - UserResponseDTO.java
    - ProductRequestDTO.java
    - ProductResponeDTO.java
    - OrderRequest.java
    - OrderDTO.java
    - OrderItemsDTO.java
    - ErrorResponseMessage.java

  Mapper/
    - UserMapping.java
    - ProductMapping.java
    - OrderMapping.java

  Exception/
    - ProductNotFoundException.java
    - UserNotFoundException.java
    - UserAlreadyExistsException.java
    - InsufficientItemException.java
    - GlobalExceptionHandler.java
```

## ⚙️ Prerequisites

- Java 17+ installed and `JAVA_HOME` configured
- Maven 3.8+
- Optional: Postman / curl for API testing

## 🛠️ Run Locally

1. Open terminal in project root (`Urban_Backend`).
2. Build and run:

```bash
./mvnw clean install
./mvnw spring-boot:run
```

3. Server starts on `http://localhost:8080` (default).
4. Confirm via browser/Postman:

- `GET http://localhost:8080/actuator/health` (if actuator enabled)

## 🧪 Tests

Run unit tests:

```bash
./mvnw test
```

## 📦 API Endpoints

### User
- `POST /users` - create/register user (`UserRequestDTO`)
- `GET /users/{id}` - fetch user by id
- `PUT /users/{id}` - update user
- `DELETE /users/{id}` - delete user

### Product
- `POST /products` - create product (`ProductRequestDTO`)
- `GET /products` - list products
- `GET /products/{id}` - product details
- `PUT /products/{id}` - update product
- `DELETE /products/{id}` - delete product

### Order
- `POST /orders` - place an order (`OrderRequest`)
- `GET /orders` - list all orders
- `GET /orders/{id}` - order details

## 🧾 DTOs (Sample shapes)

`UserRequestDTO`
- `name`, `email`, `password`, `address`, etc.

`ProductRequestDTO`
- `name`, `price`, `quantity`, `description`, etc.

`OrderRequest`
- `userId`, list of `{ productId, quantity }`

`ErrorResponseMessage`
- `timestamp`, `status`, `error`, `message`, `path`

## 🛡️ Exception Handling

Custom exceptions are handled via `GlobalExceptionHandler`: 404 for missing resources, 400 for validation or business rules, 409 for duplicates.

## 🔧 Configuration

Main application properties in `src/main/resources/application.properties`:
- database URL/credentials
- JPA settings (e.g., `spring.jpa.hibernate.ddl-auto=update`)
- server port override if needed

## ✅ Postman / curl Examples

Create user:
```bash
curl -X POST http://localhost:8080/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Sunny","email":"sunny@example.com","password":"pass123"}'
```

Create product:
```bash
curl -X POST http://localhost:8080/products \
  -H "Content-Type: application/json" \
  -d '{"name":"Phone","price":799.99,"quantity":10}'
```

Place order:
```bash
curl -X POST http://localhost:8080/orders \
  -H "Content-Type: application/json" \
  -d '{"userId":1,"items":[{"productId":1,"quantity":2}]}'
```

## 🧾 Common Issues and Debugging

1. `DataIntegrityViolationException`: check DB constraints and request payload.
2. 404 from domain logic: ensure IDs exist before operations.
3. startup errors: ensure proper JDBC URL and driver on `application.properties`.

## 📚 Project Improvements
- Add JWT-based authentication/authorization
- Add pagination/sorting for products and orders
- Add integration tests and Swagger / OpenAPI docs
- Add rate limiting and security headers

## 📌 Notes
- Adjust port via `server.port` in `application.properties`.
- If using a persistent DB, change properties to `spring.datasource.url` with MySQL/PostgreSQL.
- This README explicitly matches controller routes and entity naming in this codebase.
