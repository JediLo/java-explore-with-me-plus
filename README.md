# Explore With Me

Microservices-based event management platform built with Java, Spring Boot, PostgreSQL and Docker.

The system allows users to create, search, and manage events, as well as track event statistics across services.

---

## Architecture

The system consists of two microservices:

### Main Service (EWM)
Handles core business logic and is organized into the following domains:

- **Users** — user management and profiles
- **Events** — event creation, publishing, and lifecycle management
- **Categories** — event categorization
- **Compilations** — curated collections of events
- **Comments** — comments on events
- **Requests** — participation requests for events

### Stats Service
Responsible for tracking event views and aggregating statistics.

Services communicate via REST APIs.

---

## Tech Stack

- Java 17
- Spring Boot
- Spring Data JPA
- Hibernate
- PostgreSQL
- REST API
- Docker / Docker Compose
- Maven
- QueryDSL
- Postman (API testing)

---

## Features

### Main Service
- Event creation and management
- Event search and filtering
- User management
- Event compilations
- Comments on events

### Stats Service
- Event view tracking
- Statistics aggregation
- REST API for stats collection

---

## API Testing

The project includes Postman collections used for functional testing of REST APIs.

Tests cover:
- REST endpoint validation
- Business logic verification
- DTO validation
- Error handling scenarios

---

## My Contribution

Worked as part of a 3-person development team on a microservices-based event management system.

My responsibilities included:

- Designed project structure and initial multi-service architecture
- Implemented DTO layer for statistics service
- Developed Compilations feature based on Swagger specification
- Contributed to Event service implementation (largest service in the system)
- Designed and configured Docker Compose environment for full system orchestration
- Wrote part of Postman API test collections for functional testing of REST endpoints

---

## Running the Project

The project is fully containerized and can be started using Docker Compose:

```bash
docker-compose up
```

## Notes

- Fully containerized microservices system
- Designed for distributed architecture and service communication via HTTP
- Databases are automatically initialized via Docker Compose