# Discovery to Plan Command

## Purpose
Transform rough discovery notes and business requirements into a structured implementation plan with properly sized tickets.

## When to Use
- After grooming/discovery sessions
- When you have business requirements but need technical plan
- Before starting implementation of new features
- When unsure how to break down large work

## Expected Output
- Clear implementation plan with phases
- Properly sized tickets (2-8 hours each)
- Dependency graph showing order of work
- Technical approach recommendations

## Time Estimate
- Simple feature: 20-30 minutes
- Complex feature: 45-60 minutes
- Multi-sprint epic: 60-90 minutes

---

## QUICK START PROMPT

```
I need to plan implementation for this work:

Business Goal: [What problem are we solving]
Current Problem: [What's wrong today]
Desired Outcome: [What success looks like]

Please help me:
1. Assess if this is suitable for AI development
2. Break down into properly sized tickets
3. Create dependency graph and sequencing
4. Identify technical approach and patterns to follow
5. Flag any risks or concerns

[Paste any discovery notes, meeting notes, or requirements here]
```

---

## DISCOVERY TEMPLATE

### Basic Information
**Epic/Ticket ID**: [JIRA epic or ticket number]
**Feature/Bug Title**: [One line description]
**Business Goal**: [Why are we doing this? What problem does it solve?]
**Stakeholders**: [Who requested this? Who will use it?]

### Problem Statement

**What's Wrong**:
[Describe the current problem in plain language]

**How to Reproduce** (if bug):
1. [Step 1]
2. [Step 2]
3. [What happens vs what should happen]

**Impact**:
- Users affected: [number/type of users]
- Frequency: [how often does this happen]
- Severity: [critical/high/medium/low]

### Desired Outcome

**Success Looks Like**:
- [ ] [User-visible outcome 1]
- [ ] [User-visible outcome 2]
- [ ] [Business metric improvement]

**Example Scenarios**:
```
GIVEN [initial state]
WHEN [action taken]
THEN [expected result]
```

### Current System Context

**Where in the Application**:
- Feature area: [e.g., "Patient registration", "Billing"]
- User interface: [e.g., "Admin panel", "API", "Background job"]
- User types: [e.g., "Admin", "Customer", "System"]

**Related Features**:
- [Features that might be affected]
- [Similar features that already exist]
- [Dependencies on other systems]

**Data Involved**:
- Type of data: [e.g., "user profiles", "transactions"]
- Volume: [e.g., "100K records", "1M requests/day"]
- Sensitivity: [e.g., "PII", "HIPAA", "Public"]

### Constraints & Requirements

**Must Have**:
- [ ] [Critical requirement 1]
- [ ] [Critical requirement 2]

**Nice to Have**:
- [ ] [Optional enhancement 1]
- [ ] [Optional enhancement 2]

**Must NOT Break**:
- [ ] [Critical system that must keep working]
- [ ] [Integration that must remain stable]
- [ ] [Performance threshold that must be maintained]

**Performance Requirements**:
- Expected load: [e.g., "100 requests/minute"]
- Response time: [e.g., "< 2 seconds"]
- Data size: [e.g., "Handle up to 10MB uploads"]

**Timeline**:
- Sprint: [Current sprint or target]
- Deadline: [Hard deadline if any]
- Blocking: [What this blocks if not done]

### Open Questions
1. [Question needing answer before implementation]
2. [Decision that needs to be made]
3. [Assumption that needs validation]

### Discovery Artifacts
- **Meeting Notes**: [Link or paste]
- **Designs**: [Figma/screenshots]
- **Slack Thread**: [Link to discussion]
- **Example Data**: [Sample inputs/outputs]

---

## AI SUITABILITY ASSESSMENT

### Quick Check (ALL must be true for full AI development)
- [ ] Success criteria is objective and measurable
- [ ] All design decisions are already made
- [ ] Work can be tested in isolation
- [ ] Limited blast radius if something goes wrong
- [ ] Clear patterns exist in codebase to follow

### Development Mode Decision

**🟢 Full AI Development** - All boxes checked
- AI can handle entire implementation
- Human reviews and approves

