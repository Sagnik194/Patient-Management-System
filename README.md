# Patient Management System

A Java and Spring Boot microservices application for managing patient records and coordinating related healthcare services.

## Services

- **Patient Service** — manages patient records.
- **Billing Service** — handles billing operations and exposes a gRPC interface.
- **Notification Service** — processes service notifications using Kafka.
- **Auth Service** — provides authentication using Spring Security and JWT.

## Technology Stack

- Java and Spring Boot
- Maven
- PostgreSQL
- Apache Kafka
- gRPC and Protocol Buffers
- Spring Security and JSON Web Tokens

## Project Structure

The application source is under `java-spring-microservices-main`. It contains the microservices and their individual Maven and Spring configuration.

## Configuration

Services use environment variables for database credentials and URLs, Kafka broker addresses, and gRPC connectivity. Set the required values for your local environment before starting the services. Keep real credentials out of source control.

## Running Locally

1. Install a compatible Java Development Kit and Maven.
2. Start the required PostgreSQL and Kafka services.
3. Configure the environment variables expected by each service.
4. Build and run the services from their Maven projects under `java-spring-microservices-main`.

Exact commands and ports depend on the checked-in Maven and application configuration.

## License

No license has been specified.
