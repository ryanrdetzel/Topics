# Multi-Tenancy & SaaS Architecture

## Summary
Multi-tenancy is an architecture pattern where a single instance of software serves multiple customers (tenants), with each tenant's data isolated and invisible to other tenants. This is fundamental to SaaS economics, enabling efficient resource utilization while maintaining security, customization, and performance isolation. The architecture involves complex trade-offs between isolation, cost, complexity, and operational overhead.

## Key Concepts

### Multi-Tenancy Models

**1. Shared Everything (Pool Model)**:
```
┌─────────────────────────────────┐
│      Application Instance       │
├─────────────────────────────────┤
│         Shared Database         │
│  ┌──────┬──────┬──────┬──────┐ │
│  │Ten A │Ten B │Ten C │Ten D │ │
│  └──────┴──────┴──────┴──────┘ │
└─────────────────────────────────┘
Cost: Low | Isolation: Low | Complexity: High
```

**2. Shared Application, Separate Databases**:
```
┌─────────────────────────────────┐
│      Application Instance       │
└───────┬────┬────┬────┬─────────┘
        ↓    ↓    ↓    ↓
     ┌──┴┐ ┌─┴┐ ┌─┴┐ ┌─┴──┐
     │DB │ │DB│ │DB│ │DB  │
     │A  │ │B │ │C │ │D   │
     └───┘ └──┘ └──┘ └────┘
Cost: Medium | Isolation: Medium | Complexity: Medium
```

**3. Silo Model (Separate Everything)**:
```
┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐
│App A │ │App B │ │App C │ │App D │
├──────┤ ├──────┤ ├──────┤ ├──────┤
│DB A  │ │DB B  │ │DB C  │ │DB D  │
└──────┘ └──────┘ └──────┘ └──────┘
Cost: High | Isolation: High | Complexity: Low
```

### Tenant Isolation Strategies

**Database Level Isolation**:
```sql
-- Row Level Security (PostgreSQL)
CREATE POLICY tenant_isolation ON orders
  USING (tenant_id = current_setting('app.tenant_id')::INT);

-- Query with tenant context
SET LOCAL app.tenant_id = 123;
SELECT * FROM orders; -- Automatically filtered

-- Schema separation
CREATE SCHEMA tenant_123;
SET search_path TO tenant_123, public;
```

**Application Level Isolation**:
```python
# Tenant Context Middleware
class TenantMiddleware:
    def __init__(self, app):
        self.app = app

    def __call__(self, environ, start_response):
        # Extract tenant from subdomain/header/token
        tenant_id = extract_tenant(environ)

        # Set tenant context
        set_current_tenant(tenant_id)

        # Add tenant filter to all queries
        with tenant_context(tenant_id):
            return self.app(environ, start_response)

# Repository pattern with tenant filtering
class OrderRepository:
    def get_orders(self):
        tenant_id = get_current_tenant()
        return db.query(Order).filter(
            Order.tenant_id == tenant_id
        ).all()
```

### Tenant Identification Methods

**1. Subdomain-Based**:
```
acme.saas-app.com → Tenant: acme
bigcorp.saas-app.com → Tenant: bigcorp
```

**2. Path-Based**:
```
saas-app.com/acme/dashboard → Tenant: acme
saas-app.com/bigcorp/dashboard → Tenant: bigcorp
```

**3. Header/Token-Based**:
```http
GET /api/orders
X-Tenant-ID: acme
Authorization: Bearer <JWT with tenant claim>
```

**4. Custom Domain (CNAME)**:
```
app.acme.com → CNAME → acme.saas-app.com
```

### Data Partitioning Strategies

**Horizontal Partitioning (Sharding)**:
```python
# Shard by tenant_id
def get_shard(tenant_id):
    shard_count = 10
    return f"shard_{tenant_id % shard_count}"

# Route to correct shard
def get_connection(tenant_id):
    shard = get_shard(tenant_id)
    return connections[shard]
```

**Vertical Partitioning**:
```yaml
Core Data: Shared database
  - User authentication
  - Billing information
  - Tenant metadata

Tenant Data: Isolated per tenant
  - Business data
  - Transactional data
  - Custom configurations
```

### Resource Isolation & Limits

**Compute Isolation**:
```yaml
# Kubernetes namespace per tenant
apiVersion: v1
kind: Namespace
metadata:
  name: tenant-acme

---
# Resource quotas
apiVersion: v1
kind: ResourceQuota
metadata:
  name: tenant-quota
  namespace: tenant-acme
spec:
  hard:
    requests.cpu: "10"
    requests.memory: "20Gi"
    persistentvolumeclaims: "5"
```

