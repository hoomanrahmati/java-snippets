[back](./README.md)

Absolutely. For your case, I would build **Flowable as a dedicated Saga Orchestrator service**, not as a library hidden inside the Order Service.

Flowable is a Java BPMN engine that can be embedded in Spring Boot, and its Event Registry has built-in support for Kafka, including correlation of incoming Kafka events to a specific process instance. ([Flowable][1])

The architecture I recommend is:

```text
                         ┌──────────────────────┐
                         │      API Gateway     │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │    Order Service     │
                         │                      │
                         │ Order DB              │
                         │ Outbox                │
                         └──────────┬───────────┘
                                    │
                              OrderCreated
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │        Kafka         │
                         └──────────┬───────────┘
                                    │
                                    ▼
                 ┌─────────────────────────────────────┐
                 │       Order Orchestrator            │
                 │                                     │
                 │ Spring Boot + Flowable              │
                 │                                     │
                 │     Order Saga BPMN                  │
                 │                                     │
                 │     Flowable DB                      │
                 └──────────────┬──────────────────────┘
                                │
                ┌───────────────┼──────────────────┐
                │               │                  │
                ▼               ▼                  ▼
          Payment Command  Inventory Command  Shipping Command
                │               │                  │
                ▼               ▼                  ▼
          ┌──────────┐    ┌───────────┐     ┌───────────┐
          │ Payment  │    │ Inventory │     │ Shipping  │
          │ Service  │    │ Service   │     │ Service   │
          └────┬─────┘    └─────┬─────┘     └─────┬─────┘
               │                │                 │
               ▼                ▼                 ▼
          Payment DB       Inventory DB       Shipping DB
               │                │                 │
               └─────── Outbox ─┴─────── Outbox ─┘
                                │
                                ▼
                              Kafka
                                │
                                ▼
                         Flowable Event
                         Correlation
```

This gives us a clean separation:

```text
Flowable = "What should happen next?"

Kafka    = "How do services communicate?"

Outbox   = "How do I reliably publish my events?"

Services = "How do I perform the actual business operation?"
```

---

# 1. The services

I would have these five applications:

```text
ecommerce/
│
├── order-service/
│
├── payment-service/
│
├── inventory-service/
│
├── shipping-service/
│
└── order-orchestrator/
```

The last one is the interesting part:

```text
order-orchestrator/
│
├── src/main/java/
│   └── com/example/orchestrator/
│       ├── workflow/
│       ├── event/
│       ├── kafka/
│       ├── configuration/
│       └── ...
│
└── src/main/resources/
    └── processes/
        └── order-saga.bpmn20.xml
```

The orchestrator owns **no business database for orders, payments, inventory, etc.**

It owns:

```text
Flowable DB
```

which contains things such as:

```text
process instance
execution
variables
subscriptions
jobs
history
tasks
```

Flowable is designed to persist process instances and their state in a database, and can be embedded directly into a Spring Boot application. ([Flowable][2])

---

# 2. The most important distinction: commands vs events

I would make this distinction very explicit.

### Commands

A command says:

> "Please do this."

For example:

```text
ReserveInventoryCommand
AuthorizePaymentCommand
CreateShipmentCommand
RefundPaymentCommand
ReleaseInventoryCommand
CancelOrderCommand
```

Commands are directed toward **one service**.

---

### Events

An event says:

> "This already happened."

For example:

```text
OrderCreated
InventoryReserved
InventoryReservationFailed
PaymentAuthorized
PaymentFailed
PaymentRefunded
ShipmentCreated
ShipmentFailed
```

Events are facts.

So:

```text
Flowable
   │
   │ AuthorizePaymentCommand
   ▼
Kafka
   │
   ▼
Payment Service
```

Then:

```text
Payment Service
   │
   │ PaymentAuthorized
   ▼
Kafka
   │
   ▼
Flowable
```

That's a very clean Saga model.

---

# 3. Order creation

The first important operation is:

```text
POST /orders
```

Order Service receives:

```json
{
  "customerId": "C100",
  "items": [
    {
      "productId": "P100",
      "quantity": 2
    }
  ]
}
```

Order Service performs one local transaction:

