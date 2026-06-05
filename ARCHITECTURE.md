# Architecture

## Project Goal

Build a learning project that processes supplier delivery notes ("remitos") using an LLM.

The system must:

1. Receive a delivery note (image or PDF).
2. Extract structured information using AI.
3. Update inventory stock.
4. Publish inventory events through Kafka.
5. Generate notifications.
6. Collect AI metrics and observability data.

This project prioritizes simplicity and learning over production-grade architecture.

---

# High Level Architecture

```text
                    +------------------+
                    |      Actor       |
                    +--------+---------+
                             |
                             v

                +--------------------------+
                | Document Processing MS   |
                +--------------------------+
                   |       |          |
                   |       |          |
                   |       |          |
                   |       |          v
                   |       |    +------------+
                   |       |    | PostgreSQL |
                   |       |    |  Stock DB  |
                   |       |    +------------+
                   |       |
                   |       v
                   |  +-------------+
                   |  | AI Service  |
                   |  +-------------+
                   |         |
                   |         v
                   |      +------+
                   |      | LLM  |
                   |      +------+
                   |
                   v

            +----------------+
            | Kafka Topics   |
            +----------------+
                     |
                     v

          +----------------------+
          | Notification Service |
          +----------------------+


AI Service
     |
     v

+------------------+
| LLM Metrics DB   |
+------------------+
```

---

# Services

## 1. Document Processing Service

This is the main business service.

Responsibilities:

- Receive uploaded delivery notes.
- Manage the complete business workflow.
- Call AI Service.
- Interpret AI results.
- Perform product reconciliation.
- Update stock database.
- Publish Kafka events.
- Return final result to the user.

This service owns the business logic.

This service owns the Stock Database.

This service acts as the system orchestrator.

---

## 2. AI Service

This service is responsible only for AI-related functionality.

Responsibilities:

- Load prompts from files.
- Build prompts.
- Call the LLM.
- Parse model responses.
- Store AI metrics.
- Measure latency and token usage.

The AI Service must not contain business rules.

The AI Service must not update inventory.

The AI Service must not publish Kafka events.

---

## 3. Notification Service

This service consumes Kafka events.

Responsibilities:

- Consume inventory events.
- Generate notifications.
- Log notification activity.

No business logic should exist here.

---

# Databases

## Stock DB

Owned by:

```text
Document Processing Service
```

Contains:

- Products
- Inventory
- Stock movements

---

## LLM Metrics DB

Owned by:

```text
AI Service
```

Contains:

- Prompt
- Response
- Model
- Latency
- Input tokens
- Output tokens
- Timestamp

---

# Prompt Management

Prompts must be stored as files.

Example:

```text
prompts/
├── document-extraction.txt
├── semantic-matching.txt
└── confidence-evaluation.txt
```

Prompts must never be hardcoded in Java/Kotlin code.

AI Service is responsible for loading prompt files.

---

# Main Workflow

## Step 1

User uploads a delivery note.

```text
Actor
  |
  v
Document Processing Service
```

---

## Step 2

Document Processing Service sends the document to AI Service.

```text
Document Processing Service
  |
  v
AI Service
```

---

## Step 3

AI Service builds the extraction prompt and calls the LLM.

```text
AI Service
  |
  v
LLM
```

Expected result:

```json
{
  "supplier": "Supplier A",
  "items": [
    {
      "description": "Hex Bolt 5mm",
      "quantity": 100
    }
  ]
}
```

---

## Step 4

Document Processing Service receives structured data.

The service performs:

- Product reconciliation
- Confidence validation
- Inventory update

---

## Step 5

Inventory is updated in PostgreSQL.

```text
Document Processing Service
  |
  v
Stock DB
```

---

## Step 6

An inventory event is published.

```text
Document Processing Service
  |
  v
Kafka
```

Example:

```json
{
  "eventType": "StockUpdated",
  "productId": 1,
  "quantity": 100
}
```

---

## Step 7

Notification Service consumes the event.

```text
Kafka
  |
  v
Notification Service
```

---

# Observability

Every service must use OpenTelemetry.

Required tracing flow:

```text
Actor
  |
  v
Document Processing Service
  |
  v
AI Service
  |
  v
LLM

Document Processing Service
  |
  v
Kafka
  |
  v
Notification Service
```

Metrics should be visualized in Grafana.

---

# Technology Stack

## Backend

- Kotlin 2.x
- Spring Boot 3.x
- Gradle Kotlin DSL

## Database

- PostgreSQL

## Messaging

- Apache Kafka

## AI

- Spring AI
- OpenAI or Ollama

## Observability

- OpenTelemetry
- Grafana
- Tempo
- Prometheus

## Infrastructure

- Docker
- Kubernetes (Kind)

---

# Architectural Constraints

1. Keep the architecture simple.
2. Do not create additional microservices.
3. Keep all business logic inside Document Processing Service.
4. AI Service must remain AI-focused only.
5. Notification Service must remain event-consumer only.
6. Favor learning and simplicity over scalability.
