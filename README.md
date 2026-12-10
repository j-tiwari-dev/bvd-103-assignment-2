# McMasterful Books - Assignments 7 and 8

**BVD 103 | McMaster University Continuing Education**

## Overview

The McMasterful Books application is an event-driven microservices system built with Node.js, TypeScript, Koa, MongoDB, RabbitMQ, and Docker.

Assignment 7 transforms the application from a single backend into independently deployed microservices.

Assignment 8 extends that architecture by packaging the application into Docker images, publishing them to GitHub Container Registry (GHCR), and deploying the published images using Docker Compose.

The frontend supports book browsing, inventory visibility, shopping cart functionality, and order placement.

## Features

- Independent Books, Warehouse, and Orders REST APIs
- Koa and TypeScript
- Separate MongoDB databases for each API
- RabbitMQ event-driven communication
- Book catalogue management
- Warehouse inventory and shelf management
- Order creation and asynchronous fulfilment
- MongoDB transactions for inventory deductions
- Event-based stock synchronization
- Transactional fulfilment outbox
- tsoa OpenAPI generation
- Combined Swagger documentation
- Generated TypeScript SDK
- Docker Compose deployment
- Nginx reverse proxy
- McMasterful Books frontend with custom adapter
- Vitest automated testing
- GitHub Actions continuous integration
- Custom Docker images for five application services
- Automated Docker image publishing to GHCR
- Production deployment using published container images

---

# Assignment 7: Event-Driven Microservices

## Architecture

Assignment 7 separates the application backend into three independent APIs and a Swagger documentation service.

### Books API

Responsible for:

- Creating books
- Updating books
- Deleting books
- Listing and searching books
- Maintaining synchronized stock information

### Warehouse API

Responsible for:

- Warehouse inventory
- Shelf management
- Stock placement
- Stock deductions
- Transactional fulfilment processing
- Maintaining a local book catalogue

### Orders API

Responsible for:

- Creating orders
- Listing orders
- Tracking order status
- Requesting fulfilment through RabbitMQ
- Processing fulfilment results

### Swagger API

Provides combined OpenAPI documentation for the three APIs.

## Database Architecture

Each API has its own MongoDB server and database.

| Service       | Database                    |
| ------------- | --------------------------- |
| Books API     | mcmasterful-books-listings  |
| Warehouse API | mcmasterful-books-warehouse |
| Orders API    | mcmasterful-books-orders    |

The Warehouse MongoDB server uses a single-node replica set named `rs0` to support transactions.

Each API manages its own data.

Information needed by other services is synchronized through RabbitMQ events.

## RabbitMQ Messaging

RabbitMQ provides asynchronous communication between services.

The application uses a topic exchange:

`mcmasterful.events`

### Book Events

| Event       | Publisher     | Purpose                   |
| ----------- | ------------- | ------------------------- |
| BookAdded   | Books API     | Synchronize new books     |
| BookUpdated | Books API     | Synchronize book changes  |
| BookDeleted | Books API     | Synchronize book deletion |
| BookStocked | Warehouse API | Synchronize stock totals  |

### Order Events

| Event                    | Publisher     | Purpose                       |
| ------------------------ | ------------- | ----------------------------- |
| OrderFulfilmentRequested | Orders API    | Request inventory fulfilment  |
| OrderFulfilled           | Warehouse API | Confirm successful fulfilment |
| OrderFulfilmentFailed    | Warehouse API | Report fulfilment failure     |

## Order Fulfilment Process

1. A customer creates an order.
2. Orders API stores the order in its database.
3. The customer requests fulfilment.
4. Orders API publishes an `OrderFulfilmentRequested` event.
5. Warehouse API receives the request.
6. Warehouse validates available inventory.
7. MongoDB transactions protect multi-shelf deductions.
8. Warehouse records the fulfilment result.
9. RabbitMQ delivers the result to Orders API.
10. Orders API updates the order status.
11. Stock events synchronize inventory information with Books API.

Order fulfilment is asynchronous.

A fulfilment request returns HTTP `202 Accepted` while processing continues through RabbitMQ.

## Requirements

- Docker Desktop or Docker Engine
- Docker Compose
- Node.js 24 for local development
- npm
- Java 17 for OpenAPI SDK generation
- Git

## Installation

Clone the repository:

```bash
git clone https://github.com/j-tiwari-dev/bvd-103-assignment-2.git
```

Enter the project directory:

```bash
cd bvd-103-assignment-2
```

Install dependencies:

```bash
npm ci
```

## Running Assignment 7

Start the application:

```bash
docker compose -f docker-compose.assignment7.yaml up -d
```

Check container status:

```bash
docker compose -f docker-compose.assignment7.yaml ps
```

The deployment includes:

- mongo-books
- mongo-warehouse
- mongo-orders
- rabbitmq
- books-api
- warehouse-api
- orders-api
- swagger-api
- frontend
- nginx

The `prepare` service generates API documentation, routes, and the TypeScript SDK before the application services start.

### Initialize Warehouse MongoDB

For a new Warehouse MongoDB volume, initialize the replica set.

Open the MongoDB shell:

```bash
docker compose -f docker-compose.assignment7.yaml exec mongo-warehouse mongosh
```

Inside MongoDB, run:

```javascript
rs.initiate({
  _id: 'rs0',
  members: [
    {
      _id: 0,
      host: 'mongo-warehouse:27017',
    },
  ],
});
```

Verify:

```javascript
rs.status().members.map((m) => ({
  name: m.name,
  state: m.stateStr,
}));
```

The Warehouse MongoDB instance should report `PRIMARY`.

If the replica set is already initialized, do not initialize it again.

Exit MongoDB:

```javascript
exit;
```

### Stop Assignment 7

```bash
docker compose -f docker-compose.assignment7.yaml down
```

Do not use `down -v` unless you intentionally want to delete persistent database and RabbitMQ volumes.

## Application URLs

| Component           | URL                                 |
| ------------------- | ----------------------------------- |
| Website             | http://localhost:8081               |
| Books API           | http://localhost:8081/api/books     |
| Warehouse API       | http://localhost:8081/api/warehouse |
| Orders API          | http://localhost:8081/api/orders    |
| Swagger UI          | http://localhost:8081/api/docs/     |
| RabbitMQ Management | http://localhost:15672              |

### Direct API Ports

| Service             | Port  |
| ------------------- | ----- |
| Books API           | 3001  |
| Warehouse API       | 3002  |
| Orders API          | 3003  |
| Swagger API         | 3004  |
| Nginx               | 8081  |
| RabbitMQ Management | 15672 |

The APIs listen internally on port 3000.

Nginx routes requests to the appropriate service.

## OpenAPI Documentation

Each API generates its own OpenAPI specification.

Generate the specifications and routes:

```bash
for service in books-api warehouse-api orders-api; do
  (
    cd "services/$service" &&
    npx tsoa spec &&
    npx tsoa routes
  ) || exit 1
done
```

Generate the combined Swagger specification:

```bash
node services/swagger-api/src/combine-swagger.cjs
```

Generate the TypeScript SDK:

```bash
npx openapi-generator-cli generate \
  -i services/swagger-api/build/swagger.json \
  -g typescript-fetch \
  -o generated-client
```

Java 17 is required for SDK generation.

## Testing

### TypeScript

```bash
npm run check-types
```

Check each service:

```bash
for service in books-api warehouse-api orders-api swagger-api; do
  (
    cd "services/$service" &&
    npx tsc --noEmit
  ) || exit 1
done
```

### ESLint

```bash
npm run lint
```

### Prettier

```bash
npx prettier --check .
```

### Unit Tests

```bash
npm run test:ci
```

The unit tests use `mongodb-memory-server`.

MongoDB binary availability may vary depending on the operating system and CPU architecture.

### API Integration Tests

Start the Assignment 7 application before running:

```bash
npm run test:api
```

The API tests use the generated TypeScript SDK.

The Assignment 7 API base URL is:

`http://localhost:8081/api`

It can be configured through the `API_BASE_URL` environment variable.

### Docker Configuration Validation

```bash
docker compose -f docker-compose.assignment7.yaml config --quiet
```

### Check Service Health

```bash
curl http://localhost:8081/api/books
curl http://localhost:8081/api/orders
curl http://localhost:3004/health
```

## Integration Testing

The following application workflow was manually verified during Assignment 7:

1. Create a book.
2. Synchronize the book with Warehouse and Orders.
3. Add inventory to a warehouse shelf.
4. Synchronize stock with Books API.
5. Create an order.
6. Request order fulfilment.
7. Process inventory deductions.
8. Update the order status.
9. Synchronize the remaining stock.

### Verified Example

| Item                          | Result    |
| ----------------------------- | --------- |
| Initial warehouse inventory   | 5 books   |
| Fulfilment quantity           | 2 books   |
| Remaining warehouse inventory | 3 books   |
| Final order status            | Fulfilled |
| Books API synchronized stock  | 3 books   |

The frontend was also tested for book browsing, adding a book to the cart, and placing orders.

## Assignment 7 GitHub Actions

The repository includes automated CI checks for:

1. Format and Lint
2. TypeScript validation
3. Unit and Warehouse Tests
4. Generated SDK API Integration Tests

The Assignment 7 workflow generates service-specific OpenAPI specifications, combines Swagger documentation, generates the SDK, and starts the required services for integration testing.

The workflow uses Node.js and Java for code generation and testing.

## Reliability Considerations

