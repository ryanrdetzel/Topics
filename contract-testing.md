# Contract Testing & Consumer-Driven Contracts

## Summary
Contract testing verifies that services can communicate with each other by testing the interactions at their boundaries. Consumer-Driven Contracts (CDC) is a pattern where consumers define their expectations of providers, enabling teams to develop and deploy services independently while maintaining integration confidence. This approach sits between fast unit tests and slow end-to-end tests, providing quick feedback on integration issues without requiring all services to be deployed together.

## Key Concepts

### The Testing Pyramid with Contract Tests
```
                    E2E Tests
                   /    ←── Slow, Expensive
                  /___\        Few
                 /     \
                /       \
          Contract Tests  ←── Fast, Focused
              /           \      More
             /_____________\
            /               \
           /   Unit Tests    \ ←── Very Fast
          /___________________\    Many
```

### Contract Testing vs Other Testing Types

**Unit Tests**:
- Test: Internal logic
- Speed: Milliseconds
- Scope: Single class/function
- Dependencies: Mocked

**Contract Tests**:
- Test: Service boundaries
- Speed: Seconds
- Scope: API contracts
- Dependencies: Mocked services

**Integration Tests**:
- Test: Multiple services together
- Speed: Minutes
- Scope: Service interactions
- Dependencies: Real services

**E2E Tests**:
- Test: Complete user journey
- Speed: Minutes to hours
- Scope: Entire system
- Dependencies: Full environment

### Consumer-Driven Contract Flow
```
Consumer Team                Provider Team
     |                            |
     ├── Define expectations      |
     |   (Pact/Contract)         |
     ↓                           |
     ├── Publish contract ──────→|
     |                           ↓
     |                           ├── Verify contract
     |                           |   against provider
     |                           ↓
     |←────── Results ───────────├── Publish results
     |                           |
     ↓                           ↓
  Deploy                      Deploy
```

### Pact Framework (Most Popular CDC Tool)

**Consumer Test (JavaScript)**:
```javascript
// Consumer test defining expectations
const { Pact } = require('@pact-foundation/pact');
const { getUserById } = require('./userService');

describe('User Service Consumer', () => {
  const provider = new Pact({
    consumer: 'OrderService',
    provider: 'UserService',
    port: 1234
  });

  beforeAll(() => provider.setup());
  afterAll(() => provider.finalize());

  describe('Get User', () => {
    it('should return user details', async () => {
      // Define expected interaction
      await provider.addInteraction({
        state: 'user with ID 123 exists',
        uponReceiving: 'a request for user 123',
        withRequest: {
          method: 'GET',
          path: '/users/123',
          headers: {
            'Accept': 'application/json'
          }
        },
        willRespondWith: {
          status: 200,
          headers: {
            'Content-Type': 'application/json'
          },
          body: {
            id: 123,
            name: 'John Doe',
            email: 'john@example.com'
          }
        }
      });

      // Test consumer code against mock
      const user = await getUserById(123);
      expect(user.name).toBe('John Doe');
    });
  });
});
```

**Provider Verification (Python)**:
```python
# Provider verifying it meets consumer expectations
from pact import Verifier

def test_user_service_provider():
    verifier = Verifier(
        provider='UserService',
        provider_base_url='http://localhost:5000'
    )

    # Define provider states
    @verifier.provider_state('user with ID 123 exists')
    def user_exists():
        # Setup test data
        create_test_user(id=123, name='John Doe', email='john@example.com')

    # Verify against published contracts
    success = verifier.verify_pacts(
        pact_urls=['http://pact-broker/pacts/OrderService-UserService/latest']
    )

    assert success == 0  # All pacts verified
```

### Contract Types

**1. HTTP/REST Contracts**:
```yaml
# OpenAPI contract example
paths:
  /users/{id}:
    get:
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
      responses:
        200:
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
```

**2. Message/Event Contracts**:
```json
{
  "eventType": "UserCreated",
  "schema": {
    "type": "object",
    "properties": {
      "userId": {"type": "string"},
      "email": {"type": "string"},
      "createdAt": {"type": "string", "format": "date-time"}
    },
    "required": ["userId", "email", "createdAt"]
  }
}
```