**Rate Limiting per Tenant**:
```python
# Redis-based rate limiting
def check_rate_limit(tenant_id, endpoint):
    key = f"rate:{tenant_id}:{endpoint}"
    current = redis.incr(key)

    if current == 1:
        redis.expire(key, 60)  # 1 minute window

    limit = get_tenant_limit(tenant_id, endpoint)
    if current > limit:
        raise RateLimitExceeded()
```

### Tenant Onboarding & Provisioning

**Automated Provisioning Pipeline**:
```python
class TenantProvisioner:
    def provision_tenant(self, tenant_info):
        tenant_id = generate_tenant_id()

        # 1. Create tenant record
        create_tenant_metadata(tenant_id, tenant_info)

        # 2. Provision infrastructure
        if tenant_info.tier == 'enterprise':
            provision_dedicated_resources(tenant_id)
        else:
            assign_to_shared_pool(tenant_id)

        # 3. Setup database
        if uses_separate_database(tenant_info):
            create_tenant_database(tenant_id)
        else:
            create_tenant_schema(tenant_id)

        # 4. Configure authentication
        setup_tenant_auth(tenant_id)

        # 5. Initialize data
        seed_tenant_data(tenant_id)

        # 6. Configure monitoring
        setup_tenant_monitoring(tenant_id)

        return tenant_id
```

### Customization & Configuration

**Tenant-Specific Configuration**:
```json
{
  "tenant_id": "acme",
  "features": {
    "advanced_analytics": true,
    "api_access": true,
    "white_label": false
  },
  "limits": {
    "max_users": 100,
    "storage_gb": 50,
    "api_calls_per_minute": 100
  },
  "customization": {
    "primary_color": "#FF5733",
    "logo_url": "https://...",
    "custom_domain": "app.acme.com"
  }
}
```

**Feature Flags per Tenant**:
```python
def is_feature_enabled(feature, tenant_id):
    # Check tenant-specific flags
    if tenant_flags.get(tenant_id, {}).get(feature):
        return True

    # Check tier-based flags
    tier = get_tenant_tier(tenant_id)
    if tier_features.get(tier, {}).get(feature):
        return True

    # Check global flags
    return global_features.get(feature, False)
```

### Billing & Metering

**Usage Tracking**:
```python
class UsageTracker:
    def track_api_call(self, tenant_id, endpoint):
        timestamp = datetime.now()
        usage = {
            'tenant_id': tenant_id,
            'type': 'api_call',
            'endpoint': endpoint,
            'timestamp': timestamp
        }
        self.usage_queue.push(usage)

    def track_storage(self, tenant_id, bytes_used):
        usage = {
            'tenant_id': tenant_id,
            'type': 'storage',
            'bytes': bytes_used,
            'timestamp': datetime.now()
        }
        self.usage_queue.push(usage)

# Billing calculation
def calculate_monthly_bill(tenant_id):
    usage = get_tenant_usage(tenant_id)
    plan = get_tenant_plan(tenant_id)

    base_cost = plan.base_price

    # API calls overage
    api_overage = max(0, usage.api_calls - plan.included_api_calls)
    api_cost = api_overage * plan.per_api_call_cost

    # Storage overage
    storage_overage = max(0, usage.storage_gb - plan.included_storage)
    storage_cost = storage_overage * plan.per_gb_cost

    return base_cost + api_cost + storage_cost
```

### Security Considerations

**Data Isolation Verification**:
```python
# Automated testing for tenant isolation
def test_tenant_isolation():
    # Create test data for tenant A
    with tenant_context('tenant_a'):
        order_a = create_order(amount=100)

    # Try to access from tenant B
    with tenant_context('tenant_b'):
        orders = get_all_orders()
        assert order_a not in orders

        # Try direct access
        with pytest.raises(AccessDenied):
            get_order(order_a.id)
```

**Cross-Tenant Security Vulnerabilities**:
```python
# VULNERABLE: SQL Injection could bypass tenant filter
def get_orders_unsafe(filters):
    query = f"SELECT * FROM orders WHERE tenant_id = {current_tenant} AND {filters}"
    return db.execute(query)

# SECURE: Parameterized queries
def get_orders_safe(filters):
    query = "SELECT * FROM orders WHERE tenant_id = %s"
    params = [current_tenant]

    if filters.status:
        query += " AND status = %s"
        params.append(filters.status)

    return db.execute(query, params)
```