```text
BEGIN TRANSACTION

INSERT INTO orders
INSERT INTO order_items

INSERT INTO outbox_event
    type = ORDER_CREATED
    aggregate_id = orderId

COMMIT
```

Notice:

**Order Service does NOT call Flowable inside this transaction.**

That's intentional.

---

# 4. Outbox

The Order Service has:

```text
orders
order_items
outbox_events
```

For example:

```text
outbox_events

id
aggregate_id
event_type
payload
created_at
published_at
```

The transaction is:

```text
┌───────────────────────────────┐
│ Order DB transaction          │
│                               │
│ INSERT Order                  │
│ INSERT OrderItem              │
│ INSERT OrderCreated Outbox    │
│                               │
└───────────────────────────────┘
```

Then an Outbox Publisher publishes:

```text
OrderCreated
       │
       ▼
Kafka topic:
orders.events
```

This means we don't have:

```text
DB commit succeeded
Kafka publish failed
```

with no way to recover.

---

# 5. Starting the Flowable process

The orchestrator consumes:

```text
OrderCreated
```

and starts:

```text
OrderSaga
```

with variables such as:

```text
orderId
customerId
totalAmount
currency
```

Conceptually:

```java
runtimeService.startProcessInstanceByKey(
    "order-saga",
    orderId,
    variables
);
```

Now Flowable has:

```text
Process Instance
----------------
processDefinition = order-saga
businessKey       = orderId
orderId           = ORD-100
```

The `businessKey` is extremely useful.

It lets you correlate everything back to:

```text
ORD-100
```

---

# 6. The BPMN process

I would start with this BPMN process:

```text
                         ┌───────────────┐
                         │ Order Created │
                         └───────┬───────┘
                                 │
                                 ▼
                       ┌───────────────────┐
                       │ Reserve Inventory │
                       └─────────┬─────────┘
                                 │
                                 ▼
                      ┌─────────────────────┐
                      │ Request Payment      │
                      └──────────┬──────────┘
                                 │
                                 ▼
                       ╔═══════════════════╗
                       ║  WAIT PAYMENT     ║
                       ║                   ║
                       ║ PaymentAuthorized ║
                       ║ PaymentFailed     ║
                       ╚═════════╤═════════╝
                                 │
                        ┌────────┴─────────┐
                        │                  │
                      success            failure
                        │                  │
                        ▼                  ▼
               ┌────────────────┐   ┌──────────────┐
               │ Create Shipment│   │ Compensate   │
               └───────┬────────┘   └──────┬───────┘
                       │                    │
                       ▼                    ▼
                  Order Done          Release Stock
                                            │
                                            ▼
                                      Cancel Order
```

But I would actually make the compensation paths more explicit.

---

# 7. A more complete Saga

Here's the version I'd eventually implement:

```text
                         START
                           │
                           ▼
                  ┌─────────────────┐
                  │ Reserve Inventory│
                  └────────┬────────┘
                           │
                    InventoryReserved
                           │
                           ▼
                  ┌─────────────────┐
                  │ Request Payment │
                  └────────┬────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │ WAIT PAYMENT │
                    └──────┬──────┘
                           │
                ┌──────────┴───────────┐
                │                      │
       PaymentAuthorized          PaymentFailed
                │                      │
                ▼                      ▼
       ┌────────────────┐       ReleaseInventory
       │ Create Shipment│              │
       └───────┬────────┘              ▼
               │                 CancelOrder
        ┌──────┴──────┐
        │             │
    ShipmentCreated ShipmentFailed
        │             │
        ▼             ▼
      DONE       RefundPayment
                       │
                       ▼
                ReleaseInventory
                       │
                       ▼
                  CancelOrder
```

That's a classic orchestration-based Saga.

---

# 8. What happens during "Reserve Inventory"?

Flowable reaches:

```text
Reserve Inventory
```

Instead of directly modifying inventory, the orchestrator sends:

```text
ReserveInventoryCommand
```

to Kafka.

For example:

```json
{
  "eventId": "e-123",
  "eventType": "ReserveInventoryCommand",
  "sagaId": "ORD-100",
  "orderId": "ORD-100",
  "items": [
    {
      "productId": "P100",
      "quantity": 2
    }
  ]
}
```

Kafka:

```text
inventory.commands
```

