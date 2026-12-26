# Hello World - Spring Boot

A minimal Spring Boot REST application. It exposes one endpoint:

- `GET /` → `Hello World`

## Requirements

- Java 17 or newer
- Maven 3.6+ (or use your IDE's Maven integration)

## Run

From this project directory:

```bash
mvn spring-boot:run
```

Open http://localhost:8080/ in your browser. You should see:

```text
Hello World
```

## Build and test

```bash
mvn test
mvn clean package
```

The executable JAR will be created in `target/`.
