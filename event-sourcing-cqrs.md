# Event Sourcing & CQRS

## Summary
Event Sourcing stores all changes to application state as a sequence of events rather than storing just the current state. Command Query Responsibility Segregation (CQRS) separates read and write models, allowing independent optimization. Together, they enable complex domains, audit trails, temporal queries, and scalable architectures, though they add significant complexity and should be used judiciously.

## Key Concepts

### Event Sourcing Fundamentals
```
Traditional: Store Current State
┌──────────────┐
│   User       │
│  id: 123     │
│  balance: 50 │
└──────────────┘

Event Sourcing: Store All Events
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│ AccountCreated  │→│ MoneyDeposited  │→│ MoneyWithdrawn  │
│ userId: 123     │ │ userId: 123     │ │ userId: 123     │
│ balance: 0      │ │ amount: 100     │ │ amount: 50      │
└─────────────────┘ └─────────────────┘ └─────────────────┘
                    Current State = Replay All Events = 50
```

### CQRS Architecture
```
         Commands                    Queries
             ↓                          ↓
    ┌────────────────┐        ┌────────────────┐
    │  Write Model   │        │   Read Model   │
    │   (Domain)     │        │  (Projections) │
    └────────┬───────┘        └────────┬───────┘
             ↓                          ↓
    ┌────────────────┐        ┌────────────────┐
    │  Event Store   │───────▶│  Read Store    │
    │   (Source)     │ Events │  (Optimized)   │
    └────────────────┘        └────────────────┘
```

### Event Structure
```javascript
// Event schema
{
  "eventId": "550e8400-e29b-41d4-a716-446655440000",
  "eventType": "OrderPlaced",
  "aggregateId": "order-123",
  "aggregateType": "Order",
  "eventVersion": 1,
  "timestamp": "2024-01-15T10:30:00Z",
  "metadata": {
    "userId": "user-456",
    "correlationId": "req-789",
    "causationId": "cmd-321"
  },
  "data": {
    "customerId": "cust-999",
    "items": [
      {"productId": "prod-111", "quantity": 2, "price": 29.99}
    ],
    "totalAmount": 59.98
  }
}
```

### Domain-Driven Design with Event Sourcing

**Aggregate Pattern**:
```python
class Order:
    def __init__(self, order_id):
        self.id = order_id
        self.version = 0
        self.status = None
        self.items = []
        self.total = 0
        self.uncommitted_events = []

    # Command handler
    def place_order(self, customer_id, items):
        if self.status is not None:
            raise Exception("Order already placed")

        event = OrderPlaced(
            order_id=self.id,
            customer_id=customer_id,
            items=items,
            total=sum(i.price * i.quantity for i in items)
        )

        self.apply(event)
        self.uncommitted_events.append(event)

    # Apply event to update state
    def apply(self, event):
        if isinstance(event, OrderPlaced):
            self.status = 'placed'
            self.items = event.items
            self.total = event.total
            self.customer_id = event.customer_id
        elif isinstance(event, OrderShipped):
            self.status = 'shipped'
            self.shipped_at = event.shipped_at
        # ... other events

        self.version += 1

    # Replay events to rebuild state
    @classmethod
    def from_events(cls, events):
        order = cls(events[0].order_id)
        for event in events:
            order.apply(event)
        return order
```

### Event Store Implementation

**PostgreSQL Event Store**:
```sql
-- Event store table
CREATE TABLE events (
    event_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_id VARCHAR(255) NOT NULL,
    aggregate_type VARCHAR(100) NOT NULL,
    event_type VARCHAR(100) NOT NULL,
    event_version INTEGER NOT NULL,
    event_data JSONB NOT NULL,
    metadata JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(aggregate_id, event_version)
);

-- Indexes for querying
CREATE INDEX idx_events_aggregate ON events(aggregate_id);
CREATE INDEX idx_events_type ON events(event_type);
CREATE INDEX idx_events_created ON events(created_at);

-- Snapshots for performance
CREATE TABLE snapshots (
    aggregate_id VARCHAR(255) PRIMARY KEY,
    aggregate_type VARCHAR(100) NOT NULL,
    snapshot_version INTEGER NOT NULL,
    snapshot_data JSONB NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Event Store Repository**:
```python
class EventStore:
    def __init__(self, db):
        self.db = db

    def save_events(self, aggregate_id, events, expected_version):
        with self.db.transaction() as tx:
            # Optimistic concurrency control
            current_version = self._get_version(tx, aggregate_id)
            if current_version != expected_version:
                raise ConcurrencyException()

            for event in events:
                tx.execute("""
                    INSERT INTO events
                    (aggregate_id, aggregate_type, event_type,
                     event_version, event_data, metadata)
                    VALUES (%s, %s, %s, %s, %s, %s)
                """, (
                    aggregate_id,
                    event.aggregate_type,
                    event.__class__.__name__,
                    current_version + 1,
                    json.dumps(event.data),
                    json.dumps(event.metadata)
                ))
                current_version += 1

    def get_events(self, aggregate_id, from_version=0):
        rows = self.db.query("""
            SELECT * FROM events
            WHERE aggregate_id = %s AND event_version > %s
            ORDER BY event_version
        """, (aggregate_id, from_version))

        return [self._deserialize_event(row) for row in rows]

    def get_events_by_type(self, event_type, since=None):
        query = "SELECT * FROM events WHERE event_type = %s"
        params = [event_type]

        if since:
            query += " AND created_at > %s"
            params.append(since)

        query += " ORDER BY created_at"
        return self.db.query(query, params)
