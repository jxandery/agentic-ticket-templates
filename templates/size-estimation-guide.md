# Size Estimation Guide for Agentic Tickets

## Why Size Matters for AI Agents

AI agents work best with focused, atomic tasks. Too large = lost context and errors. Too small = inefficient overhead.

**Sweet Spot**: 2-8 hours of focused work per ticket

---

## Quick Size Calculator

Count these elements in your proposed work:

| Element                    | Points | Your Count | Subtotal |
| -------------------------- | ------ | ---------- | -------- |
| Files to modify            | 1 each |            |          |
| New files to create        | 2 each |            |          |
| Database migrations        | 4 each |            |          |
| API endpoints              | 3 each |            |          |
| External integrations      | 5 each |            |          |
| Complex business logic     | 4 each |            |          |
| New test files             | 2 each |            |          |
| UI components              | 3 each |            |          |
| Background jobs            | 3 each |            |          |
| **Total Points**           |        |            | ________ |

### Scoring:
- **1-8 points**: Single ticket (2-4 hours)
- **9-15 points**: Single ticket possible (4-8 hours)
- **16-25 points**: Split into 2 tickets
- **26-40 points**: Split into 3-4 tickets
- **40+ points**: This is an epic, needs breakdown

---

## Complexity Multipliers

Multiply your score if the work involves:

| Factor                           | Multiplier |
| -------------------------------- | ---------- |
| Critical user path               | 1.5x       |
| High-traffic endpoint            | 1.5x       |
| Complex state management         | 2x         |
| Multiple service coordination    | 2x         |
| Data migration (live data)       | 2x         |
| Payment/financial logic          | 2x         |
| HIPAA/compliance requirements    | 1.5x       |
| No existing patterns to follow   | 2x         |

---

## Examples

### Example 1: Simple Bug Fix
```
Task: Fix phone validation allowing invalid formats
Files to modify: 1 (validator)
New test files: 0 (updating existing)
Total: 1 point
Decision: ✅ Single ticket (2 hours)
```

### Example 2: Add Audit Logging
```
Task: Add audit logging for patient updates
Files to modify: 3 (model, controller, concern)
New files: 2 (migration, audit_service)
Database migrations: 1
New test files: 2
Total: 3 + 4 + 4 + 4 = 15 points
Decision: ⚠️ Borderline - could be single large ticket or split
```

### Example 3: New Feature
```
Task: Add appointment reminders via SMS
Files to modify: 5
New files: 4
Database migrations: 1
API endpoints: 2
External integrations: 1 (Twilio)
Background jobs: 1
New test files: 4
Total: 5 + 8 + 4 + 6 + 5 + 3 + 8 = 39 points
Decision: ❌ Split into 3-4 tickets
```

---

## Decomposition Patterns

### Pattern 1: Vertical Slice
Split by user-visible functionality:
- Ticket 1: Basic feature works end-to-end
- Ticket 2: Add validation and error handling
- Ticket 3: Add performance optimization
- Ticket 4: Add monitoring and logging

### Pattern 2: Horizontal Layers
Split by technical layer:
- Ticket 1: Database schema and models
- Ticket 2: Business logic layer
- Ticket 3: API layer
- Ticket 4: UI layer

### Pattern 3: Inside-Out
Start with core and expand:
- Ticket 1: Core algorithm/logic
- Ticket 2: Integration points
- Ticket 3: User interface
- Ticket 4: Edge cases and polish

---

## Red Flags 🚩

These indicate work is too large for single ticket:

- "Refactor the entire..."
- "Migrate all..."
- "Update every..."
- "Implement complete..."
- "Add support for..." (usually means multiple features)
- Requires coordinating across teams
- Needs architectural decisions
- Has phrases like "phase 1" or "initial"

---

## Green Flags ✅

These indicate well-sized work:

- Specific file names mentioned
- Clear before/after state
- Single responsibility
- Can be tested in isolation
- Rollback is straightforward
- One developer could do it in one sitting

---

## When in Doubt

If unsure about size:
1. **Ask Claude Code** to explore and estimate
2. **Start conservative** - better to have more small tickets
3. **Look for natural boundaries** - where you could "save progress"
4. **Consider testability** - each ticket should be verifiable
5. **Think about code review** - would this be one PR or several?

---

## Team Exercise

Try estimating these real examples:

1. "Add email validation to all user inputs"
2. "Fix the bug where appointments show wrong timezone"
3. "Implement FHIR API for patient data export"
4. "Add dark mode to the patient portal"

(Answers: 1=Epic, 2=Single, 3=Epic, 4=Epic)