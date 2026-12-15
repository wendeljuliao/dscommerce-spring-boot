# dscommerce-spring-boot

Store API with products, categories and orders, built during DevSuperior's Java Spring Professional course.

## What it covers

- Product catalog with name search and pagination, e.g. `GET /products?name=mac&page=0&size=12`
- Orders that belong to the logged-in client, with items, prices and payment
- An OAuth2 authorization server and resource server in the same app, using a custom password grant that returns a JWT
- Two roles: `ROLE_CLIENT` and `ROLE_ADMIN`. Only admins can change products, and a client can only read their own orders.
- Validation errors returned as a list of field messages

## Stack

Java 17, Spring Boot 3.1, Spring Security, Spring Authorization Server, Spring Data JPA, H2.

## Running

```bash
./mvnw spring-boot:run
```

It starts on port 8080 with the `test` profile: an in-memory H2 database with seed data, and the H2 console at `/h2-console`.

Seeded users, both with password `123456`:

- `maria@gmail.com`: client
- `alex@gmail.com`: client and admin

## Getting a token

```bash
curl -X POST localhost:8080/oauth2/token -u myclientid:myclientsecret \
  -d "username=maria@gmail.com&password=123456&grant_type=password"
```

Send the `access_token` from the response as `Authorization: Bearer <token>`. The client id, client secret, token duration and allowed CORS origins can be changed with the `CLIENT_ID`, `CLIENT_SECRET`, `JWT_DURATION` and `CORS_ORIGINS` environment variables.

## Endpoints

| Method | Path | Who can call it |
|---|---|---|
| `GET` | `/products`, `/products/{id}` | anyone |
| `POST`, `PUT`, `DELETE` | `/products`, `/products/{id}` | admin |
| `GET` | `/categories` | anyone |
| `POST` | `/orders` | client |
| `GET` | `/orders/{id}` | the client who placed it, or an admin |
| `GET` | `/users/me` | any logged-in user |