```

### CQRS Read Model Projections

**Projection Handler**:
```python
class OrderProjection:
    def __init__(self, read_db):
        self.db = read_db

    def handle(self, event):
        if isinstance(event, OrderPlaced):
            self.db.execute("""
                INSERT INTO order_summary
                (order_id, customer_id, total, status, created_at)
                VALUES (%s, %s, %s, 'placed', %s)
            """, (event.order_id, event.customer_id,
                  event.total, event.timestamp))

            # Update customer statistics
            self.db.execute("""
                UPDATE customer_stats
                SET total_orders = total_orders + 1,
                    total_spent = total_spent + %s
                WHERE customer_id = %s
            """, (event.total, event.customer_id))

        elif isinstance(event, OrderShipped):
            self.db.execute("""
                UPDATE order_summary
                SET status = 'shipped', shipped_at = %s
                WHERE order_id = %s
            """, (event.shipped_at, event.order_id))
```

### Eventual Consistency Patterns

**Synchronous Projection Update**:
```python
def handle_command(command):
    # 1. Load aggregate from events
    events = event_store.get_events(command.aggregate_id)
    aggregate = Order.from_events(events)

    # 2. Execute command
    aggregate.handle(command)

    # 3. Save new events
    event_store.save_events(
        aggregate.id,
        aggregate.uncommitted_events,
        aggregate.version
    )

    # 4. Update projections synchronously
    for event in aggregate.uncommitted_events:
        projection_handler.handle(event)
```

**Asynchronous Projection Update**:
```python
# Event processor running separately
class ProjectionProcessor:
    def __init__(self, event_store, projections):
        self.event_store = event_store
        self.projections = projections
        self.checkpoint = self.load_checkpoint()

    def process(self):
        while True:
            events = self.event_store.get_events_since(self.checkpoint)

            for event in events:
                for projection in self.projections:
                    try:
                        projection.handle(event)
                    except Exception as e:
                        self.handle_projection_error(projection, event, e)

                self.checkpoint = event.position
                self.save_checkpoint()

            time.sleep(1)  # Poll interval
```

### Snapshotting for Performance

**Snapshot Strategy**:
```python
class SnapshotStore:
    def save_snapshot(self, aggregate):
        if aggregate.version % 100 == 0:  # Snapshot every 100 events
            self.db.execute("""
                INSERT INTO snapshots
                (aggregate_id, aggregate_type, snapshot_version, snapshot_data)
                VALUES (%s, %s, %s, %s)
                ON CONFLICT (aggregate_id)
                DO UPDATE SET
                    snapshot_version = EXCLUDED.snapshot_version,
                    snapshot_data = EXCLUDED.snapshot_data
            """, (
                aggregate.id,
                aggregate.__class__.__name__,
                aggregate.version,
                json.dumps(aggregate.to_dict())
            ))

    def load_aggregate(self, aggregate_id):
        # Try to load from snapshot
        snapshot = self.db.query_one("""
            SELECT * FROM snapshots WHERE aggregate_id = %s
        """, (aggregate_id,))

        if snapshot:
            aggregate = Order.from_snapshot(snapshot.snapshot_data)
            # Apply events since snapshot
            events = self.event_store.get_events(
                aggregate_id,
                from_version=snapshot.snapshot_version
            )
        else:
            # Load all events
            events = self.event_store.get_events(aggregate_id)
            aggregate = Order()

        for event in events:
            aggregate.apply(event)

        return aggregate
```

### Event Versioning & Schema Evolution

**Event Upcasting**:
```python
class EventUpcaster:
    def upcast(self, event_data, event_version):
        # V1 -> V2: Added 'discount' field
        if event_version == 1 and event_data['type'] == 'OrderPlaced':
            event_data['discount'] = 0  # Default value

        # V2 -> V3: Renamed 'customer_id' to 'customerId'
        if event_version == 2:
            if 'customer_id' in event_data:
                event_data['customerId'] = event_data.pop('customer_id')

        return event_data

