# Library Admin REST API

A Spring Boot REST API for managing a library's book catalog: create, read, update and delete books, search by title, and list reserved books. Books are stored in MySQL through Spring Data JPA. I built it in 2020 as the backend for a separate library admin frontend.

## Stack

Java 8, Spring Boot 2.3 (Spring Web, Spring Data JPA), MySQL, Maven, deployed to Heroku with the Heroku Maven plugin.

## Endpoints

All endpoints are under `/api`.

| Method | Path | What it does | Responses |
|---|---|---|---|
| GET | `/api/books` | List all books | 200 with the list, 204 if there are none |
| GET | `/api/books?title=gatsby` | Search books whose title contains the text | 200, or 204 if nothing matches |
| GET | `/api/books/{id}` | Get one book | 200, or 404 if the id doesn't exist |
| GET | `/api/books/reserved` | List reserved books | 200, or 204 if none are reserved |
| POST | `/api/books` | Add a book (it starts as not reserved) | 201 with the saved book |
| PUT | `/api/books/{id}` | Update a book, including its reserved status | 200 with the updated book, or 404 |
| DELETE | `/api/books/{id}` | Delete one book | 204 |
| DELETE | `/api/books` | Delete all books | 204 |

Server errors return 500.

A book looks like this:

```json
{
  "id": 1,
  "title": "The Great Gatsby",
  "branch": "Main Library",
  "publisher": "Scribner",
  "author": "F. Scott Fitzgerald",
  "reserved": false
}
```

## How it's built

```
src/main/java/com/example/demo/
├── LibraryApplication.java          ← starts the Spring Boot app
├── model/Book.java                  ← the Book entity, mapped to the books table
├── repository/LibraryRepository.java ← JPA repository, plus findByTitleContaining and findByReserved
└── controller/LibraryController.java ← the REST endpoints
```

- **Model:** `Book` is a JPA entity. Hibernate creates and updates the `books` table from it (`ddl-auto=update`).
- **Repository:** `LibraryRepository` extends `JpaRepository`, so the basic database operations come for free. Spring Data turns the two method names into queries: a title search (`LIKE %title%`) and a filter on the reserved flag.
- **Controller:** each endpoint returns a `ResponseEntity` with an explicit status code, so the frontend can tell "no results" (204) apart from "not found" (404) and from errors (500).
- **CORS:** enabled with `@CrossOrigin`, so a frontend on another domain can call the API.

## Run it locally

You need Java 8 or later and a MySQL database.

1. Create a database, for example `library`.
2. Set the connection details as environment variables:

   ```bash
   export DB_URL=jdbc:mysql://localhost:3306/library
   export DB_USERNAME=your_user
   export DB_PASSWORD=your_password
   ```

3. Start the API:

   ```bash
   ./mvnw spring-boot:run
   ```

4. Try it:

   ```bash
   curl -X POST http://localhost:8080/api/books \
     -H "Content-Type: application/json" \
     -d '{"title":"The Great Gatsby","branch":"Main Library","publisher":"Scribner","author":"F. Scott Fitzgerald"}'

   curl "http://localhost:8080/api/books?title=gatsby"
   ```

## Deployment

The Heroku Maven plugin in `pom.xml` deploys the app with `./mvnw heroku:deploy`. On Heroku, set `DB_URL`, `DB_USERNAME` and `DB_PASSWORD` as config vars; the app reads Heroku's `PORT` automatically.

## What I'd add next

- Input validation, so a book can't be saved without a title.
- Tests for each endpoint. The project only has Spring Boot's default context test.
- Pagination for `/api/books` once the catalog grows.