The application uses durable RabbitMQ queues and persistent messages for event delivery.

Warehouse fulfilment uses MongoDB transactions to protect multi-shelf inventory deductions.

A fulfilment outbox records events for subsequent publishing.

Additional production-hardening considerations include:

- Initial synchronization of existing records
- Recovery from failed event publishing
- Duplicate event handling
- Out-of-order event delivery
- RabbitMQ reconnection
- Monitoring and dead-letter handling

## Assignment 7 Submission

Repository:

https://github.com/j-tiwari-dev/bvd-103-assignment-2

Development branch:

`main`

Release tag:

`assignment-7`

---

# Assignment 8: Containerization and Deployment

## Overview

Assignment 8 extends the event-driven microservices architecture developed in Assignment 7.

Instead of running application code through source-mounted Node.js containers, Assignment 8 packages the application into reusable Docker images.

These images are built automatically using GitHub Actions and published to GitHub Container Registry (GHCR).

A separate production Docker Compose configuration allows the application to run using published images without requiring the application source code to be mounted into the containers.

## Assignment 8 Objectives

The main objectives are:

1. Create Dockerfiles for the application services.
2. Package application code and dependencies into Docker images.
3. Containerize the McMasterful Books frontend with the custom adapter.
4. Configure database and RabbitMQ connections using environment variables.
5. Build and publish images automatically using GitHub Actions.
6. Publish images for commits and GitHub releases.
7. Create a production Docker Compose configuration.
8. Verify that the website and APIs work using published images.

## Containerized Services

Assignment 8 creates five custom Docker images.

| Service       | Dockerfile                        | Image                     |
| ------------- | --------------------------------- | ------------------------- |
| Books API     | services/books-api/Dockerfile     | assignment8-books-api     |
| Warehouse API | services/warehouse-api/Dockerfile | assignment8-warehouse-api |
| Orders API    | services/orders-api/Dockerfile    | assignment8-orders-api    |
| Swagger API   | services/swagger-api/Dockerfile   | assignment8-swagger-api   |
| Frontend      | Dockerfile.frontend               | assignment8-frontend      |

The supporting infrastructure continues to use existing images:

- MongoDB 7
- RabbitMQ 4 Management
- Nginx Alpine

## Dockerfile Configuration

Each Node.js API Dockerfile uses Node.js 24.

The Dockerfiles:

1. Set the application working directory.
2. Copy the npm package files.
3. Install dependencies using `npm ci`.
4. Copy the required application and shared service code.
5. Generate API routes and OpenAPI specifications where required.
6. Configure the application startup command.

The Swagger image generates the combined API documentation from the Books, Warehouse, and Orders specifications.

The frontend Dockerfile extends the McMasterful Books image and includes the custom adapter and generated TypeScript SDK.

## Build Docker Images Locally

From the repository root:

```bash
docker build -f services/books-api/Dockerfile -t assignment8-books-api .

docker build -f services/warehouse-api/Dockerfile -t assignment8-warehouse-api .

docker build -f services/orders-api/Dockerfile -t assignment8-orders-api .

docker build -f services/swagger-api/Dockerfile -t assignment8-swagger-api .

docker build -f Dockerfile.frontend -t assignment8-frontend .
```

The frontend build requires the generated TypeScript SDK to exist in the build context.

Generate the SDK using the OpenAPI commands documented in the Assignment 7 section before building the frontend image.

Verify the images:

```bash
docker images
```

## Local Docker Compose Deployment

Assignment 8 includes:

`docker-compose.assignment8.yaml`

This configuration uses the locally built application images.

Start the application:

```bash
docker compose -p assignment8 -f docker-compose.assignment8.yaml up -d
```

Check container status:

```bash
docker compose -p assignment8 -f docker-compose.assignment8.yaml ps -a
```

The deployment includes:

- Books API
- Warehouse API
- Orders API
- Swagger API
- McMasterful Books frontend
- Three MongoDB servers
- RabbitMQ
- Nginx

The application services use Docker networking to communicate with the supporting infrastructure.

### MongoDB Replica Set

The Warehouse API requires a MongoDB replica set for transactional inventory operations.

For a new MongoDB data volume, initialize the replica set:

```bash
docker compose -p assignment8 -f docker-compose.assignment8.yaml exec mongo-warehouse mongosh
```

Inside MongoDB:

```javascript
rs.initiate({
  _id: 'rs0',
  members: [
    {
      _id: 0,
      host: 'mongo-warehouse:27017',
    },
  ],
});
```

Verify:

```javascript
rs.status().members[0].stateStr;
```

The expected result is:

`PRIMARY`

Do not initialize the replica set again if it is already configured.

## Environment Variables

The application uses environment variables to configure connections between services.

Examples include:

