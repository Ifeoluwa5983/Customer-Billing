# Customer Billing

A simple customer billing and wallet-funding system built as three Spring Boot microservices that talk over HTTP and RabbitMQ, with PostgreSQL for storage. Everything runs together with Docker Compose.

## How it works

1. **Customer-Service** (port 5000) registers a customer and saves it in the `customers` database. It then calls Billing-Service to create a wallet for that customer.
2. **Billing-Service** (port 7000) owns wallets and transactions in the `billing` database. When an account is funded it records a `PENDING` transaction, publishes it to RabbitMQ, marks it `COMPLETED` and updates the wallet balance.
3. **Billing-Worker-Service** (port 8080) listens on the RabbitMQ queue and logs each transaction it receives.

Customer-Service is the entry point for clients; it forwards funding requests to Billing-Service with `RestTemplate`.

## Containers

`docker-compose.yml` starts six containers:

| Container | Purpose | Port |
| --- | --- | --- |
| `postgres` | PostgreSQL database | 5432 |
| `pgadmin` | pgAdmin web UI for Postgres | 5050 |
| `rabbitmq` | RabbitMQ with the management plugin | 5672, 15672 |
| `customer` | Customer-Service | 5000 |
| `billing` | Billing-Service | 7000 |
| `worker` | Billing-Worker-Service | 8080 |

## Data model

- `customers` database: `customer` table (id, first name, last name, phone number, created date).
- `billing` database: `wallet` table (id, customer id, balance, created and updated dates) and `billing_transaction` table (id, account id, amount, balance, status, created date).

Tables are created by Hibernate on startup (`ddl-auto: create`).

## API endpoints

Customer-Service:

| Method | Path | Body | Description |
| --- | --- | --- | --- |
| POST | `/api/v1/customers` | `{ "firstName", "lastName", "phoneNumber" }` | Register a customer and create their wallet |
| POST | `/api/v1/customers/account/fund` | `{ "customerId", "amount" }` | Fund a customer's wallet |

Billing-Service (called internally by Customer-Service):

| Method | Path | Description |
| --- | --- | --- |
| GET | `/api/v1/wallets/{customerId}` | Create a wallet for a customer |
| POST | `/api/v1/wallets/` | Fund a wallet and publish the transaction to RabbitMQ |

Postman documentation: https://documenter.getpostman.com/view/12585925/VUqoPHq8

## Tech stack

- Java 17
- Spring Boot 2.5 / 2.7 (Web, Data JPA), Spring AMQP
- PostgreSQL, RabbitMQ
- ModelMapper, Lombok
- Maven multi-module build
- Docker and Docker Compose

## Project structure

```
pom.xml                     parent Maven build
docker-compose.yml          all containers
Customer-Service/           customer registration and funding entry point
Billing-Service/            wallets, transactions, RabbitMQ producer
Billing-Worker-Service/     RabbitMQ consumer
```

## Getting started

Prerequisites: Docker and Docker Compose. JDK 17 and Maven if you rebuild the service jars.

Each service's Dockerfile copies the jar from its `target/` folder, so build the jars first if you change the code:

```bash
mvn clean package
```

Then build and start everything:

```bash
docker-compose build --no-cache
docker-compose up -d
```

Stop it with:

```bash
docker-compose down
```

Database credentials, RabbitMQ credentials and service hosts are passed to the containers as environment variables in `docker-compose.yml`. To browse the databases, open pgAdmin on `http://localhost:5050` and connect to host `postgres` with the user and password from that file.
