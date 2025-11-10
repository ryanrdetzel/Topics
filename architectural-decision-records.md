# Architectural Decision Records (ADRs)

## Summary
Architectural Decision Records (ADRs) are documents that capture important architectural decisions made during software development, including the context, options considered, decision rationale, and consequences. They serve as a historical record of why systems are designed the way they are, enabling future engineers to understand past trade-offs and avoid repeating mistakes.

## Key Concepts

### What Makes a Good ADR
- **Immutable**: Once approved, ADRs are not edited but superseded by new ADRs
- **Contextual**: Captures the situation and constraints at decision time
- **Explicit Trade-offs**: Documents what was gained and what was sacrificed
- **Actionable**: Includes clear outcomes and implementation guidance
- **Numbered**: Sequential numbering for easy reference (e.g., ADR-001)

### ADR Structure (Lightweight Format)
```markdown
# ADR-001: Use PostgreSQL for Primary Data Store

## Status
Accepted | Proposed | Deprecated | Superseded

## Context
What is the issue that we're seeing that is motivating this decision?

## Decision
What is the change that we're proposing or have agreed to implement?

## Consequences
What becomes easier or more difficult to do because of this change?
```

### MADR Format (More Detailed)
```markdown
# Title

## Context and Problem Statement
[Describe the context and problem statement, e.g., in free form using 2-3 sentences]

## Decision Drivers
* Driver 1 (e.g., performance requirements)
* Driver 2 (e.g., developer experience)
* Driver 3 (e.g., operational complexity)

## Considered Options
* Option 1: Description
* Option 2: Description
* Option 3: Description

## Decision Outcome
Chosen option: "Option 1", because [justification]

### Positive Consequences
* Benefit 1
* Benefit 2

### Negative Consequences
* Drawback 1
* Drawback 2

## Pros and Cons of the Options

### Option 1
* Good, because...
* Bad, because...

### Option 2
* Good, because...
* Bad, because...
```

### When to Write ADRs
- **Significant Technical Choices**: Database selection, framework adoption, architecture patterns
- **Irreversible Decisions**: Choices expensive to change later
- **Cross-Team Impact**: Decisions affecting multiple teams or services
- **External Dependencies**: Vendor selection, third-party service integration
- **Security/Compliance**: Authentication methods, data storage strategies
- **Performance Trade-offs**: Caching strategies, async vs sync processing

### ADR Lifecycle
1. **Proposed**: Under discussion and review
2. **Accepted**: Approved and being implemented
3. **Deprecated**: No longer represents current thinking but kept for history
4. **Superseded**: Replaced by another ADR (link to new one)

### Storage and Organization
```
docs/adr/
├── 001-use-postgresql.md
├── 002-adopt-microservices.md
├── 003-implement-event-sourcing.md
├── 004-supersedes-002-adopt-service-mesh.md
└── template.md
```

### Tools and Automation
- **adr-tools**: CLI for managing ADRs
- **Log4brains**: ADR management with web UI
- **MADR**: Markdown ADR template tooling
- **Integration with Documentation**: Link ADRs from technical docs
- **CI/CD Checks**: Ensure ADR references in code changes

### Best Practices
1. **Write ADRs Early**: Document decisions as they're made, not retroactively
2. **Keep it Brief**: 1-2 pages maximum for most decisions
3. **Use Plain Language**: Avoid jargon, write for future readers
4. **Include Participants**: List who was involved in the decision
5. **Date Everything**: Include decision date and review dates
6. **Link Liberally**: Reference related ADRs, RFCs, and documentation
7. **Version Control**: Store ADRs in the same repo as code
8. **Review Process**: Treat ADRs like code with PR reviews

### Common ADR Topics
- **Architecture Style**: Monolith vs microservices vs serverless
- **Data Storage**: SQL vs NoSQL, database per service vs shared
- **API Design**: REST vs GraphQL vs gRPC
- **Authentication**: JWT vs sessions, OAuth provider selection
- **Deployment**: Container orchestration, CI/CD pipeline design
- **Observability**: Logging, metrics, and tracing strategies
- **Testing**: Test pyramid, E2E vs contract testing
- **Security**: Encryption methods, secret management

### ADR Anti-patterns
- **Retroactive Fiction**: Writing ADRs long after decisions were made
- **Over-Documentation**: Creating ADRs for trivial decisions
- **Mutable History**: Editing old ADRs instead of creating new ones
- **Orphaned ADRs**: Not linking or referencing from code/docs
- **Analysis Paralysis**: Spending too much time perfecting ADRs
- **Ivory Tower**: ADRs written without team involvement

### Example: Real-World ADR
```markdown
# ADR-042: Adopt Kafka for Event Streaming

## Status
Accepted (2024-01-15)

## Context
Our microservices need to communicate asynchronously. Current HTTP-based
communication causes cascading failures and doesn't support event replay.
We process 100K events/second at peak with 99.9% reliability requirement.

## Decision
We will use Apache Kafka as our event streaming platform with:
- Managed Kafka on AWS MSK to reduce operational overhead
- Event sourcing pattern for critical business events
- 7-day retention for replay capability

## Consequences
Positive:
- Decoupled services with better fault isolation
- Event replay enables debugging and recovery
- Horizontal scalability for event processing

Negative:
- Additional infrastructure complexity
- Team needs Kafka expertise (training required)
- ~$3000/month operational cost
- Eventual consistency complications
```

### Measuring ADR Effectiveness
- **Discoverability**: How quickly can engineers find relevant ADRs?
- **Clarity**: Do ADRs clearly explain the "why" behind decisions?
- **Adoption**: Are teams consistently creating ADRs?
- **Reference Rate**: How often are ADRs cited in discussions?
- **Decision Reversals**: Are we avoiding previously failed approaches?

### ADRs in Different Contexts
- **Startups**: Lightweight ADRs for pivotal technology choices
- **Enterprise**: Formal ADRs with compliance and audit requirements
- **Open Source**: Public ADRs for community transparency
- **Consulting**: ADRs as deliverables for client handoff

### Integration with Other Practices
- **RFCs**: ADRs document decisions, RFCs propose changes
- **Design Docs**: Design docs detail implementation, ADRs record decisions
- **Tech Radar**: ADRs explain movement of technologies on radar
- **Postmortems**: ADRs can result from incident learnings
- **Code Comments**: Reference ADRs for non-obvious implementation choices

## Keywords
ADR, architectural decision records, technical documentation, decision making, software architecture, design decisions, MADR, technical debt, architecture governance, knowledge management, team communication, historical context, trade-offs, decision drivers, superseded decisions