# Resource Booking System

Secure REST API using Java 17, Spring Boot, Spring Security, JWT, Spring Data JPA/Hibernate and MySQL.

## Main features

- JWT login: `POST /auth/login`
- BCrypt password hashing
- Stateless JWT authentication
- ADMIN and USER RBAC
- ADMIN: full CRUD for resources and reservations
- USER: read resources, create reservations, view only own reservations, cancel own reservation
- Reservation statuses: PENDING, CONFIRMED, CANCELLED
- Decimal reservation price
- Filtering by status, minPrice and maxPrice
- Pagination with page and size
- Optional sorting with sort and direction
- USER identity comes from JWT; reservation create request has no userId
- Overlapping active reservations are rejected
- Validation and centralized JSON errors
- Hibernate/JPA creates and updates tables automatically
- Seed ADMIN, USER and sample resources
- Swagger/OpenAPI
- BCrypt/security test

## Requirements

Install JDK 17+, Maven 3.9+, and MySQL 8+.

You do NOT need to create tables or insert seed data manually.

The JDBC URL includes `createDatabaseIfNotExist=true`, so MySQL can create the database automatically if the configured account has permission.

Hibernate uses `spring.jpa.hibernate.ddl-auto=update`.

## Configuration

Defaults are in `src/main/resources/application.properties`.

Environment variables:

```text
DB_USERNAME=root
DB_PASSWORD=your_mysql_password
JWT_SECRET=your-long-random-secret-at-least-32-characters
ADMIN_USERNAME=admin
ADMIN_PASSWORD=Admin@123
USER_USERNAME=user
USER_PASSWORD=User@123
```

## Run

```bash
mvn clean spring-boot:run
```

API: `http://localhost:8080`

Swagger: `http://localhost:8080/swagger-ui.html`

OpenAPI JSON: `http://localhost:8080/v3/api-docs`

## Seed accounts

| Username | Password | Role |
|---|---|---|
| admin | Admin@123 | ADMIN |
| user | User@123 | USER |

Passwords are stored as BCrypt hashes.

## Login

`POST /auth/login`

```json
{
  "username": "user",
  "password": "User@123"
}
```

Send the returned token as:

```text
Authorization: Bearer <token>
```

## Resource APIs

USER + ADMIN:

- `GET /resources`
- `GET /resources/{id}`
- `GET /resources?available=true`

ADMIN only:

- `POST /resources`
- `PUT /resources/{id}`
- `DELETE /resources/{id}`

Create example:

```json
{
  "name": "Training Room",
  "description": "Room with 20 seats",
  "available": true
}
```

## Reservation APIs

USER + ADMIN:

- `POST /reservations`
- `GET /reservations`
- `GET /reservations/{id}`

USER only:

- `PATCH /reservations/{id}/cancel`

ADMIN only:

- `PUT /reservations/{id}`
- `DELETE /reservations/{id}`

Create reservation:

```json
{
  "resourceId": 1,
  "price": 1500.50,
  "startTime": "2027-01-10T10:00:00",
  "endTime": "2027-01-10T12:00:00",
  "status": "PENDING"
}
```

**There is intentionally no `userId` in this request.** The authenticated JWT username is used to associate the reservation with its owner.

## Filtering

```text
GET /reservations?status=CONFIRMED
GET /reservations?minPrice=1000
GET /reservations?maxPrice=5000
GET /reservations?status=PENDING&minPrice=1000&maxPrice=5000
```

## Pagination

```text
GET /reservations?page=0&size=10
GET /reservations?page=1&size=5
```

Page is zero-based. Size must be 1-100.

## Sorting

```text
GET /reservations?sort=price&direction=asc
GET /reservations?sort=price&direction=desc
```

Allowed sort fields:

`id`, `price`, `startTime`, `endTime`, `status`, `createdAt`

## Authorization matrix

| Endpoint | USER | ADMIN |
|---|---:|---:|
| POST /auth/login | Yes | Yes |
| GET /resources | Yes | Yes |
| POST/PUT/DELETE /resources | No | Yes |
| POST /reservations | Yes | Yes |
| GET /reservations | Own only | All |
| GET /reservations/{id} | Own only | All |
| PATCH /reservations/{id}/cancel | Own only | No |
| PUT /reservations/{id} | No | Yes |
| DELETE /reservations/{id} | No | Yes |

## Hibernate

No SQL CRUD code is needed. Spring Data JPA + Hibernate handles persistence:

```java
resourceRepository.save(resource);
resourceRepository.findById(id);
resourceRepository.findAll();
resourceRepository.delete(resource);
```

Entity relationships use `@ManyToOne` between Reservation -> Resource and Reservation -> AppUser.

## Application flow

```text
POST /auth/login
      ↓
AuthenticationManager
      ↓
BCrypt password verification
      ↓
JWT generated
      ↓
Client sends Bearer token
      ↓
JwtAuthenticationFilter
      ↓
JWT validation + SecurityContext
      ↓
Controller
      ↓
Service
      ↓
Spring Data JPA / Hibernate
      ↓
MySQL
```

## Tests

```bash
mvn test
```

The included test verifies BCrypt password handling. Add integration tests against a test database before production deployment.

## Production

Use a strong random JWT secret and secure database credentials through environment variables. Do not commit real credentials to Git.