Inventory Service consumes it.

---

# 9. Inventory Service

Inventory Service has:

```text
inventory
inventory_reservations
outbox_events
```

It performs:

```text
BEGIN

reserve inventory

INSERT InventoryReserved
    INTO outbox

COMMIT
```

Then:

```text
Outbox
   │
   ▼
Kafka
   │
   ▼
inventory.events
```

Event:

```json
{
  "eventType": "InventoryReserved",
  "orderId": "ORD-100",
  "reservationId": "RES-500"
}
```

---

# 10. Flowable waits for the event

This is one of the most interesting parts of the architecture.

The BPMN process reaches:

```text
Receive InventoryReserved
```

and **stops there**.

It isn't polling the database.

It isn't sleeping.

It isn't holding a Java thread.

It is simply a process instance waiting for an event.

Flowable's Event Registry supports receiving Kafka events and correlating them to a particular process instance using correlation parameters. ([Flowable][3])

Conceptually:

```text
Flowable

OrderSaga ORD-100
       │
       │ WAITING
       │
       ▼
InventoryReserved
       │
       │ Kafka
       ▼
Flowable Event Registry
       │
       │ correlation:
       │ orderId = ORD-100
       ▼
OrderSaga ORD-100
       │
       ▼
Continue
```

This is exactly what you want.

---

# 11. Then payment

Once inventory has been reserved:

```text
InventoryReserved
       │
       ▼
Flowable
       │
       ▼
AuthorizePaymentCommand
       │
       ▼
Kafka
       │
       ▼
Payment Service
```

Payment Service processes it.

```text
BEGIN

authorize payment

INSERT PaymentAuthorized
INTO outbox

COMMIT
```

Then:

```text
PaymentAuthorized
       │
       ▼
Kafka
       │
       ▼
Flowable
```

Flowable correlates:

```text
orderId = ORD-100
```

and continues.

---

# 12. Waiting for payment

Now let's make your original requirement more interesting.

Suppose the payment isn't immediate.

```text
AuthorizePayment
       │
       ▼
PaymentPending
       │
       ▼
       WAIT
```

The BPMN process can have:

```text
         PaymentRequested
                │
                ▼
       ┌───────────────────┐
       │ Event-based wait  │
       │                   │
       │ PaymentAuthorized │
       │ PaymentFailed     │
       │ Timeout           │
       └───────────────────┘
```

So there are three possible outcomes:

```text
                   WAIT
                     │
          ┌──────────┼───────────┐
          │          │           │
          ▼          ▼           ▼
      Authorized    Failed     Timeout
          │          │           │
          ▼          ▼           ▼
       Shipment   Compensate   Cancel
```

For example:

```text
PaymentRequested
       │
       │
       │  15 minutes
       │
       ▼
PaymentAuthorized
       │
       ▼
CreateShipment
```

But:

```text
PaymentRequested
       │
       │
       │  15 minutes
       │
       ▼
      TIMEOUT
       │
       ▼
ReleaseInventory
       │
       ▼
CancelOrder
```

That's where a workflow engine is much more convenient than trying to construct this state machine manually with Kafka consumers.

---

# 13. Payment failure

Suppose:

```text
InventoryReserved
       ↓
PaymentRequested
       ↓
PaymentFailed
```

Flowable receives:

```text
PaymentFailed
```

and executes:

```text
ReleaseInventoryCommand
```

Kafka:

```text
inventory.commands
```

Inventory Service:

```text
release reservation

→ InventoryReleased
```

Then:

```text
InventoryReleased
       ↓
Flowable
       ↓
CancelOrderCommand
```

Order Service:

```text
PENDING
   ↓
CANCELLED
```

And the Saga finishes.

---

# 14. Shipping failure is more interesting

Imagine:

```text
InventoryReserved       ✓
PaymentAuthorized       ✓
ShipmentCreated         ✗
```

Now we need compensation.

The Saga might do:

```text
ShipmentFailed
       │
       ▼
RefundPayment
       │
       ▼
PaymentRefunded
       │
       ▼
ReleaseInventory
       │
       ▼
InventoryReleased
       │
       ▼
CancelOrder
```

Notice the **reverse order**.

Forward:

```text
Inventory
   ↓
Payment
   ↓
Shipping
```

Compensation:

```text
Shipping failure
   ↓
Refund Payment
   ↓
Release Inventory
```

This is the essence of the Saga pattern.

---

# 15. Should we use BPMN compensation events?

Flowable/BPMN has actual compensation mechanisms, so you _can_ model compensation handlers.

For example:

```text
┌───────────────────────────────┐
│ Reserve Inventory             │
│                               │
│ Compensation: Release Stock   │
└───────────────────────────────┘
```

That's conceptually elegant.

However, for a distributed microservice Saga, I recommend initially modeling compensation as **explicit command paths**:

```text
ShipmentFailed
     ↓
RefundPaymentCommand
     ↓
PaymentRefunded
     ↓
ReleaseInventoryCommand
     ↓
InventoryReleased
```

Why?

Because it makes the distributed nature obvious.

You're learning:

```text
BPMN
+
Saga
+
Kafka
+
Microservices
```

rather than hiding too much behind BPMN's compensation semantics.

Later, experiment with BPMN compensation events and compare the two approaches.

---

# 16. The complete event/command topology

I'd use separate Kafka topics.

### Order

```text
orders.events
```

Events:

```text
OrderCreated
OrderCancelled
OrderCompleted
```

### Inventory

```text
inventory.commands
inventory.events
```

Commands:

```text
ReserveInventory
ReleaseInventory
```

Events:

```text
InventoryReserved
InventoryReservationFailed
InventoryReleased
```

### Payment

```text
payment.commands
payment.events
```

Commands:

```text
AuthorizePayment
RefundPayment
```

Events:

```text
PaymentAuthorized
PaymentFailed
PaymentRefunded
```

### Shipping

```text
shipping.commands
shipping.events
```

Commands:

```text
CreateShipment
CancelShipment
```

Events:

```text
ShipmentCreated
ShipmentFailed
ShipmentCancelled
```

---

# 17. Correlation is extremely important

Every message should carry something like:

```json
{
  "messageId": "msg-123",
  "eventType": "PaymentAuthorized",

  "sagaId": "ORD-100",
  "orderId": "ORD-100",

  "timestamp": "2026-10-01T20:00:00Z",

  "payload": {
    "paymentId": "PAY-500",
    "amount": 100
  }
}
```

I'd strongly recommend:

```text
sagaId
orderId
```

even if they initially contain the same value.

Later you may have:

```text
orderId = ORD-100

sagaId = SAGA-abc-123
```

That makes the architecture much easier to evolve.

---

# 18. The Flowable process state

Flowable might have variables:

```text
orderId
sagaId
customerId

inventoryReservationId

paymentId
paymentStatus

shipmentId
shipmentStatus

compensationRequired
```

But **don't put entire business objects into Flowable variables**.

For example, don't do:

```text
order = {
    500 fields...
}
```

Instead:

```text
orderId = ORD-100
```

and let Order Service remain the source of truth for the Order.

Flowable should primarily know:

> Where am I in the business process?

not:

> What is the complete state of every microservice?

---

# 19. What belongs in Flowable?

Good:

```text
OrderSaga state

WAIT for PaymentAuthorized

IF PaymentFailed

IF Payment timeout

Send RefundPayment

Wait for PaymentRefunded

Send ReleaseInventory
```

Bad:

```text
Payment database state

Inventory database state

Customer profile

Product catalog

Complete order object
```

The microservices remain owners of their own data.

---

# 20. The Outbox pattern in every service

I'd use the same pattern everywhere.

For example:

```text
Payment Service

┌───────────────────────────────┐
│ Payment DB                    │
│                               │
│ payments                      │
│ payment_transactions          │
│ outbox_events                 │
└───────────────┬───────────────┘
                │
                ▼
         Outbox Publisher
                │
                ▼
              Kafka
```

So:

```text
Payment DB transaction
       │
       ├── update payment
       │
       └── insert PaymentAuthorized
                    into outbox
```

Then Kafka is eventually updated.

This gives you:

```text
Business state + event
```

in the same local DB transaction.

---

# 21. What about commands from Flowable?

There is an interesting subtlety here.

You might wonder:

> "If Flowable sends `AuthorizePaymentCommand` directly to Kafka, where is the Outbox?"

