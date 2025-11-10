# Team Topologies & Cognitive Load

## Summary
Team Topologies is a framework for organizing software teams to optimize for fast flow of change and reduced cognitive load. It defines four fundamental team types and three interaction modes, helping organizations design team structures that minimize dependencies and maximize autonomy. By managing cognitive load, teams can maintain sustainable delivery pace while building complex systems.

## Key Concepts

### The Four Fundamental Team Types

**1. Stream-Aligned Teams (Primary Team Type)**:
- Aligned to a flow of work from a customer segment
- End-to-end ownership of user value delivery
- Cross-functional with all needed skills
- 5-9 people (two-pizza team)
- Examples: Product teams, feature teams, customer journey teams

**2. Platform Teams**:
- Provide internal services to reduce cognitive load for stream teams
- Build and maintain platforms used by stream-aligned teams
- Focus on developer experience and self-service
- Examples: Infrastructure platform, data platform, mobile platform

**3. Enabling Teams**:
- Help stream-aligned teams adopt new practices or technologies
- Temporary engagement model (coaching, not doing)
- Detect and bridge capability gaps
- Examples: SRE coaching, agile coaching, security champions

**4. Complicated-Subsystem Teams**:
- Manage parts of system requiring specialist knowledge
- Reduce cognitive load of stream teams dealing with complex domains
- Deep expertise in specific technical areas
- Examples: ML models, video processing, real-time trading engine

### The Three Team Interaction Modes

**1. Collaboration**:
- Two teams working together on shared goals
- High bandwidth communication
- Suitable for discovery and rapid learning
- Time-bounded (avoid permanent collaboration)

**2. X-as-a-Service**:
- One team provides service to another
- Clear API/contract boundaries
- Low coupling, high cohesion
- Minimal ongoing collaboration needed

**3. Facilitating**:
- One team helps another improve capabilities
- Temporary engagement
- Knowledge transfer focus
- Enabling team usually facilitates stream teams

### Cognitive Load Theory
**Types of Cognitive Load**:
```
┌──────────────────────────────────────────┐
│ Intrinsic Load                          │
│ Essential complexity of the problem      │
├──────────────────────────────────────────┤
│ Extraneous Load                         │
│ Unnecessary complexity from environment  │
├──────────────────────────────────────────┤
│ Germane Load                            │
│ Learning and skill development          │
└──────────────────────────────────────────┘

Goal: Minimize extraneous, optimize intrinsic, support germane
```

**Cognitive Load Domains**:
- **Technical**: Languages, frameworks, tools, infrastructure
- **Domain**: Business logic, user needs, industry knowledge
- **Organizational**: Processes, politics, communication overhead

### Team Cognitive Load Assessment
```yaml
Team: Payment Processing
Domains:
  - Payment gateway integrations (High)
  - PCI compliance (High)
  - Fraud detection (Medium)
  - International regulations (High)
  - Legacy system migration (Medium)

Cognitive Load Score: 85/100 (Overloaded)
Recommendation: Split fraud detection to subsystem team
```

**Signs of Cognitive Overload**:
- Constant context switching
- Quality issues and bugs
- Missed deadlines
- Team burnout
- Knowledge silos
- Slow onboarding

### Conway's Law and Reverse Conway Maneuver
**Conway's Law**: "Organizations design systems that mirror their communication structures"

**Reverse Conway Maneuver**: Deliberately organizing teams to achieve desired architecture
```
Desired Architecture          Team Structure
┌─────────────────┐          ┌─────────────────┐
│   Microservices │    →     │ Autonomous Teams│
│   Architecture  │          │  with Clear     │
│                 │          │   Boundaries    │
└─────────────────┘          └─────────────────┘
```

### Team API and Boundaries
**Team API Components**:
- **Purpose**: Clear mission and responsibilities
- **Communication**: Preferred channels and response times
- **Delivery**: Versioning, release cadence, SLAs
- **Dependencies**: What team needs from others
- **Capabilities**: What team provides to others

**Example Team API**:
```markdown
# Checkout Team API

## Purpose
Enable secure, reliable payment processing for all products

## Communication
- Slack: #team-checkout
- On-call: PagerDuty rotation
- Planning: Bi-weekly sprint planning

## Services
- Payment API v2.1
- Fraud Detection Service
- Refund Processing

## Dependencies
- User Service (authentication)
- Inventory Service (stock validation)
- Notification Service (receipts)

## SLA
- 99.95% availability
- <200ms p99 latency
- 24hr critical bug response
```

### Platform Teams Best Practices
**Treating Platform as Product**:
- User research with development teams
- Product roadmap and backlog
- Documentation and tutorials
- Support channels
- Usage metrics and satisfaction surveys

**Platform Adoption Curve**:
```
Adoption
   ^
100%│              ┌────────
    │           ┌──┘
 75%│        ┌──┘
    │     ┌──┘
 50%│  ┌──┘
    │┌─┘
 25%├┘
    │
  0%└────────────────────→ Time
    Pioneers Early  Early  Late
            Adopters Majority
```