### Performance Optimization

**Query Optimization for Multi-Tenant**:
```sql
-- Composite index with tenant_id first
CREATE INDEX idx_orders_tenant_created
ON orders(tenant_id, created_at);

-- Partition by tenant for large tables
CREATE TABLE orders_2024 PARTITION OF orders
FOR VALUES FROM ('2024-01-01') TO ('2025-01-01')
PARTITION BY HASH (tenant_id);
```

**Caching Strategy**:
```python
# Tenant-aware caching
class TenantCache:
    def get_key(self, tenant_id, key):
        return f"tenant:{tenant_id}:{key}"

    def get(self, key):
        tenant_id = get_current_tenant()
        cache_key = self.get_key(tenant_id, key)
        return redis.get(cache_key)

    def invalidate_tenant(self, tenant_id):
        # Clear all cache for a tenant
        pattern = f"tenant:{tenant_id}:*"
        for key in redis.scan_iter(pattern):
            redis.delete(key)
```

### Monitoring & Observability

**Per-Tenant Metrics**:
```python
# Prometheus metrics with tenant label
from prometheus_client import Counter, Histogram

api_requests = Counter(
    'api_requests_total',
    'Total API requests',
    ['tenant_id', 'endpoint', 'method']
)

response_time = Histogram(
    'response_time_seconds',
    'Response time',
    ['tenant_id', 'endpoint']
)

# Usage
def handle_request(request):
    tenant_id = get_tenant_from_request(request)

    with response_time.labels(
        tenant_id=tenant_id,
        endpoint=request.path
    ).time():
        response = process_request(request)

    api_requests.labels(
        tenant_id=tenant_id,
        endpoint=request.path,
        method=request.method
    ).inc()

    return response
```

### Deployment Strategies

**Blue-Green Deployment per Tenant**:
```yaml
# Gradual rollout by tenant tier
deployment_strategy:
  - stage: canary
    tenants: ["test-tenant"]
    duration: 1h

  - stage: early_adopters
    tenant_tiers: ["beta"]
    duration: 24h

  - stage: premium
    tenant_tiers: ["enterprise"]
    duration: 48h

  - stage: general
    tenant_tiers: ["standard", "free"]
```

### Migration & Scaling Patterns

**Tenant Migration (Pool to Silo)**:
```python
def migrate_tenant_to_dedicated(tenant_id):
    # 1. Provision dedicated resources
    dedicated_db = provision_database(tenant_id)
    dedicated_app = provision_app_instance(tenant_id)

    # 2. Copy data
    with read_replica_lock(tenant_id):
        copy_tenant_data(shared_db, dedicated_db, tenant_id)

    # 3. Update routing
    update_tenant_routing(tenant_id, dedicated_app)

    # 4. Verify migration
    verify_data_integrity(tenant_id)

    # 5. Cleanup old data
    schedule_cleanup(shared_db, tenant_id)
```

### Common Anti-Patterns

**Anti-Pattern: Tenant ID in URLs**:
```
# Bad: Exposes internal structure
https://app.com/tenant/123/orders

# Good: Use subdomain or header
https://acme.app.com/orders
```

**Anti-Pattern: Shared Sequences**:
```sql
-- Bad: Reveals information about other tenants
CREATE SEQUENCE order_id_seq;

-- Good: UUID or tenant-prefixed IDs
id = f"{tenant_id}-{uuid4()}"
```

**Anti-Pattern: Global Caching**:
```python
# Bad: Cache pollution between tenants
cache.set("products", products)

# Good: Tenant-scoped cache keys
cache.set(f"tenant:{tenant_id}:products", products)
```

### Cost Optimization

**Tiered Resource Allocation**:
```yaml
Free Tier:
  - Shared application pool
  - Shared database
  - 100MB storage
  - Rate limiting: aggressive

Standard Tier:
  - Shared application pool
  - Dedicated schema
  - 10GB storage
  - Rate limiting: moderate

Enterprise Tier:
  - Dedicated application instances
  - Dedicated database
  - Unlimited storage
  - No rate limiting
  - Custom domain
```

## Keywords
multi-tenancy, SaaS architecture, tenant isolation, row-level security, resource isolation, tenant provisioning, sharding, data partitioning, subdomain routing, tenant context, rate limiting, billing, metering, customization, white-label, schema separation, pool model, silo model, tenant onboarding, cross-tenant security