# Usage in event store
def get_events(self, aggregate_id):
    raw_events = self.db.query("SELECT * FROM events WHERE ...")

    events = []
    for raw in raw_events:
        data = self.upcaster.upcast(
            raw.event_data,
            raw.event_version
        )
        events.append(self.deserialize(data))

    return events
```

### Saga Pattern with Event Sourcing

**Order Processing Saga**:
```python
class OrderSaga:
    def __init__(self, command_bus):
        self.command_bus = command_bus
        self.state = {}

    def handle(self, event):
        if isinstance(event, OrderPlaced):
            # Start saga
            self.state[event.order_id] = {'status': 'started'}

            # Reserve inventory
            self.command_bus.send(ReserveInventory(
                order_id=event.order_id,
                items=event.items
            ))

        elif isinstance(event, InventoryReserved):
            # Process payment
            order_state = self.state[event.order_id]
            order_state['inventory_reserved'] = True

            self.command_bus.send(ProcessPayment(
                order_id=event.order_id,
                amount=event.total
            ))

        elif isinstance(event, PaymentProcessed):
            # Ship order
            order_state = self.state[event.order_id]
            order_state['payment_processed'] = True

            self.command_bus.send(ShipOrder(
                order_id=event.order_id
            ))

        elif isinstance(event, InventoryReservationFailed):
            # Compensate - cancel order
            self.command_bus.send(CancelOrder(
                order_id=event.order_id,
                reason="Insufficient inventory"
            ))
```

### Testing Event-Sourced Systems

**Given-When-Then Testing**:
```python
def test_order_placement():
    # Given: No previous events
    given_events = []

    # When: Place order command
    order = Order('order-123')
    order.place_order('customer-456', [
        OrderItem('product-1', 2, 29.99)
    ])

    # Then: OrderPlaced event should be created
    assert len(order.uncommitted_events) == 1
    event = order.uncommitted_events[0]
    assert isinstance(event, OrderPlaced)
    assert event.customer_id == 'customer-456'
    assert event.total == 59.98

def test_order_cannot_be_placed_twice():
    # Given: Order already placed
    given_events = [
        OrderPlaced('order-123', 'customer-456', [], 100)
    ]

    # When: Try to place order again
    order = Order.from_events(given_events)

    # Then: Should raise exception
    with pytest.raises(Exception, match="Order already placed"):
        order.place_order('customer-789', [])
```

### Common Pitfalls & Solutions

**1. Event Granularity**:
```python
# Too Fine-Grained (Bad)
events = [
    FieldChanged('user-1', 'name', 'John'),
    FieldChanged('user-1', 'email', 'john@example.com'),
    FieldChanged('user-1', 'age', 30)
]

# Appropriate Granularity (Good)
events = [
    UserProfileUpdated('user-1', {
        'name': 'John',
        'email': 'john@example.com',
        'age': 30
    })
]
```

**2. Event Store as Message Bus (Anti-pattern)**:
```python
# Bad: Using event store for integration
external_service.subscribe_to_event_store()

# Good: Separate integration events
class IntegrationEventPublisher:
    def publish(self, domain_event):
        integration_event = self.map_to_integration(domain_event)
        message_bus.publish(integration_event)
```

### Performance Considerations

**Read Model Optimization**:
```sql
-- Denormalized read model
CREATE TABLE order_summary AS
SELECT
    o.order_id,
    o.customer_id,
    c.name as customer_name,
    o.total,
    o.status,
    COUNT(oi.item_id) as item_count,
    o.created_at
FROM orders o
JOIN customers c ON o.customer_id = c.id
LEFT JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY o.order_id, c.name;

-- Materialized view for complex queries
CREATE MATERIALIZED VIEW monthly_sales AS
SELECT
    DATE_TRUNC('month', created_at) as month,
    SUM(total) as revenue,
    COUNT(*) as order_count,
    AVG(total) as avg_order_value
FROM order_summary
GROUP BY DATE_TRUNC('month', created_at);
```

### When to Use Event Sourcing & CQRS

**Good Fit**:
- Audit requirements (financial, healthcare)
- Complex business logic with many state transitions
- Need for temporal queries ("what was the state on date X?")
- Multiple read models for same data
- Event-driven architectures
- Debugging complex scenarios

**Poor Fit**:
- Simple CRUD applications
- Low-value data
- Teams unfamiliar with the pattern
- Tight latency requirements for reads after writes
- Limited development time

## Keywords
event sourcing, CQRS, command query responsibility segregation, domain events, event store, projections, read model, write model, aggregate, domain-driven design, DDD, eventual consistency, event-driven architecture, saga pattern, event versioning, snapshotting, optimistic concurrency, temporal queries, audit trail