### Enabling Teams Patterns
**Engagement Model**:
1. **Sensing**: Identify capability gaps
2. **Engagement**: Time-boxed collaboration
3. **Knowledge Transfer**: Pair programming, workshops
4. **Graduation**: Team becomes self-sufficient
5. **Check-in**: Periodic follow-up

**Anti-patterns to Avoid**:
- Permanent embedding (becomes doing, not enabling)
- Ivory tower consulting (no hands-on help)
- Tool forcing (pushing solutions without understanding needs)

### Evolution of Team Topologies
**Stage 1: Functional Silos**
```
Frontend Team ──┐
Backend Team  ──┼── Handoffs ── Database Team
QA Team       ──┘
```

**Stage 2: Cross-functional Teams**
```
Feature Team A (Frontend + Backend + QA)
Feature Team B (Frontend + Backend + QA)
```

**Stage 3: Team Topologies**
```
Stream Team A ←─ Platform Team
     ↑              ↓
Enabling Team   Stream Team B
                    ↑
            Complicated Subsystem Team
```

### Monoliths, Modularity, and Team Boundaries
**Monolith Types**:
- **Application Monolith**: Single deployable unit
- **Joined-at-the-Database**: Multiple apps, shared DB
- **Monolithic Releases**: Coupled deployment
- **Monolithic Thinking**: Lack of boundaries

**Fracture Planes** (Natural Splitting Points):
- Business domain boundaries
- Regulatory compliance boundaries
- Technology boundaries
- Risk boundaries
- Performance requirements
- Team location/timezone

### Scaling Team Topologies
**Dunbar's Number Applied**:
- ~5: Close working group
- ~15: Team cluster/tribe
- ~50: Department/division
- ~150: Business unit

**Scaling Patterns**:
```
Small Company (< 50 people)
├── 2-3 Stream-aligned teams
└── 1 Platform team (part-time)

Medium Company (50-150 people)
├── 5-10 Stream-aligned teams
├── 2-3 Platform teams
├── 1 Enabling team
└── 1 Complicated-subsystem team

Large Company (150+ people)
├── Multiple tribes with stream teams
├── Central platform division
├── Center of Excellence (enabling)
└── Several subsystem teams
```

### Measuring Team Effectiveness
**Flow Metrics**:
- Lead time for changes
- Deployment frequency
- Mean time to restore
- Change failure rate

**Team Health Metrics**:
- Cognitive load assessment
- Inter-team dependencies
- Context switching frequency
- Knowledge sharing index
- Team satisfaction scores

**Boundary Metrics**:
- API stability
- Cross-team PRs
- Meeting overhead
- Handoff frequency
- Waiting time

### Common Anti-patterns
**Anti-pattern: Shared Services Team**
- Creates bottlenecks
- High context switching
- No clear ownership
- Solution: Transform to platform or embed in stream teams

**Anti-pattern: Architecture Team**
- Ivory tower designs
- Lack of implementation experience
- Poor buy-in
- Solution: Enabling team model with rotation

**Anti-pattern: Matrix Organization**
- Unclear reporting
- Conflicting priorities
- High coordination overhead
- Solution: Clear primary team with dotted-line relationships

### Case Study: Spotify Model vs Team Topologies
**Spotify Model**:
- Squads (like stream teams)
- Tribes (collection of squads)
- Chapters (skill communities)
- Guilds (interest communities)

**Team Topologies Improvements**:
- Explicit platform teams (vs infrastructure squads)
- Enabling teams (vs chapters doing coaching)
- Clear interaction modes (vs ad-hoc collaboration)
- Cognitive load management (not addressed in Spotify)

### Implementation Roadmap
**Phase 1: Assessment (Month 1-2)**:
- Map current teams and interactions
- Assess cognitive load
- Identify pain points
- Define target topology

**Phase 2: Pilot (Month 3-6)**:
- Start with one stream team
- Create first platform capability
- Establish team APIs
- Measure flow metrics

**Phase 3: Expand (Month 7-12)**:
- Roll out to more teams
- Evolve platform offerings
- Introduce enabling teams
- Refine interaction modes

**Phase 4: Optimize (Month 12+)**:
- Continuous topology evolution
- Regular cognitive load reviews
- Interaction mode adjustments
- Platform product management

### Tools and Techniques
**Team Topology Mapping**:
- Team dependency graphs
- Value stream mapping
- Domain-driven design
- Event storming
- Wardley mapping

**Collaboration Tools**:
- Team API documentation (Backstage, Confluence)
- Service catalogs
- Dependency tracking (Jira, Linear)
- Communication platforms (Slack, Teams)

## Keywords
Team Topologies, cognitive load, stream-aligned teams, platform teams, enabling teams, complicated-subsystem teams, team interactions, Conway's Law, Reverse Conway Maneuver, team API, Dunbar's number, flow metrics, team boundaries, cognitive load assessment, fast flow, team autonomy, organizational design, DevOps transformation