| Variable     | Purpose                    |
| ------------ | -------------------------- |
| PORT         | API listening port         |
| MONGODB_URL  | MongoDB connection string  |
| RABBITMQ_URL | RabbitMQ connection string |

These variables allow the container images to be configured for different deployment environments.

The application images do not require database connection strings to be hardcoded into the Dockerfiles.

## GitHub Actions Docker Publishing

Assignment 8 introduces the workflow:

`.github/workflows/docker-publish.yml`

The workflow automatically builds and publishes Docker images to GitHub Container Registry.

### Workflow Process

1. Check out the repository.
2. Configure Node.js and Java.
3. Install npm dependencies.
4. Generate the OpenAPI specifications.
5. Generate the TypeScript SDK.
6. Configure Docker Buildx.
7. Authenticate to GitHub Container Registry.
8. Build the Docker images.
9. Publish the images to GHCR.

The workflow uses a matrix to publish the five application services.

### Publishing Triggers

Images are published when:

- Commits are pushed to GitHub.
- A GitHub release is published.
- The workflow is manually triggered.

Images are tagged according to the Git reference.

Release builds use matching release tags.

## GitHub Container Registry

The five published image repositories are:

### Books API

`ghcr.io/j-tiwari-dev/bvd-103-assignment-2/books-api`

### Warehouse API

`ghcr.io/j-tiwari-dev/bvd-103-assignment-2/warehouse-api`

### Orders API

`ghcr.io/j-tiwari-dev/bvd-103-assignment-2/orders-api`

### Swagger API

`ghcr.io/j-tiwari-dev/bvd-103-assignment-2/swagger-api`

### Frontend

`ghcr.io/j-tiwari-dev/bvd-103-assignment-2/frontend`

The images can be downloaded using Docker when the registry permissions allow access.

## Production Docker Compose

Assignment 8 includes:

`production.docker-compose.yaml`

This configuration references published GHCR images rather than locally built images.

The production configuration includes:

- Published application images
- MongoDB databases
- RabbitMQ messaging
- Nginx reverse proxy
- Environment-variable-based connection configuration
- Persistent Docker volumes

### Download Published Images

```bash
docker compose -p assignment8 -f production.docker-compose.yaml pull
```

### Start Production Deployment

```bash
docker compose -p assignment8 -f production.docker-compose.yaml up -d --no-build
```

### Check Production Containers

```bash
docker compose -p assignment8 -f production.docker-compose.yaml ps -a
```

The production deployment uses the same application architecture as Assignment 7, but the custom application services run from published images.

### Stop Production Deployment

```bash
docker compose -p assignment8 -f production.docker-compose.yaml down
```

Persistent volumes are retained unless explicitly removed.

## Production Testing

Validate the production configuration:

```bash
docker compose -f production.docker-compose.yaml config --quiet
```

Check application endpoints:

```bash
curl http://localhost:3001/books
curl http://localhost:3003/orders
curl http://localhost:3004/health
curl http://localhost:8081/
curl http://localhost:8081/api/books
```

The application should return successful HTTP responses when the services are healthy.

The frontend can be accessed at:

http://localhost:8081/

Swagger documentation can be accessed at:

http://localhost:8081/api/docs/

### Functional Verification

The following functionality should be checked:

1. Browse the book catalogue.
2. View available inventory.
3. Add books to the shopping cart.
4. Create an order.
5. Request order fulfilment.
6. Verify inventory deductions.
7. Confirm order status updates.
8. Verify stock synchronization between services.

These tests validate that the published container images work together through Docker Compose.

## Assignment 8 Release

Repository:

https://github.com/j-tiwari-dev/bvd-103-assignment-2

Main branch:

`main`

Assignment 8 branch:

`assignment-8`

Release tag:

`assignment-8`

The Assignment 8 release identifies the version containing the containerization, automated image publishing, and production deployment configuration.

The release-triggered GitHub Actions workflow publishes images using the matching release tag.

## Assignment 8 Summary

Assignment 8 extends the application from a source-mounted development deployment to a containerized deployment workflow.

The implementation includes:

- Five custom Docker images
- Independent API containers
- Containerized frontend with custom adapter
- Automated image builds
- GitHub Container Registry publishing
- Release-based image tagging
- Production Docker Compose deployment
- Environment-variable-based service configuration
- Persistent databases and messaging infrastructure

The result is a reusable deployment process that builds on the event-driven microservices architecture developed in Assignment 7.

---

# Previous Assignments

## Assignment 6

Assignment 6 introduced Docker deployment, Nginx reverse proxy, round-robin load balancing, and HTTP caching.

## Assignment 7

Assignment 7 introduced independently deployed services, RabbitMQ messaging, separate databases, and event-driven synchronization.

## Assignment 8

Assignment 8 introduced Docker image packaging, automated image publishing, and production deployment using GitHub Container Registry.
