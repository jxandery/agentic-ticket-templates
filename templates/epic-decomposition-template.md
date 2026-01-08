# Epic Decomposition Template

## When to Use This Template
Use this when initial discovery reveals the work is too large for a single agentic ticket (>8 hours or >10 files).

---

## Epic Information
**Epic ID**: [JIRA Epic ID]
**Epic Title**: [High-level feature name]
**Business Value**: [Why this matters]
**Target Completion**: [Sprint/Quarter]

## High-Level Scope
**What we're building**:
[2-3 sentence description]

**Success Criteria**:
- [ ] [Business outcome 1]
- [ ] [Business outcome 2]
- [ ] [Technical outcome]

## Initial Size Assessment

### Complexity Indicators
Check all that apply:
- [ ] Requires database schema changes
- [ ] Touches multiple services (>3)
- [ ] Needs new API endpoints
- [ ] Includes UI changes
- [ ] Requires data migration
- [ ] Impacts critical user path
- [ ] Has performance requirements
- [ ] Needs new background jobs
- [ ] Requires external integrations

### Estimated Total Effort
- [ ] Small Epic (2-3 tickets, 1-2 days)
- [ ] Medium Epic (4-6 tickets, 3-5 days)
- [ ] Large Epic (7-10 tickets, 1-2 weeks)
- [ ] Very Large (>10 tickets, needs further breakdown)

## Proposed Ticket Breakdown

### Phase 1: Foundation
**Purpose**: Set up core infrastructure without breaking existing functionality

| Ticket | Title | Description | Size | Dependencies |
| ------ | ----- | ----------- | ---- | ------------ |
| 1.1    | [Database changes] | [What tables/columns] | 2-4h | None |
| 1.2    | [Core models] | [What models/validations] | 3-5h | 1.1 |

### Phase 2: Implementation
**Purpose**: Build the main functionality

| Ticket | Title | Description | Size | Dependencies |
| ------ | ----- | ----------- | ---- | ------------ |
| 2.1    | [Service layer] | [Core business logic] | 4-6h | 1.2 |
| 2.2    | [API endpoints] | [What endpoints] | 3-5h | 2.1 |
| 2.3    | [Background jobs] | [What async work] | 3-5h | 2.1 |

### Phase 3: Integration
**Purpose**: Connect to existing systems

| Ticket | Title | Description | Size | Dependencies |
| ------ | ----- | ----------- | ---- | ------------ |
| 3.1    | [External integrations] | [What systems] | 4-6h | 2.2 |
| 3.2    | [Event publishing] | [What events] | 2-3h | 2.2 |

### Phase 4: Polish
**Purpose**: Observability and edge cases

| Ticket | Title | Description | Size | Dependencies |
| ------ | ----- | ----------- | ---- | ------------ |
| 4.1    | [Monitoring/Logging] | [Metrics, alerts] | 2-3h | All above |
| 4.2    | [Edge cases] | [Error handling] | 3-4h | All above |

## Dependency Graph
```
1.1 (Database)
    ↓
1.2 (Models)
    ↓
    ├── 2.1 (Service) → 2.3 (Jobs)
    ↓                     ↓
    └── 2.2 (API) ────────┤
            ↓             ↓
        3.1 (External) 3.2 (Events)
                ↓         ↓
                └─────┬───┘
                      ↓
                4.1 (Monitoring)
                4.2 (Edge Cases)
```

## Risk Mitigation

### Rollback Strategy
Each ticket must:
- [ ] Be behind a feature flag if user-facing
- [ ] Not break existing functionality
- [ ] Be revertible independently

### Testing Strategy
- [ ] Each ticket includes its own tests
- [ ] Integration tests added in final tickets
- [ ] Performance tests for critical paths

## Instructions for Claude Code

Give this to Claude Code with:

```
Please review this epic breakdown and:

1. VALIDATE the decomposition:
   - Check if tickets are properly sized (2-8 hours each)
   - Verify dependencies make sense
   - Identify any missing tickets

2. EXPLORE the codebase to:
   - Confirm the proposed structure aligns with existing patterns
   - Identify specific files/locations for each ticket
   - Find potential conflicts or risks

3. GENERATE individual agentic tickets:
   - Create a complete agentic ticket for each item in the breakdown
   - Include specific file paths and line numbers
   - Add test specifications
   - Note dependencies clearly

4. SUGGEST optimizations:
   - Can any tickets be combined without exceeding 8 hours?
   - Can any tickets be further split for better isolation?
   - Is the sequencing optimal?

Here's our epic breakdown:
[PASTE THE FILLED TEMPLATE]
```

## Team Checklist

Before sending to Claude Code:
- [ ] All team members agree on the business requirements
- [ ] Success criteria are measurable
- [ ] Dependencies between components are understood
- [ ] Risk areas are identified
- [ ] Rollback strategy is clear

## Notes
- If epic is >10 tickets, consider breaking into multiple epics
- Each ticket should deliver value (even if just to developers)
- Front-load risky tickets to fail fast
- Keep UI changes in separate tickets from API changes