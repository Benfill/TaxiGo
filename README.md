# TaxiGo

REST API for a taxi company: drivers, vehicles and reservations, with statistics for each. It was built by a team of three in November 2024 as a YouCode project.

> **Project status:** school project, not deployed. It has no user accounts.

## Features

| Resource | Endpoints |
| --- | --- |
| Drivers | `/api/drivers`: list, read, create, update, delete, `/availability/{id}`, `/analytics` |
| Vehicles | `/api/vehicles`: `/all`, `/{id}`, `/add`, `/update/{id}`, `/delete/{id}`, `/analytics` |
| Reservations | `/api/reservations`: list, read, create, update, delete, `/analytics` |

## Architecture

A layered Spring Boot application: controllers, services, data access and entities, with DTOs and mappers. Liquibase creates the tables and the reference data at startup.

UML: [class diagram](UML/ClassDiagramTaxiGo.pdf) and [use case diagram](UML/UseCaseTaxiGo.pdf)

## Tech stack

Java 8, Spring Boot 2, Spring Data JPA, Liquibase, H2, MapStruct, Lombok, Swagger, JUnit and Mockito. Example settings for MySQL and PostgreSQL are included.

## Getting started

You need Java 8 or later and Maven.

```bash
git clone https://github.com/Benfill/TaxiGo.git
cd TaxiGo/TaxiGo
mvn spring-boot:run
```

The API listens on <http://localhost:8080>. Swagger UI is at <http://localhost:8080/swagger-ui/index.html>.

The default profile, `dev`, uses an H2 database in memory. The files `application-qa.yaml` (MySQL) and `application-prod.yaml` (PostgreSQL) are starting points: put your own database settings in them.

## Tests

```bash
mvn test
```

All 28 tests passed on 23 December 2026.

## Team

Anass Benfillous ([@Benfill](https://github.com/Benfill)), Abdellah Talemsi and Anouar Belhassan
