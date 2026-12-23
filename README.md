# NexusBank Microservices

![Home page of the NexusBank interface](https://github.com/user-attachments/assets/35ec886c-9e07-44b5-971c-f956101084f7)

NexusBank is a learning project about microservices. It manages bank customers and their accounts (current and savings) with five Spring Boot applications and a React interface. I built it alone in February and March 2025.

> **Project status:** learning project, not a real banking system. There is no login, no money transfer and no transaction history. Run it on your own machine only.

## Contents

- [Architecture](#architecture)
- [API](#api)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Tests](#tests)
- [Known limits](#known-limits)

## Architecture

```mermaid
flowchart TD
    UI["React interface<br/>port 3000"] -->|HTTP| GW["Gateway<br/>port 8080"]
    GW -->|"/api/customers"| CUS["Customer service<br/>port 8081"]
    GW -->|"/api/accounts"| ACC["Account service<br/>port 8082"]
    CUS <-->|HTTP| ACC
    CUS --> CDB[("customer-service<br/>PostgreSQL")]
    ACC --> ADB[("account-service<br/>PostgreSQL")]
    GW -.->|finds services| DIS["Discovery, Eureka<br/>port 8761"]
    CUS -.->|registers| DIS
    ACC -.->|registers| DIS
    CFG["Config service<br/>port 8888"] -.->|settings at startup| GW
    CFG -.-> DIS
    CFG -.-> CUS
    CFG -.-> ACC
```

| Application | Port | Role |
| --- | --- | --- |
| `config-service` | 8888 | Gives each application its settings at startup, with Spring Cloud Config. By default it reads the [`configs/`](configs) folder from this GitHub repository. |
| `discovery-service` | 8761 | Eureka registry. The other services register here, so they can find each other by name. |
| `gateway-service` | 8080 | Single entry point for the interface. Routes each request to the right service with Spring Cloud Gateway. |
| `customer-service` | 8081 | Customers, stored in its own database. |
| `account-service` | 8082 | Accounts, stored in its own database. |

How the two business services work together:

- When an account is created, the account service asks the customer service for the customer.
- A customer can have one account of each type (`CURRENT`, `SAVING`). A second one of the same type is refused.
- When a customer is read, the customer service adds the accounts of that customer.
- When a customer is deleted, their accounts are deleted too.

UML diagrams: [class diagram](UML/NexusBank_Class-Diagram.pdf) and [use cases](UML/NexusBank_Use-Case.pdf).

## API

All addresses go through the gateway, `http://localhost:8080`.

| Method and path | Purpose |
| --- | --- |
| `GET /api/customers` | List customers |
| `GET /api/customers/search/{id}` | One customer, with their accounts |
| `POST /api/customers` | Create a customer (`name`, `email`) |
| `PUT /api/customers/{id}` | Update a customer |
| `DELETE /api/customers/{id}` | Delete a customer and their accounts |
| `GET /api/accounts` | List accounts |
| `GET /api/accounts/display/{id}` | One account |
| `GET /api/accounts/customer/{customerId}` | Accounts of a customer |
| `POST /api/accounts` | Create an account (`balance`, `customerId`, `type`) |
| `PUT /api/accounts/{id}` | Update an account |
| `DELETE /api/accounts/{id}` | Delete an account |
| `DELETE /api/accounts/customer/{customerId}` | Delete all accounts of a customer |

Swagger UI for the customer service: <http://localhost:8081/swagger-ui/index.html>.

## Tech stack

- **Backend:** Java 8, Spring Boot 2.7, Spring Cloud 2021 (Config, Gateway, Eureka), Spring Data JPA, MapStruct, Maven
- **Database:** PostgreSQL
- **Frontend:** React 18, TypeScript, Material UI, Tailwind CSS, Axios, React Router
- **Tests:** JUnit, Mockito

## Getting started

You need Java 8 or later, Maven, PostgreSQL on port 5432, and Node.js with npm.

1. Clone the repository:

   ```bash
   git clone https://github.com/Benfill/nexusbank-microservices.git
   cd nexusbank-microservices
   ```

2. Create two PostgreSQL databases, `customer-service` and `account-service`. Check that the database user and password in `configs/customer-service.yml` and `configs/account-service.yml` match your local PostgreSQL.

3. Create the file `backend/config-service/.env`. The config service does not start without it:

   ```env
   GIT_USERNAME=unused
   GIT_PASSWORD=unused
   ```

   These values are only needed to read a private repository, so leave them as shown. **Never put a real token in a file that you commit.**

4. Build the five applications:

   ```bash
   for service in config discovery gateway customer account; do
     mvn clean package -DskipTests -f backend/$service-service/pom.xml
   done
   ```

5. Start each application in its own terminal, in this order. Wait for each of the first two to be ready before you start the next one.

   ```bash
   # 1. Config service, reading your local configs/ folder
   cd backend/config-service
   java -jar target/config-0.0.1-SNAPSHOT.jar \
     --spring.profiles.active=native \
     --spring.cloud.config.server.native.search-locations=file:../../configs

   # 2 to 5. The others, each from the root of the repository
   mvn spring-boot:run -f backend/discovery-service/pom.xml
   mvn spring-boot:run -f backend/customer-service/pom.xml
   mvn spring-boot:run -f backend/account-service/pom.xml
   mvn spring-boot:run -f backend/gateway-service/pom.xml
   ```

   The two options after the first `java -jar` make your local changes in `configs/` count. Without them, the config service reads the settings published on GitHub.

6. Start the interface:

   ```bash
   cd app
   npm install
   npm start
   ```

Then open <http://localhost:3000> for the interface or <http://localhost:8761> for the Eureka dashboard. The gateway can answer 503 for about 30 seconds, until the services appear in Eureka.

## Tests

Run the tests of one service with `mvn test -f backend/customer-service/pom.xml`. The startup tests of the customer and account services need the config service and PostgreSQL to be running.

Results on 23 December 2026, with the applications running:

| Project | Tests | Result |
| --- | --- | --- |
| `customer-service` | 8 unit tests, 1 startup test | 9 passed |
| `account-service` | 2 unit tests, 1 startup test | 3 passed |
| `config-service`, `discovery-service`, `gateway-service` | 1 startup test each | 3 passed |
| `app` (React) | 1 test file | Fails to run: Jest cannot load the Axios module |

The unit tests cover reading and deleting customers, and creating accounts. Test coverage has not been measured.

## Known limits

- No authentication or authorisation: anyone who can reach the gateway can read and change the data.
- `backend/docker-compose.yml` is not complete. It lists the config, discovery and gateway services only, without the two business services or PostgreSQL, and the applications look for the config service on `localhost`. Use the steps above instead.
- The database password in `configs/` is a local development value.