**🟡 Hybrid Approach** - Some boxes unchecked
- Human designs approach
- AI implements based on design
- Human handles complex logic

**🔴 Human Development** - Multiple boxes unchecked
- Requires creativity or judgment
- High risk or critical path
- No clear patterns to follow

---

## IMPLEMENTATION PLANNING GUIDE

### Step 1: Assess Scope

**Size Estimation Factors**:
- Number of services affected
- Database changes required
- API surface area changes
- UI components to modify
- Integration points
- Test coverage needed

**Complexity Indicators**:
| Factor                    | Simple (1pt) | Medium (3pt) | Complex (5pt) |
| ------------------------- | ------------ | ------------- | ------------- |
| Files to modify          | 1-3          | 4-10          | >10           |
| Services involved        | 1            | 2-3           | >3            |
| Database changes         | None         | Add columns   | Schema change |
| External dependencies    | None         | 1             | Multiple      |
| Business logic           | CRUD         | Validation    | Algorithms    |
| Testing requirements     | Basic        | Edge cases    | Integration   |

### Step 2: Decomposition Strategy

**Natural Boundaries**:
1. **Data Layer** - Database migrations, models
2. **Business Logic** - Services, calculations, rules
3. **API Layer** - Controllers, serializers, routes
4. **Background Jobs** - Async processing, scheduled tasks
5. **UI Layer** - Frontend components, views
6. **Infrastructure** - Config, deployment, monitoring

**Dependency Patterns**:
```
Foundation (Database/Models)
    ↓
Core Logic (Services/Jobs)
    ↓
API/Interface Layer
    ↓
UI/Consumer Layer
```

### Step 3: Ticket Breakdown

**Ticket Size Guidelines**:
- **Ideal**: 2-8 hours of focused work
- **Maximum**: 1-2 days (must split if larger)
- **Minimum**: 1-2 hours (batch if smaller)

**Each Ticket Must**:
- Be independently testable
- Provide value on completion
- Not break existing functionality
- Have clear acceptance criteria

### Step 4: Sequencing

**Priority Order**:
1. **Blocking Dependencies** - What others need
2. **Foundation Work** - Database, core models
3. **Core Features** - Primary functionality
4. **Enhancements** - Nice-to-haves
5. **Polish** - Cleanup, optimization

---

## PLAN OUTPUT TEMPLATE

```markdown
# Implementation Plan: [Feature Name]

## Summary
[One paragraph overview of what we're building and why]

## Suitability Assessment
**Development Mode**: [Full AI / Hybrid / Human]
**Reasoning**: [Why this mode was chosen]

## Technical Approach
**Pattern to Follow**: [Reference existing patterns]
**Architecture**: [High-level design decisions]
**Key Decisions**:
- [Decision 1 and reasoning]
- [Decision 2 and reasoning]

## Work Breakdown

### Phase 1: [Foundation - Days 1-2]
**Goal**: [What this phase accomplishes]

#### Ticket 1.1: [Database Setup]
- **Size**: 3-4 hours
- **Description**: [What needs to be done]
- **Dependencies**: None
- **Key Files**: [Specific files to modify]

#### Ticket 1.2: [Core Models]
- **Size**: 2-3 hours
- **Description**: [What needs to be done]
- **Dependencies**: Ticket 1.1
- **Key Files**: [Specific files to modify]

### Phase 2: [Core Logic - Days 3-4]
**Goal**: [What this phase accomplishes]

#### Ticket 2.1: [Business Service]
- **Size**: 4-6 hours
- **Description**: [What needs to be done]
- **Dependencies**: Phase 1 complete
- **Key Files**: [Specific files to modify]

### Phase 3: [Interface - Days 5-6]
**Goal**: [What this phase accomplishes]

#### Ticket 3.1: [API Endpoints]
- **Size**: 3-4 hours
- **Description**: [What needs to be done]
- **Dependencies**: Ticket 2.1
- **Key Files**: [Specific files to modify]

## Dependency Graph
```
Ticket 1.1 → Ticket 1.2
                ↓
           Ticket 2.1 → Ticket 2.2
                ↓           ↓
           Ticket 3.1   Ticket 3.2