**3. GraphQL Contracts**:
```graphql
# Schema contract
type User {
  id: ID!
  name: String!
  email: String!
  orders: [Order!]!
}

type Query {
  user(id: ID!): User
}
```

### Pact Broker Architecture
```
┌──────────────┐     Publish      ┌──────────────┐
│   Consumer   │──────Pact────────▶│  Pact Broker │
│    Tests     │                   │              │
└──────────────┘                   │  - Storage   │
                                    │  - Versions  │
┌──────────────┐      Fetch        │  - Tags      │
│   Provider   │◀─────Pacts────────│  - Webhooks  │
│ Verification │                   │              │
└──────┬───────┘                   └──────────────┘
       │                                   │
       └──────Verify Results──────────────┘
```

### Contract Testing Patterns

**1. Strict Contract Testing**:
```javascript
// Exact matching - provider must match exactly
{
  status: 200,
  headers: {
    'Content-Type': 'application/json'  // Must be exactly this
  },
  body: {
    id: 123,           // Must be exactly 123
    name: 'John Doe',  // Must be exactly 'John Doe'
    email: 'john@example.com'
  }
}
```

**2. Flexible Matching**:
```javascript
// Using matchers for flexibility
const { like, term, eachLike } = require('@pact-foundation/pact').Matchers;

{
  status: 200,
  body: {
    id: like(123),              // Any number
    name: like('John Doe'),     // Any string
    email: term({
      matcher: '\\S+@\\S+\\.\\S+',  // Email regex
      generate: 'john@example.com'
    }),
    orders: eachLike({          // Array of orders
      orderId: like('ORD-123'),
      amount: like(99.99)
    })
  }
}
```

### Versioning Strategies

**1. Semantic Versioning**:
```javascript
// Consumer specifies provider version
const provider = new Pact({
  consumer: 'OrderService',
  provider: 'UserService',
  providerVersion: '2.1.0'
});
```

**2. Feature Branches**:
```bash
# Publish with branch tag
pact-broker publish pacts/ \
  --consumer-app-version=$GIT_COMMIT \
  --tag=$BRANCH_NAME

# Verify against branch
pact-broker can-i-deploy \
  --pacticipant=OrderService \
  --version=$GIT_COMMIT \
  --to=$ENVIRONMENT
```

### Breaking Change Detection

**Can-I-Deploy Matrix**:
```
┌───────────────┬──────────┬──────────┬──────────┐
│   Consumer    │ Provider │ Contract │ Can Deploy│
├───────────────┼──────────┼──────────┼──────────┤
│ OrderService  │ UserSvc  │  Pass    │    ✓     │
│     v1.2      │   v2.0   │          │          │
├───────────────┼──────────┼──────────┼──────────┤
│ OrderService  │ UserSvc  │  Fail    │    ✗     │
│     v1.2      │   v2.1   │          │          │
├───────────────┼──────────┼──────────┼──────────┤
│ OrderService  │ UserSvc  │  Pass    │    ✓     │
│     v1.3      │   v2.1   │          │          │
└───────────────┴──────────┴──────────┴──────────┘
```

### Contract Testing in CI/CD

**Consumer Pipeline**:
```yaml
# .gitlab-ci.yml
stages:
  - test
  - publish
  - can-i-deploy
  - deploy

unit-tests:
  stage: test
  script:
    - npm test

contract-tests:
  stage: test
  script:
    - npm run test:contract
    - # Generates pact files

publish-pacts:
  stage: publish
  script:
    - pact-broker publish pacts/ \
        --consumer-app-version=$CI_COMMIT_SHA \
        --tag=$CI_COMMIT_BRANCH

can-i-deploy:
  stage: can-i-deploy
  script:
    - pact-broker can-i-deploy \
        --pacticipant=OrderService \
        --version=$CI_COMMIT_SHA \
        --to=production

deploy:
  stage: deploy
  script:
    - ./deploy.sh
```

**Provider Pipeline**:
```yaml
verify-contracts:
  stage: test
  script:
    - pact-broker verify-contracts \
        --provider=UserService \
        --provider-version=$CI_COMMIT_SHA \
        --publish-verification-results

webhook-trigger:
  # Triggered by Pact Broker webhook when new contract published
  script:
    - ./verify-new-contract.sh
```

