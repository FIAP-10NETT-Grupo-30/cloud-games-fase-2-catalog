# Tech Challenge - FIAP Cloud Games - 10NETT - Group 30 - Phase 2

![Build & Tests](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-catalog/actions/workflows/build-and-test.yml/badge.svg)
[![Version](https://img.shields.io/github/v/tag/FIAP-10NETT-Grupo-30/cloud-games-fase-2-catalog?label=version&sort=semver)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-catalog/tags)

## Catalog Microservice (CatalogAPI)

This repository contains the **Catalog Microservice** of the FIAP Cloud Games application, responsible for managing games, shopping carts, orders, promotions, and users’ game libraries in the event-driven microservices architecture.

---

## Table of Contents 📝

- Documents
  - [Phase 2 TC Instructions (Orchestration Repository)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration/blob/main/docs/TC-NETT-FASE-2.md)
  - [Collaboration Process (Orchestration Repository)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration/blob/main/docs/PROCESSO-COLABORACAO.md)
  - [Flows (Orchestration Repository)](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration/blob/main/docs/Fluxos/README.md)
  - [Kubernetes](./k8s/README.md)
- [About this Microservice](#sobre-este-microsservico)
  - [Responsibilities](#responsabilidades)
  - [Integration Flows](#fluxos-de-integracao)
- [How to run the project](#como-rodar-o-projeto)
  - [Prerequisites](#pre-requisitos)
  - [Running locally with Docker Compose](#executando-localmente-com-docker-compose)
  - [Running locally with . NET](#executando-localmente-com-net)
  - [Kubernetes Deployment](#deploy-no-kubernetes)
- [Folder Structure](#estrutura-de-pastas)
- [Project Architecture](#arquitetura-do-projeto)
- [Environment Variables](#variaveis-de-ambiente)
- [API Endpoints](#endpoints-da-api)

---

<a id="sobre-este-microsservico"></a>
## About this Microservice 🎯

<a id="responsabilidades"></a>
### Responsibilities

The **Catalog Microservice** is responsible for:

- ✅ **Game Management**:  Full game CRUD (listing, details, creation, updates, deletion)
- ✅ **Shopping Carts**: Per-user cart management (add, remove, clear items)
- ✅ **Orders**: Order creation and management from the cart
- ✅ **Promotions**: Management of game promotions and discounts
- ✅ **Game Library**: Management of each user’s personal game library
- ✅ **Payments Integration**: Sending commands and consuming events from the Payments service
- ✅ **Data Seeding**: Populates the initial catalog with sample games

<a id="fluxos-de-integracao"></a>
### Integration Flows

#### 1️⃣ Order Creation Flow

```mermaid
sequenceDiagram
    participant User
    participant CatalogAPI
    participant RabbitMQ
    participant PaymentsAPI

    User->>CatalogAPI: POST /api/Orders (Create Order)
    CatalogAPI->>CatalogAPI: Validate Cart and Games
    CatalogAPI->>CatalogAPI: Create Order
    CatalogAPI->>CatalogAPI: Clear Cart
    CatalogAPI->>RabbitMQ: Send InitiatePaymentCommand
    CatalogAPI-->>User: 201 Created (OrderId)
    RabbitMQ->>PaymentsAPI: Consume InitiatePaymentCommand
    PaymentsAPI->>PaymentsAPI: Generate Payment Link
    PaymentsAPI->>RabbitMQ: Publish PaymentLinkGeneratedEvent
```

**Command Sent:**
- **Queue**: `payments.commands`
- **Command**: `InitiatePaymentCommand`
- **Data**: `OrderId`, `Amount`, `UserId`, `UserEmail`

#### 2️⃣ Payment Link Generated Flow

```mermaid
sequenceDiagram
    participant PaymentsAPI
    participant RabbitMQ
    participant CatalogAPI

    PaymentsAPI->>RabbitMQ: Publish PaymentLinkGeneratedEvent
    RabbitMQ->>CatalogAPI: Consume PaymentLinkGeneratedEvent
    CatalogAPI->>CatalogAPI: Update Order with TransactionId
```

**Event Consumed:**
- **Queue**: `catalog.events`
- **Event**: `PaymentLinkGeneratedEvent`
- **Data**: `OrderId`, `UserEmail`, `PaymentTransactionId`, `PaymentLinkUrl`
- **Action**: Updates the order with the payment transaction ID

#### 3️⃣ Payment Succeeded Flow

```mermaid
sequenceDiagram
    participant PaymentsAPI
    participant RabbitMQ
    participant CatalogAPI

    PaymentsAPI->>RabbitMQ: Publish PaymentSucceededEvent
    RabbitMQ->>CatalogAPI: Consume PaymentSucceededEvent
    CatalogAPI->>CatalogAPI: Mark Order as Paid
    CatalogAPI->>CatalogAPI: Add Games to Library
```

**Event Consumed:**
- **Queue**: `catalog.events`
- **Event**: `PaymentSucceededEvent`
- **Data**: `OrderId`, `UserEmail`, `PaymentTransactionId`, `ProcessedAt`
- **Action**: Marks the order as paid and adds all games from the order to the user’s library

#### 4️⃣ Payment Failed Flow

```mermaid
sequenceDiagram
    participant PaymentsAPI
    participant RabbitMQ
    participant CatalogAPI

    PaymentsAPI->>RabbitMQ: Publish PaymentFailedEvent
    RabbitMQ->>CatalogAPI: Consume PaymentFailedEvent
    CatalogAPI->>CatalogAPI: Cancel Order
```

**Event Consumed:**
- **Queue**: `catalog.events`
- **Event**: `PaymentFailedEvent`
- **Data**: `OrderId`, `UserEmail`, `FailedReason`
- **Action**: Cancels the order and records the failure reason

#### 5️⃣ Order Refund Flow

```mermaid
sequenceDiagram
    participant User
    participant CatalogAPI
    participant RabbitMQ
    participant PaymentsAPI

    User->>CatalogAPI: POST /api/Orders/{id}/refund
    CatalogAPI->>CatalogAPI: Validate Order and Permissions
    CatalogAPI->>CatalogAPI: Mark as RefundRequested
    CatalogAPI->>RabbitMQ: Send RefundPaymentCommand
    CatalogAPI-->>User: 202 Accepted
    RabbitMQ->>PaymentsAPI: Consume RefundPaymentCommand
    PaymentsAPI->>PaymentsAPI: Process Refund
    PaymentsAPI->>RabbitMQ: Publish PaymentRefundedEvent
    RabbitMQ->>CatalogAPI: Consume PaymentRefundedEvent
    CatalogAPI->>CatalogAPI: Mark Order as Refunded
    CatalogAPI->>CatalogAPI: Remove Games from Library
```

**Command Sent:**
- **Queue**: `payments.commands`
- **Command**: `RefundPaymentCommand`
- **Data**: `OrderId`, `UserId`, `Reason`

**Event Consumed:**
- **Queue**: `catalog.events`
- **Event**: `PaymentRefundedEvent`
- **Data**: `OrderId`, `UserEmail`, `RefundedAt`
- **Action**: Marks the order as refunded and removes all games from the user’s library

#### 6️⃣ Refund Failed Flow

```mermaid
sequenceDiagram
    participant PaymentsAPI
    participant RabbitMQ
    participant CatalogAPI

    PaymentsAPI->>RabbitMQ: Publish PaymentRefundFailedEvent
    RabbitMQ->>CatalogAPI: Consume PaymentRefundFailedEvent
    CatalogAPI->>CatalogAPI: Record Refund Failure
```

**Event Consumed:**
- **Queue**: `catalog.events`
- **Event**: `PaymentRefundFailedEvent`
- **Data**: `OrderId`, `UserEmail`, `FailedReason`
- **Action**: Keeps the order status and records a failure in the refund process

---

### Summary of Consumed Events

| Event | Action in Catalog | Consumer |
|--------|----------------|----------|
| `PaymentLinkGeneratedEvent` | Updates the order with the transaction ID | `PaymentLinkGeneratedConsumer` |
| `PaymentSucceededEvent` | Marks as paid + adds games to the library | `PaymentSucceededConsumer` |
| `PaymentFailedEvent` | Cancels the order | `PaymentFailedConsumer` |
| `PaymentRefundedEvent` | Marks as refunded + removes games from the library | `PaymentRefundedConsumer` |
| `PaymentRefundFailedEvent` | Records refund failure | `PaymentRefundFailedConsumer` |

---

<a id="como-rodar-o-projeto"></a>
## How to run the project ▶️

<a id="pre-requisitos"></a>
### Prerequisites ⚙️

- [Git](https://git-scm.com/downloads) installed on your machine
- [Docker Desktop](https://www.docker.com/get-started) installed and running
- [. NET 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) or later (for local execution without Docker)
- [DBeaver](https://dbeaver.io/download/) or another SQL Server-compatible database client

<a id="executando-localmente-com-docker-compose"></a>
### Running locally with Docker Compose ⚡

**The recommended way to run the full application is through the [Orchestration Repository](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration)**, which contains all required docker-compose files and scripts. 

See the [Docker Compose execution guide](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration/blob/main/docs/Compose/README.md) in the orchestration repository. 

<a id="executando-localmente-com-net"></a>
### Running locally with . NET 🔧

For local development without Docker: 

1. Clone the repository: 
   ```bash
   git clone https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-catalog.git
   cd cloud-games-fase-2-catalog
   ```

2. Restore the . NET tools:
   ```bash
   dotnet tool restore
   ```

3. Configure User Secrets:
   ```bash
   cd src/Fiap.CloudGames.API
   dotnet user-secrets init
   
   # Configure the required secrets
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost,1433;Database=CloudGamesCatalog;User Id=sa;Password=SuaSenha;TrustServerCertificate=True;"
   dotnet user-secrets set "RabbitMq:HostName" "localhost"
   dotnet user-secrets set "RabbitMq:UserName" "guest"
   dotnet user-secrets set "RabbitMq:Password" "guest"
   dotnet user-secrets set "Jwt:Secret" "sua-chave-secreta-jwt-com-pelo-menos-32-caracteres"
   dotnet user-secrets set "Jwt:Issuer" "cloud-games"
   dotnet user-secrets set "Jwt:Audience" "cloud-games-audience"
   ```

4. Ensure the infrastructure is running:
   ```bash
   cd ../../cloud-games-fase-2-orchestration
   docker-compose -f docker-compose.infra.yaml up -d
   ```

5. Apply database migrations: 
   ```bash
   cd ../cloud-games-fase-2-catalog
   dotnet ef database update --project src/Fiap.CloudGames.Infrastructure --startup-project src/Fiap.CloudGames.API --context AppDbContext
   ```

6. Run the application: 
   ```bash
   dotnet run --project src/Fiap.CloudGames.API
   ```

7. Open Swagger: 
   ```
   http://localhost:5214/swagger
   ```

<a id="deploy-no-kubernetes"></a>
### Kubernetes Deployment ☸️

See the [Kubernetes documentation](./k8s/README.md) for detailed instructions. 

Command summary: 

```bash
# Build the Docker image
docker build -t cloud-games-catalog-svc:latest .

# Apply the manifests
kubectl apply -f k8s/fcg-apps-namespace.yaml
kubectl apply -f k8s/externalnames-service.yaml
kubectl apply -f k8s/catalog-secret.yaml
kubectl apply -f k8s/catalog-configmap.yaml
kubectl apply -f k8s/catalog-service.yaml
kubectl apply -f k8s/catalog-deployment.yaml

# Check the status
kubectl get pods -n fcg-apps
kubectl get services -n fcg-apps
```

**Open Swagger (Kubernetes):**
```
http://localhost:30081/swagger/index.html
```

---

<a id="estrutura-de-pastas"></a>
## Folder Structure 📁

```
├── . config/
│   └── dotnet-tools.json              # .NET CLI tool settings (EF Core)
│
├── k8s/                                # Kubernetes manifests
│   ├── templates/                      # Sample templates for secrets
│   ├── fcg-apps-namespace.yaml         # Kubernetes namespace
│   ├── externalnames-service.yaml      # ExternalNames for SQL Server, RabbitMQ, and Loki
│   ├── catalog-secret.yaml             # Secrets (not committed - use the template)
│   ├── catalog-configmap.yaml          # ConfigMaps with non-sensitive settings
│   ├── catalog-service.yaml            # Kubernetes Service (NodePort)
│   ├── catalog-deployment.yaml         # Kubernetes Deployment
│   └── README.md                       # Detailed Kubernetes documentation
│
├── src/
│   ├── Fiap.CloudGames.API/           # API layer
│   │   ├── Controllers/                # REST controllers
│   │   │   ├── GamesController. cs      # Game endpoints
│   │   │   ├── CartsController.cs      # Cart endpoints
│   │   │   ├── OrdersController.cs     # Order endpoints
│   │   │   ├── PromotionsController.cs # Promotion endpoints
│   │   │   └── LibraryController.cs    # Library endpoints
│   │   └── Program.cs                  # Application entry point
│   │
│   ├── Fiap.CloudGames.Application/   # Application services and use cases
│   │   ├── Games/                      # Games context
│   │   │   ├── Services/               # Business services
│   │   │   ├── Dtos/                   # DTOs
│   │   │   └── Validators/             # FluentValidation validators
│   │   ├── Carts/                      # Carts context
│   │   │   ├── Services/
│   │   │   └── Dtos/
│   │   ├── Orders/                     # Orders context
│   │   │   ├── Services/
│   │   │   └── Dtos/
│   │   ├── Promotions/                 # Promotions context
│   │   │   ├── Services/
│   │   │   └── Dtos/
│   │   ├── UserGamesLibrary/           # Library context
│   │   │   ├── Services/
│   │   │   └── Dtos/
│   │   └── Payments/                   # Payments integration
│   │       ├── Consumers/              # Payment event consumers
│   │       ├── Commands/               # Commands sent to Payments
│   │       └── Events/                 # Event definitions
│   │
│   ├── Fiap.CloudGames.Domain/        # Entities, Value Objects, Enums, and Interfaces
│   │   ├── Games/
│   │   │   ├── Entities/               # Game entity
│   │   │   └── Repositories/           # IGameRepository
│   │   ├── Carts/
│   │   │   ├── Entities/               # Cart, CartItem
│   │   │   └── Repositories/           # ICartRepository
│   │   ├── Orders/
│   │   │   ├── Entities/               # Order, OrderItem
│   │   │   ├── Enums/                  # OrderStatus
│   │   │   └── Repositories/           # IOrderRepository
│   │   ├── Promotions/
│   │   │   ├── Entities/               # Promotion, PromotionItem
│   │   │   ├── Enums/                  # PromotionStatus
│   │   │   ├── ValueObjects/           # Discount, PromotionPeriod
│   │   │   └── Repositories/           # IPromotionRepository
│   │   └── UserGamesLibrary/
│   │       ├── Entities/               # UserGameLibrary (M: N User-Game)
│   │       ├── ValueObjects/           # LibraryFilter
│   │       └── Repositories/           # IUserGameLibraryRepository
│   │
│   └── Fiap.CloudGames.Infrastructure/ # Persistence implementations and integrations
│       ├── Persistence/                # EF Core, Migrations, Repositories
│       │   ├── EntityConfigurations/   # EF Core configurations
│       │   ├── Migrations/             # Database migrations
│       │   └── AppDbContext.cs         # DbContext
│       ├── Games/
│       │   ├── Repositories/           # GameRepository
│       │   └── Seeders/                # GameSeeder
│       ├── Carts/
│       │   └── Repositories/           # CartRepository
│       ├── Orders/
│       │   └── Repositories/           # OrderRepository
│       ├── Promotions/
│       │   └── Repositories/           # PromotionRepository
│       ├── UserGamesLibrary/
│       │   └── Repositories/           # UserGameLibraryRepository
│       └── DependencyInjection.cs      # Dependency configuration
│
├── tests/
│   └── Fiap.CloudGames.Tests/         # Unit Tests
│
├── .dockerignore
├── . editorconfig
├── .gitattributes
├── .gitignore
├── Dockerfile
├── cloud-games-fase-2-catalog.sln
├── global.json
└── README.md
```

---

<a id="arquitetura-do-projeto"></a>
## Project Architecture 🏛️

This microservice follows a **layered architecture** (Clean Architecture / Onion Architecture), separating responsibilities and making maintenance and testing easier.

### Main Layers

- **API (Fiap.CloudGames.API)**: REST controllers, HTTP pipeline configuration, Swagger, and JWT authentication
- **Application (Fiap.CloudGames.Application)**: Application services, use cases, DTOs, consumers, and commands
- **Domain (Fiap.CloudGames.Domain)**: Entities, value objects, enums, and interfaces (contracts)
- **Infrastructure (Fiap.CloudGames.Infrastructure)**: Concrete persistence (EF Core) and messaging (RabbitMQ/MassTransit) implementations

### Technologies Used

- **Framework**: .NET 8
- **Database**: SQL Server with Entity Framework Core
- **Messaging**: RabbitMQ with MassTransit
- **Authentication**: JWT (JSON Web Tokens)
- **Logging**: Serilog with a Grafana Loki sink
- **Documentation**: Swagger/OpenAPI
- **Containerization**: Docker (multi-stage build)
- **Orchestration**: Kubernetes

### Dependency Diagram

```mermaid
graph TD
    A[Fiap.CloudGames.API] --> B[Fiap.CloudGames.Application]
    A --> D[Fiap.CloudGames.Infrastructure]
    
    B --> C[Fiap.CloudGames.Domain]
    
    D --> C
    D --> E[SQL Server]
    D --> F[RabbitMQ]
    D --> G[Loki]
    
    B --> H[Payments Commands Queue]
    F --> I[Payments Events Queue]
    I --> B
```

### Main Libraries

- `Microsoft.EntityFrameworkCore.SqlServer` - SQL Server provider for EF Core
- `Microsoft.AspNetCore.Authentication.JwtBearer` - JWT authentication
- `MassTransit.RabbitMQ` - Messaging with RabbitMQ
- `Swashbuckle.AspNetCore` - Swagger documentation generation
- `Serilog.AspNetCore` - Structured logging
- `Serilog.Sinks.Grafana.Loki` - Serilog sink for Loki
- `FluentValidation` - Fluent validation
- `FluentValidation.AspNetCore` - FluentValidation integration with ASP.NET Core

---

<a id="variaveis-de-ambiente"></a>
## Environment Variables 🔐

### Sensitive Settings (Secrets)

These variables must be configured through **User Secrets** (local development) or **Kubernetes Secrets** (production/cluster):

| Variable | Description | Example |
|----------|-----------|---------|
| `ConnectionStrings__DefaultConnection` | SQL Server connection string | `Server=sqlserver-service,1433;Database=CloudGamesCatalog;User Id=sa;Password=***;TrustServerCertificate=True;` |
| `RabbitMq__HostName` | RabbitMQ hostname | `rabbitmq-service` |
| `RabbitMq__UserName` | RabbitMQ username | `guest` |
| `RabbitMq__Password` | RabbitMQ password | `***` |
| `Jwt__Secret` | Secret key for JWT token validation (minimum 32 characters) | `sua-chave-super-secreta-com-pelo-menos-32-caracteres` |

### Non-Sensitive Settings (ConfigMaps)

These variables can be configured through **appsettings.json** (development) or **Kubernetes ConfigMaps** (cluster):

| Variable | Description | Default Value |
|----------|-----------|--------------|
| `ASPNETCORE_ENVIRONMENT` | Runtime environment | `Development` / `Production` |
| `Queues__Catalog__Commands` | Catalog command queue name | `catalog. commands` |
| `Queues__Catalog__Events` | Catalog event queue name | `catalog.events` |
| `Queues__Payments__Commands` | Payments command queue name | `payments.commands` |
| `Queues__Payments__Events` | Payments event queue name | `payments.events` |
| `Loki__Url` | Loki server URL for logging | `http://loki-service:3100` |
| `Jwt__Issuer` | JWT token issuer | `cloud-games` |
| `Jwt__Audience` | JWT token audience | `cloud-games-audience` |
| `Jwt__ExpiryMinutes` | Token expiration time in minutes | `60` |

> ⚠️ **Important**: Never commit files containing real secrets to version control.  Always use the templates available in `k8s/templates/`.

---

<a id="endpoints-da-api"></a>
## API Endpoints 🌐

### Games (Games)

| Method | Endpoint | Description | Authentication |
|--------|----------|-----------|--------------|
| `GET` | `/api/Games` | Lists all games | ❌ No |
| `GET` | `/api/Games/{id}` | Gets a game by ID | ❌ No |
| `POST` | `/api/Games` | Registers a new game | ✅ Administrator |
| `PUT` | `/api/Games/{id}` | Updates an existing game | ✅ Administrator |
| `DELETE` | `/api/Games/{id}` | Deletes a game | ✅ Administrator |

**Body (Create Game):**
```json
{
  "title": "Hades",
  "description": "Um roguelike de ação premiado",
  "price": 84.99,
  "releaseDate": "2020-09-17",
  "developer": "Supergiant Games",
  "publisher": "Supergiant Games",
  "genre": "Action, RPG, Roguelike",
  "platforms": "PC, PS5, Xbox Series X/S"
}
```

### Cart (Carts)

| Method | Endpoint | Description | Authentication |
|--------|----------|-----------|--------------|
| `GET` | `/api/Carts/mine` | Gets the authenticated user’s cart | ✅ Yes |
| `POST` | `/api/Carts/mine/items` | Adds a game to the cart | ✅ Yes |
| `DELETE` | `/api/Carts/mine/items/{gameId}` | Removes a game from the cart | ✅ Yes |
| `DELETE` | `/api/Carts/mine` | Clears all cart items | ✅ Yes |
| `GET` | `/api/Carts` | Lists all carts (auditing) | ✅ Administrator |

**Body (Add to Cart):**
```json
{
  "gameId":  "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

**Optional Headers:**
- `Idempotency-Key`: To ensure idempotency when adding items

### Orders (Orders)

| Method | Endpoint | Description | Authentication |
|--------|----------|-----------|--------------|
| `POST` | `/api/Orders` | Creates an order from the cart | ✅ Yes |
| `GET` | `/api/Orders/mine` | Lists the authenticated user’s orders | ✅ Yes |
| `GET` | `/api/Orders` | Lists all orders (admin) | ✅ Administrator |
| `GET` | `/api/Orders/{id}` | Gets an order by ID (admin or owner) | ✅ Yes |
| `POST` | `/api/Orders/{id}/refund` | Requests an order refund | ✅ Yes (owner or admin) |

**Body (Create Order):**
```json
{
  "cartId": "3fa85f64-5717-4562-b3fc-2c963f66afa6"
}
```

**Body (Request Refund):**
```json
{
  "reason": "Jogo não funcionou corretamente"
}
```

**Query Params (List Orders):**
- `status`: Filter by status (`PendingPayment`, `Paid`, `Cancelled`, `RefundRequested`, `Refunded`)
- `page`: Page number (default:  1)
- `pageSize`: Items per page (default:  20)
- `startDate`: Start date (admin)
- `endDate`: End date (admin)

### Promotions (Promotions)

| Method | Endpoint | Description | Authentication |
|--------|----------|-----------|--------------|
| `GET` | `/api/Promotions` | Lists all promotions | ✅ Administrator |
| `GET` | `/api/Promotions/{id}` | Gets a promotion by ID | ✅ Administrator |
| `POST` | `/api/Promotions` | Creates a new promotion | ✅ Administrator |
| `PUT` | `/api/Promotions/{id}` | Updates a promotion | ✅ Administrator |
| `DELETE` | `/api/Promotions/{id}` | Deletes a promotion | ✅ Administrator |

**Body (Create Promotion):**
```json
{
  "name": "Black Friday 2026",
  "startDate": "2026-11-25",
  "endDate": "2026-11-30",
  "discount": 50.0,
  "elligibleGames": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ]
}
```

### Library (Library)

| Method | Endpoint | Description | Authentication |
|--------|----------|-----------|--------------|
| `GET` | `/api/Library/my-games` | Gets the authenticated user’s library | ✅ Yes |
| `POST` | `/api/Library/buy/{gameId}` | Simulates a direct game purchase | ✅ Yes |
| `DELETE` | `/api/Library/remove/{gameId}` | Removes a game from the library | ✅ Yes |

**Query Params (Library):**
- `search`: Search by title, developer, or publisher
- `genre`: Filter by genre
- `developer`: Filter by developer
- `publisher`: Filter by publisher
- `startDate`: Release start date
- `endDate`: Release end date
- `sortBy`: Sort by (`title`, `genre`, `developer`, `publisher`, `purchaseDate`)
- `desc`: Descending order (default: `false`)
- `page`: Page number (default: 1)
- `pageSize`: Items per page (default:  20)

### Health Checks

| Method | Endpoint | Description |
|--------|----------|-----------|
| `GET` | `/health/live` | Checks whether the service is alive (liveness probe) |
| `GET` | `/health/ready` | Checks whether the service is ready (readiness probe) |

---

## Related Repositories 🔗

- **[Orchestration](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-orchestration)**: Docker Compose and Kubernetes for all infrastructure
- **[Users](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-users)**: Authentication and authorization microservice
- **[Payments](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-payments)**: Payment processing microservice
- **[Notifications](https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-2-notifications)**: Notification delivery microservice