```

## Risk Assessment

### Technical Risks
- **Risk**: [Potential issue]
  **Mitigation**: [How to handle]

### Implementation Risks
- **Risk**: [Potential issue]
  **Mitigation**: [How to handle]

## Success Metrics
- [ ] [Measurable outcome 1]
- [ ] [Measurable outcome 2]
- [ ] [Performance metric]

## Next Steps
1. Review and approve plan
2. Create tickets in JIRA
3. Begin with Ticket 1.1
4. Daily progress check-ins

## Open Questions Resolved
1. **Q**: [Original question]
   **A**: [Answer/decision based on investigation]
```

---

## PROMPT FOR AI PLANNING

```
I need you to create an implementation plan from these discovery notes.

Please:

1. ASSESS SUITABILITY:
   - Check if work is appropriate for AI
   - Recommend development mode (AI/Hybrid/Human)
   - Identify any red flags

2. INVESTIGATE CODEBASE:
   - Find relevant files and patterns
   - Understand current implementation
   - Identify integration points
   - Check for similar features

3. CREATE BREAKDOWN:
   - Size the total work
   - Split into 2-8 hour tickets
   - Define clear dependencies
   - Sequence for optimal flow

4. TECHNICAL APPROACH:
   - Recommend patterns to follow
   - Identify key technical decisions
   - Suggest architecture
   - Note any constraints

5. RISK ASSESSMENT:
   - Technical risks
   - Implementation risks
   - Performance concerns
   - Security considerations

6. GENERATE PLAN:
   - Complete implementation plan
   - Ticket summaries for each piece
   - Dependency graph
   - Success metrics

Discovery Information:
[PASTE DISCOVERY NOTES HERE]

Technical Context:
[ANY KNOWN CONSTRAINTS OR PREFERENCES]
```

---

## COMMON PATTERNS

### Pattern 1: CRUD Feature
```
Phase 1: Data Layer
- Migration and model (2-3h)
- Validations and associations (1-2h)

Phase 2: Business Logic
- Service layer implementation (3-4h)
- Business rules and calculations (2-3h)

Phase 3: Interface
- API endpoints (2-3h)
- Serializers and responses (1-2h)

Phase 4: Testing
- Unit tests (2-3h)
- Integration tests (1-2h)
```

### Pattern 2: Data Processing Pipeline
```
Phase 1: Infrastructure
- Queue setup and config (1-2h)
- Database tables (2-3h)

Phase 2: Import/ETL
- File parser (3-4h)
- Data transformer (2-3h)

Phase 3: Processing
- Validation service (2-3h)
- Business logic processor (3-4h)

Phase 4: Output
- Result storage (1-2h)
- Notification service (2-3h)
```

### Pattern 3: API Integration
```
Phase 1: Client Setup
- API client configuration (1-2h)
- Authentication handling (2-3h)

Phase 2: Core Integration
- Request/response handlers (3-4h)
- Error handling and retries (2-3h)

Phase 3: Data Sync
- Import service (3-4h)
- Mapping and transformation (2-3h)

Phase 4: Monitoring
- Logging and metrics (1-2h)
- Alert configuration (1-2h)
```

---

## RED FLAGS FOR PLANNING

**Stop and Escalate If**:
- No clear success criteria
- Multiple teams need coordination
- Affects payment or auth systems
- Requires architectural decisions
- Performance impact unknown
- Security implications unclear

**Get Clarification If**:
- Requirements conflict
- Multiple valid approaches exist
- Scope keeps expanding
- Dependencies are unclear
- Timeline is unrealistic

---

## TIPS FOR EFFECTIVE PLANNING

### From Discovery
- Record ALL decisions made
- Capture specific examples
- Note what's out of scope
- List assumptions explicitly

### For Tickets
- Include line numbers
- Reference existing patterns
- Provide test examples
- Define clear boundaries

### For Sequencing
- Minimize dependencies
- Enable parallel work
- Test early and often
- Plan for rollback

---

## VERSION
- **Version**: 1.0
- **Last Updated**: January 2025
- **Compatibility**: Agnostic to tech stack