### Advanced Patterns

**1. Provider States**:
```python
# Complex state setup
@provider_state('user exists with 5 recent orders')
def user_with_orders_exists():
    user = create_user(id=123)
    for i in range(5):
        create_order(
            user_id=123,
            amount=random.uniform(10, 100),
            created_at=datetime.now() - timedelta(days=i)
        )

@provider_state('user exists but is suspended')
def suspended_user_exists():
    create_user(id=456, status='suspended')
```

**2. Message Pacts (Async)**:
```javascript
// Testing async message contracts
const messagePact = new MessageProviderPact({
  messageProviders: {
    'a user created event': () => {
      return {
        userId: '123',
        email: 'user@example.com',
        createdAt: new Date().toISOString()
      };
    }
  },
  provider: 'UserService',
  pactUrls: ['./pacts/event-consumer-user-service.json']
});

await messagePact.verify();
```

**3. Schema Evolution**:
```javascript
// Backward compatible changes
// Old contract
{
  body: {
    id: like(123),
    name: like('John')
  }
}

// New contract (backward compatible)
{
  body: {
    id: like(123),
    name: like('John'),
    email: like('john@example.com')  // Optional field added
  }
}
```

### Contract Testing Tools Comparison

```
┌──────────────┬────────┬──────────┬───────────┬─────────┐
│     Tool     │Language│   Type   │ Broker    │Maturity │
├──────────────┼────────┼──────────┼───────────┼─────────┤
│ Pact         │ Multi  │HTTP/Msg  │ Built-in  │ High    │
│ Spring Cloud │ Java   │HTTP      │ External  │ Medium  │
│ Contract     │        │          │           │         │
│ Postman      │ Multi  │HTTP      │ Cloud     │ Medium  │
│ Karate       │ Multi  │HTTP      │ None      │ Medium  │
│ REST Assured │ Java   │HTTP      │ None      │ Low     │
└──────────────┴────────┴──────────┴───────────┴─────────┘
```

### Common Pitfalls

**1. Testing Implementation, Not Contract**:
```javascript
// Bad: Testing internal behavior
expect(response.headers['x-internal-id']).toBe('12345');

// Good: Testing contract
expect(response.status).toBe(200);
expect(response.body.id).toBeDefined();
```

**2. Over-Specifying Contracts**:
```javascript
// Bad: Too strict
body: {
  id: 123,
  createdAt: '2024-01-15T10:30:00Z',  // Exact time
  randomUuid: 'abc-123-def'            // Specific UUID
}

// Good: Flexible
body: {
  id: like(123),
  createdAt: regex(/^\d{4}-\d{2}-\d{2}T/),
  randomUuid: regex(/^[a-f0-9-]{36}$/)
}
```

### Migration Strategy

**Moving from E2E to Contract Tests**:
```
Phase 1: Identify Integration Points
- Map service dependencies
- Document API contracts
- Identify critical paths

Phase 2: Implement Consumer Tests
- Start with one consumer-provider pair
- Write contracts for happy paths
- Gradually add edge cases

Phase 3: Add Provider Verification
- Set up provider state handlers
- Verify against consumer contracts
- Integrate with CI/CD

Phase 4: Reduce E2E Tests
- Replace E2E with contract tests
- Keep only critical E2E scenarios
- Monitor test execution time

Phase 5: Scale Across Organization
- Add Pact Broker
- Implement for all services
- Create contract testing guidelines
```

### Best Practices

1. **Keep Contracts Small**: Focus on what consumer actually uses
2. **Version Everything**: Track consumer, provider, and contract versions
3. **Automate Verification**: Run contract tests in CI/CD
4. **Use Pact Broker**: Centralize contract management
5. **Test Happy Path First**: Start simple, add complexity gradually
6. **Document Provider States**: Clear setup instructions
7. **Regular Contract Reviews**: Prevent contract drift
8. **Monitor Contract Coverage**: Track which integrations have contracts

## Keywords
contract testing, consumer-driven contracts, CDC, Pact, service contracts, API testing, integration testing, microservices testing, Pact Broker, provider verification, consumer expectations, contract verification, breaking changes, backwards compatibility, service boundaries, test pyramid, can-i-deploy, provider states, message pacts