The Outbox belongs to the **business service that owns the transaction**.

For example:

```text
Flowable
    │
    │ AuthorizePaymentCommand
    ▼
Kafka
    │
    ▼
Payment Service
    │
    ├── update payment
    │
    └── Outbox: PaymentAuthorized
```

The command itself isn't the business event.

The important transaction is:

```text
Payment operation
+
PaymentAuthorized event
```

which belongs to Payment Service.

---

# 22. Flowable Event Registry + Kafka

This is where Flowable becomes particularly interesting.

Flowable's Event Registry supports Kafka as an inbound/outbound channel, and event definitions can contain correlation parameters. ([Flowable][3])

So your architecture can eventually look like:

```text
                     Kafka
                       │
          ┌────────────┴────────────┐
          │                         │
          ▼                         ▼
     Flowable                    Services
 Event Registry                    │
          │                         │
          ▼                         ▼
   BPMN Process                  Outbox
```

For incoming events:

```text
Kafka
  │
  ▼
Flowable Event Registry
  │
  │ correlation:
  │ orderId = ORD-100
  ▼
Process Instance ORD-100
```

The Event Registry specifically supports consuming an event from Kafka and triggering a boundary/event subscription for a matching process instance. ([Flowable][3])

That's almost tailor-made for the "wait for payment" requirement.

---

# 23. One thing I would NOT do

I wouldn't make this:

```text
Order Service
      │
      ▼
Flowable
      │
      ▼
Payment Service
      │
      ▼
Flowable
      │
      ▼
Inventory Service
      │
      ▼
Flowable
```

using synchronous REST calls everywhere.

You could:

```text
Flowable
   │
   │ REST
   ▼
Payment
```

and it would work.

But then your architecture becomes:

```text
Flowable
   │
   │ synchronous HTTP
   ▼
Payment
```

and you lose a lot of the interesting asynchronous Saga behavior you're trying to learn.

I'd rather teach the architecture using:

```text
Flowable
    │
    │ command
    ▼
  Kafka
    │
    ▼
Service
    │
    │ event
    ▼
  Kafka
    │
    ▼
Flowable
```

---

# 24. Complete happy path

Let's follow an order:

```text
POST /orders
      │
      ▼
Order Service
      │
      ├── INSERT order
      └── INSERT OrderCreated → Outbox
                         │
                         ▼
                       Kafka
                         │
                         ▼
                    Flowable
                         │
                         ▼
              ReserveInventoryCommand
                         │
                         ▼
                       Kafka
                         │
                         ▼
                  Inventory Service
                         │
                    DB + Outbox
                         │
                         ▼
                 InventoryReserved
                         │
                         ▼
                       Kafka
                         │
                         ▼
                    Flowable
                         │
                         ▼
              AuthorizePaymentCommand
                         │
                         ▼
                       Kafka
                         │
                         ▼
                   Payment Service
                         │
                    DB + Outbox
                         │
                         ▼
                 PaymentAuthorized
                         │
                         ▼
                       Kafka
                         │
                         ▼
                    Flowable
                         │
                         ▼
                CreateShipmentCommand
                         │
                         ▼
                       Kafka
                         │
                         ▼
                  Shipping Service
                         │
                    DB + Outbox
                         │
                         ▼
                  ShipmentCreated
                         │
                         ▼
                       Kafka
                         │
                         ▼
                    Flowable
                         │
                         ▼
                  OrderCompleted
                         │
                         ▼
                       Kafka
                         │
                         ▼
                   Order Service
                         │
                         ▼
                     COMPLETED
```

That's a full asynchronous Saga.

---

# 25. Failure path

Now imagine Payment fails:

```text
OrderCreated
     │
     ▼
ReserveInventory
     │
     ▼
InventoryReserved
     │
     ▼
AuthorizePayment
     │
     ▼
PaymentFailed
     │
     ▼
Flowable
     │
     ▼
ReleaseInventory
     │
     ▼
InventoryReleased
     │
     ▼
CancelOrder
     │
     ▼
OrderCancelled
```

And shipping failure:

