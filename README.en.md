# FIAP Cloud Games - Payments Microservice (Phase 3)

Microservice responsible for the payment lifecycle on the FIAP Cloud Games platform: transaction creation, gateway callback processing, refunds, and publishing events to the platform’s other services.

## Table of Contents

- [AWS Architecture (Phase 3)](#aws-architecture-phase-3)
- [Architecture Diagram](#architecture-diagram)
- [Asynchronous Flow](#asynchronous-flow)
- [Microservice Responsibilities](#microservice-responsibilities)
- [Integration Flows](#integration-flows)
- [How to Run the Project](#how-to-run-the-project)
- [Folder Structure](#folder-structure)
- [Project Architecture (Clean Architecture)](#project-architecture-clean-architecture)
- [Technologies Used](#technologies-used)
- [Environment Variables](#environment-variables)
- [Related Repositories](#related-repositories)

---

## AWS Architecture (Phase 3)

The Phase 3 delivery runs entirely on AWS, with deployment of containerized services, asynchronous messaging, and event-driven processing.

AWS services used:

- Amazon ECR for image versioning and storage
- Amazon ECS with Fargate for running the microservice
- Amazon SQS for queues and asynchronous message exchange
- AWS Lambda for event-driven notification processing
- Amazon CloudWatch for logs, metrics, and operational observability
- Terraform (through the orchestration repository) for infrastructure provisioning

---

## Architecture Diagram

```mermaid
flowchart LR
    Client[API Gateway / Domain Services] --> ECS[Payments Service on ECS Fargate]
    ECS --> SQL[(SQL Server)]
    ECS --> SQS_CMD[SQS - payments.commands]
    ECS --> SQS_EVT[SQS - catalog.events / notifications.events]
    SQS_EVT --> LAMBDA[AWS Lambda - Notifications Processor]
    ECS --> CW[Amazon CloudWatch Logs]
    LAMBDA --> CW
```

---

## Asynchronous Flow

```mermaid
sequenceDiagram
    participant Catalog as Catalog Service
    participant SQSCommands as SQS payments.commands
    participant Payments as Payments Service
    participant SQSEvents as SQS catalog.events / notifications.events
    participant Lambda as AWS Lambda Notifications

    Catalog->>SQSCommands: Publish Event (InitiatePaymentCommand)
    Payments->>SQSCommands: Consume Message
    Payments->>Payments: Process Event (create transaction + payment link)
    Payments->>SQSEvents: Publish Event (PaymentLinkGeneratedEvent)
    Lambda->>SQSEvents: Consume Message
    Lambda->>Lambda: Process Event (notification workflow)
```

---

## Microservice Responsibilities

- Generate payment links from received commands
- Process gateway callbacks at the webhook endpoint
- Update transaction statuses (Succeeded, Failed, Cancelled, Refunded)
- Process refund requests
- Publish domain events to the Catalog and Notifications services
- Expose an HTTP endpoint for simulating and validating payment callbacks

---

## Integration Flows

### 1. Payment Initiation

```mermaid
sequenceDiagram
    participant Catalog as Catalog Service
    participant SQSCommands as SQS payments.commands
    participant Payments as Payments Service
    participant SQSEvents as SQS catalog.events / notifications.events

    Catalog->>SQSCommands: Publish Event (InitiatePaymentCommand)
    Payments->>SQSCommands: Consume Message
    Payments->>Payments: Process Event (create payment + link)
    Payments->>SQSEvents: Publish Event (PaymentLinkGeneratedEvent)
```

Input:

- Queue: payments.commands
- Message: InitiatePaymentCommand
- Fields: OrderId, Amount, UserId, UserEmail

Output:

- Queue: catalog.events and notifications.events
- Event: PaymentLinkGeneratedEvent
- Fields: OrderId, UserEmail, PaymentTransactionId, PaymentLinkUrl

### 2. Payment Processing (Webhook)

```mermaid
sequenceDiagram
    participant User as User
    participant Gateway as Payment Gateway
    participant Payments as Payments Service
    participant SQSEvents as SQS catalog.events / notifications.events

    User->>Gateway: Opens payment link
    Gateway->>Payments: POST /api/webhooks/gateway-notification
    Payments->>Payments: Process Event (update payment status)
    alt Payment approved
        Payments->>SQSEvents: Publish Event (PaymentSucceededEvent)
    else Payment declined/cancelled
        Payments->>SQSEvents: Publish Event (PaymentFailedEvent)
    end
```

Endpoint:

- URL: POST /api/webhooks/gateway-notification
- Header: X-WEBHOOK-API-KEY
- Payload: PaymentGatewayCallbackDto

### 3. Payment Refund

```mermaid
sequenceDiagram
    participant Catalog as Catalog Service
    participant SQSCommands as SQS payments.commands
    participant Payments as Payments Service
    participant SQSEvents as SQS catalog.events / notifications.events

    Catalog->>SQSCommands: Publish Event (RefundPaymentCommand)
    Payments->>SQSCommands: Consume Message
    Payments->>Payments: Process Event (validate and refund)
    alt Refund completed
        Payments->>SQSEvents: Publish Event (PaymentRefundedEvent)
    else Refund error
        Payments->>SQSEvents: Publish Event (PaymentFailedEvent)
    end
```

Input:

- Queue: payments.commands
- Message: RefundPaymentCommand
- Fields: OrderId, UserId, Reason

Output:

- Queue: catalog.events and notifications.events
- Events: PaymentRefundedEvent, PaymentFailedEvent

---

## How to Run the Project

### Prerequisites

- Git
- .NET SDK 8+
- SQL Server accessible to the application
- dotnet-ef (restored through the tool manifest)

### Local execution with .NET

1. Clone the repository

   ```bash
   git clone https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-payments.git
   cd cloud-games-fase-3-payments
   ```

2. Restore tools and dependencies

   ```bash
   dotnet tool restore
   dotnet restore ./cloud-games-fase-3-payments.sln
   ```

3. Configure local secrets

   ```bash
   cd src/Fiap.CloudGames.Worker
   dotnet user-secrets init
   dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost,1433;Database=CloudGamesPayments;User Id=sa;Password=SuaSenha;TrustServerCertificate=True;"
   dotnet user-secrets set "PaymentSettings:WebhookApiKey" "your-local-api-key-for-testing"
   ```

4. Apply migrations

   ```bash
   cd ../../
   dotnet ef database update --project src/Fiap.CloudGames.Infrastructure --startup-project src/Fiap.CloudGames.Worker --context AppDbContext
   ```

5. Run the service

   ```bash
   dotnet run --project src/Fiap.CloudGames.Worker
   ```

6. Validate endpoints

- Swagger UI: http://localhost:5000/swagger
- OpenAPI JSON: http://localhost:5000/swagger/v1/swagger.json
- Health check live: http://localhost:5000/health/live
- Health check ready: http://localhost:5000/health/ready

### AWS deployment and infrastructure

AWS provisioning, pipelines, and runtime infrastructure are centralized in the orchestration repository:

- https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-orchestration-aws

---

## Folder Structure

```text
.
├── .config/
├── src/
│   ├── Fiap.CloudGames.Worker/
│   ├── Fiap.CloudGames.Application/
│   │   └── Payments/
│   ├── Fiap.CloudGames.Domain/
│   │   └── Payments/
│   ├── Fiap.CloudGames.Infrastructure/
│   │   ├── Payments/
│   │   └── Persistence/
│   └── Fiap.CloudGames.Payments.Lambda/
├── tests/
│   └── Fiap.CloudGames.Tests/
├── Dockerfile
├── cloud-games-fase-3-payments.sln
└── README.md
```

---

## Project Architecture (Clean Architecture)

The microservice adopts Clean Architecture to isolate responsibilities and safely evolve business rules.

Layers:

- Worker: HTTP exposure, application composition, and bootstrap
- Application: use cases, handlers, events, and application contracts
- Domain: entities, enums, and domain contracts
- Infrastructure: persistence, external integrations, and technical implementations
- Lambda: event publishing/processing for notifications in the AWS architecture

---

## Technologies Used

- .NET 8 / ASP.NET Core
- Entity Framework Core (SQL Server)
- AWS SDK for .NET (SQS)
- AWS Lambda (.NET)
- Amazon ECS Fargate
- Amazon ECR
- Amazon SQS
- Amazon CloudWatch
- Terraform (orchestration repository)
- Swagger / OpenAPI
- Serilog

---

## Environment Variables

### Application runtime

| Variable | Description | Example |
|---|---|---|
| ASPNETCORE_ENVIRONMENT | Runtime environment | Development |
| ConnectionStrings__DefaultConnection | Database connection string | Server=localhost,1433;Database=CloudGamesPayments;User Id=sa;Password=***;TrustServerCertificate=True; |
| PaymentSettings__WebhookApiKey | API key for webhook authentication | your-local-api-key-for-testing |
| Queues__Payments__Commands | Payments command queue name | payments.commands |
| Queues__Payments__Events | Payments event queue name | payments.events |
| Queues__Catalog__Events | Catalog event queue name | catalog.events |
| Queues__Notifications__Events | Notification event queue name | notifications.events |

### Lambda runtime

| Variable | Description | Example |
|---|---|---|
| PAYMENTS_NOTIFICATIONS_QUEUE_URL | Notifications SQS queue URL | https://sqs.us-east-1.amazonaws.com/123456789012/payments-notifications |
| CORRELATION_ID | Correlation ID for event traceability | 9f1d0c4a-7f2e-4f86-9f17-7bb6f9f1e2ac |

---

## Related Repositories

- AWS Orchestration: https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-orchestration-aws
- Users: https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-users
- Catalog: https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-catalog
- Notifications: https://github.com/FIAP-10NETT-Grupo-30/cloud-games-fase-3-notifications
