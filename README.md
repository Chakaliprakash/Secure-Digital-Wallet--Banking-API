<div align="center">

# Secure Digital Wallet

<p><em>A Spring Boot digital wallet API demonstrating authenticated banking operations, transaction handling, and request validation.</em></p>

[Repository](https://github.com/Chakaliprakash/Secure-Digital-Wallet--Banking-API) · [Issues](https://github.com/Chakaliprakash/Secure-Digital-Wallet--Banking-API/issues) · [Developer portfolio](https://prakash-chakali-portfolio.vercel.app/)

<sub>Prakash Chakali · Project documentation</sub>

</div>

---

## Features

- User registration and authentication with JWT.
- Wallet and balance retrieval.
- Deposit and withdrawal operations.
- Bank account and transaction endpoints.
- Request validation and centralized exception handling.
- OpenAPI documentation through Springdoc.

## Technology Stack

- Java 21 and Spring Boot 3
- Spring Security and JWT
- Spring Data JPA and PostgreSQL
- H2 for the development profile
- Maven and Docker Compose

## Run Locally

### Option 1: Development profile

The repository includes an H2 in-memory configuration.

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

### Option 2: PostgreSQL

Configure the PostgreSQL connection in `src/main/resources/application.properties`, then start the application with the default profile.

## API Documentation

When the application is running, open:

`http://localhost:8080/swagger-ui.html`

The wallet endpoints are under `/api/v1/wallets`. Review the controller classes for the complete endpoint list.

## Security

Use environment-specific secrets and database credentials. Do not use committed sample credentials or signing keys in a deployed environment.

## Author

[Prakash Chakali](https://github.com/Chakaliprakash)

