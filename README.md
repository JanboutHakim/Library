# Library Management API

A Java and Spring Boot API for managing a library catalogue, patron records, and book loans. The project includes record validation, database-backed user lookup, and tests for the book controller and service.

## Features

- Create, list, update, and delete books and patrons.
- Record a borrow or return against a book and a patron.
- Store records in MySQL with Spring Data JPA.
- Load users from the database with Spring Security and hash new account passwords with BCrypt.

## Stack

- Java 21 and Maven
- Spring Boot 3.3.5, Spring MVC, Spring Data JPA, and Spring Security
- MySQL, Jakarta Validation, JUnit, and Mockito

## Run locally

1. Install JDK 21, Maven, and MySQL. Check that `mvn -version` reports Java 21.
2. Create a local MySQL database named `library` and grant a local MySQL user access to it.
3. Set these environment variables for your database. The application updates the schema on startup.

   | Environment variable | Local value |
   | --- | --- |
   | `SPRING_DATASOURCE_URL` | `jdbc:mysql://localhost:3306/library` |
   | `SPRING_DATASOURCE_USERNAME` | Your local MySQL username |
   | `SPRING_DATASOURCE_PASSWORD` | Your local MySQL password |

4. Clone the repository and start the application.

   ```sh
   git clone https://github.com/JanboutHakim/Library.git
   cd Library
   mvn spring-boot:run
   ```

The default server address is `http://localhost:8080`. Use an account configured in your development database when accessing protected routes.

## API routes

Run the following requests with an authenticated API client such as Postman. Spring Security applies to the routes below.

| Method and route | Purpose |
| --- | --- |
| `GET /api/books` and `GET /api/books/{id}` | List books or retrieve one book |
| `POST /api/books` | Create a book |
| `PUT /api/books/{id}` and `DELETE /api/books/{id}` | Update or remove a book |
| `GET /api/patrons` and `GET /api/patrons/{id}` | List patrons or retrieve one patron |
| `POST /api/patrons` | Create a patron |
| `PUT /api/patrons/{id}` and `DELETE /api/patrons/{id}` | Update or remove a patron |
| `POST /api/borrow/{bookId}/patron/{patronId}` | Record a loan |
| `PUT /api/return/{bookId}/patron/{patronId}` | Record a return |

## Tests

Run the isolated Mockito tests for the book controller and service.

```sh
mvn "-Dtest=BookControllerTest,BookServiceTest" test
```

Run `mvn test` with MySQL and your database settings in place to include the Spring application-context test.