```text
Order
 │
 ▼
Inventory ✓
 │
 ▼
Payment ✓
 │
 ▼
Shipping ✗
 │
 ▼
Refund Payment
 │
 ▼
PaymentRefunded
 │
 ▼
Release Inventory
 │
 ▼
InventoryReleased
 │
 ▼
Cancel Order
```

---

# 26. Timeout path

Now your original "waiting for payment" scenario:

```text
AuthorizePayment
       │
       ▼
PaymentPending
       │
       ▼
┌──────────────────────┐
│                      │
│       WAIT           │
│                      │
│ PaymentAuthorized    │
│ PaymentFailed        │
│ Timeout              │
│                      │
└──────────┬───────────┘
           │
           │ 30 minutes
           ▼
        TIMEOUT
           │
           ▼
   ReleaseInventory
           │
           ▼
      CancelOrder
```

This is exactly the kind of long-running state that a workflow engine is designed to represent.

---

# 27. Idempotency is still required

This architecture does **not** magically eliminate duplicate messages.

For example:

```text
AuthorizePaymentCommand
```

could potentially be delivered twice.

Therefore Payment Service needs:

```text
processed_messages
```

or an equivalent idempotency mechanism.

For example:

```text
message_id
----------------
cmd-123
cmd-456
```

Then:

```text
if message already processed:
    return
```

Same for:

```text
ReserveInventory
RefundPayment
ReleaseInventory
CreateShipment
```

This is extremely important in a real Saga.

---

# 28. Recommended database ownership

I would use:

```text
order-db
payment-db
inventory-db
shipping-db
flowable-db
```

Never:

```text
              ┌─────────────┐
              │ shared DB   │
              └─────────────┘
               /     |     \
              /      |      \
          Order   Payment  Inventory
```

Instead:

```text
Order ──────► order-db

Payment ────► payment-db

Inventory ──► inventory-db

Shipping ───► shipping-db

Flowable ───► flowable-db
```

This makes the distributed transaction problem real—which is exactly what Saga is intended to solve.

---

# 29. Suggested project structure

For the orchestrator:

```text
order-orchestrator/
│
├── pom.xml
│
└── src/
    └── main/
        ├── java/
        │   └── com/company/orchestrator/
        │       │
        │       ├── OrchestratorApplication.java
        │       │
        │       ├── workflow/
        │       │   ├── OrderSagaService.java
        │       │   └── WorkflowVariables.java
        │       │
        │       ├── kafka/
        │       │   ├── KafkaConfiguration.java
        │       │   └── EventConsumer.java
        │       │
        │       ├── event/
        │       │   ├── OrderCreated.java
        │       │   ├── PaymentAuthorized.java
        │       │   ├── PaymentFailed.java
        │       │   ├── InventoryReserved.java
        │       │   └── ShipmentCreated.java
        │       │
        │       └── configuration/
        │           └── FlowableConfiguration.java
        │
        └── resources/
            ├── application.yml
            │
            └── processes/
                └── order-saga.bpmn20.xml
```

And each business service:

```text
payment-service/
│
├── domain/
│   ├── Payment.java
│   └── PaymentStatus.java
│
├── application/
│   ├── AuthorizePayment.java
│   └── RefundPayment.java
│
├── infrastructure/
│   ├── persistence/
│   └── kafka/
│
└── outbox/
    ├── OutboxEvent.java
    └── OutboxPublisher.java
```

This keeps the architecture close to the Clean Architecture / domain-oriented structure you've been exploring.

---

# 30. The architecture I'd actually build

Putting everything together:

```text
                                      ┌─────────────────────┐
                                      │     API Gateway     │
                                      └──────────┬──────────┘
                                                 │
                                                 ▼
                                      ┌─────────────────────┐
                                      │   ORDER SERVICE     │
                                      │                     │
                                      │ Order DB            │
                                      │ Order Outbox        │
                                      └──────────┬──────────┘
                                                 │
                                           OrderCreated
                                                 │
                                                 ▼
                                      ╔═════════════════════╗
                                      ║        KAFKA        ║
                                      ╚══════════╤══════════╝
                                                 │
                                                 ▼
                          ┌──────────────────────────────────────┐
                          │       ORDER ORCHESTRATOR             │
                          │                                      │
                          │ Spring Boot                          │
                          │ Flowable                             │
                          │                                      │
                          │ ┌──────────────────────────────────┐ │
                          │ │          Order Saga               │ │
                          │ │                                  │ │
                          │ │ Reserve Inventory                │ │
                          │ │        ↓                         │ │
                          │ │ Request Payment                  │ │
                          │ │        ↓                         │ │
                          │ │    WAIT PAYMENT                  │ │
                          │ │        ↓                         │ │
                          │ │ Create Shipment                  │ │
                          │ │        ↓                         │ │
                          │ │ Order Completed                  │ │
                          │ │                                  │ │
                          │ │ Compensation paths               │ │
                          │ └──────────────────────────────────┘ │
                          │                                      │
                          │ Flowable DB                          │
                          └───────┬─────────────┬──────────────┘
                                  │             │
                     Commands     │             │ Events
                                  │             │
                ┌─────────────────┘             └──────────────┐
                │                                              │
                ▼                                              │
       ┌──────────────────┐                                    │
       │ PAYMENT SERVICE  │                                    │
       │                  │                                    │
       │ Payment DB       │                                    │
       │ Outbox           │                                    │
       └────────┬─────────┘                                    │
                │                                              │
                └─────────────────── Kafka ────────────────────┘

       ┌──────────────────┐
       │ INVENTORY SERVICE│
       │                  │
       │ Inventory DB     │
       │ Outbox           │
       └──────────────────┘

       ┌──────────────────┐
       │ SHIPPING SERVICE │
       │                  │
       │ Shipping DB      │
       │ Outbox           │
       └──────────────────┘
```

The critical architectural rule is:

> **Flowable coordinates; services own state; Kafka transports messages; Outbox makes service events reliable.**

---

## One refinement I'd make before you implement it

There are actually **two reasonable ways** to integrate Kafka with Flowable:

### Option A — Flowable Event Registry ↔ Kafka

```text
Kafka
  ↕
Flowable Event Registry
  ↕
BPMN
```

This is the approach I'd use for your learning project because Flowable has native Kafka channel support and correlation capabilities. ([Flowable][3])

### Option B — Spring Kafka ↔ Flowable API

```text
Kafka
  ↓
@KafkaListener
  ↓
Flowable Runtime/Event API
```

This gives you more explicit control in Java.

I'd start with **Option A**, then implement Option B as a second experiment. That will teach you exactly what Flowable's Event Registry is doing for you.

Flowable's current documentation also shows Spring Boot integration directly through the Flowable starter, so the orchestrator can remain an ordinary Spring Boot application. ([Flowable][1])

### The next step I recommend

Rather than jumping into Java code, the best next step is to define the **actual `order-saga.bpmn20.xml` process**.

I would make it contain these BPMN elements:

```text
Start
  ↓
Send ReserveInventoryCommand
  ↓
Receive InventoryReserved
  ↓
Send AuthorizePaymentCommand
  ↓
┌──────────────────────────────┐
│ Event-based Gateway          │
│                              │
│ PaymentAuthorized            │
│ PaymentFailed                │
│ Timer: 30 minutes            │
└──────────────────────────────┘
  ↓
Send CreateShipmentCommand
  ↓
Receive ShipmentCreated
  ↓
OrderCompleted
```

plus the **three compensation branches**:

```text
Payment failure
    → ReleaseInventory
    → CancelOrder

Payment timeout
    → ReleaseInventory
    → CancelOrder

Shipment failure
    → RefundPayment
    → ReleaseInventory
    → CancelOrder
```

That BPMN is the heart of the whole exercise. Once we have that correct, the Spring Boot/Kafka implementation becomes much easier to reason about.

[1]: https://www.flowable.com/open-source/docs/bpmn/ch05a-Spring-Boot?utm_source=chatgpt.com "Spring Boot · Flowable Open Source Documentation"
[2]: https://www.flowable.com/open-source/docs/bpmn/ch02-GettingStarted/?from=20423&from_column=20423&utm_source=chatgpt.com "Getting Started · Flowable Open Source Documentation"
[3]: https://www.flowable.com/open-source/docs/eventregistry/ch06-EventRegistry-Introduction/?utm_source=chatgpt.com "Event Registry Introduction · Flowable Open Source Documentation"
