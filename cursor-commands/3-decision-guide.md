# AI vs Human Decision Guide

## Purpose
Quickly determine whether a piece of work should be done by an AI agent or human developer.

## When to Use
- Before creating any ticket
- During grooming sessions
- When receiving new requirements
- When work seems ambiguous

## Expected Output
- Clear decision: AI, Human, or Hybrid
- Reasoning for the decision
- Specific concerns or risks
- Mitigation strategies if applicable

## Time Estimate
- Quick assessment: 2-5 minutes
- Detailed analysis: 10-15 minutes

---

## QUICK DECISION PROMPT

```
Should this work be done by AI or human?

Work Description:
[Describe what needs to be done]

Please assess using the 5-question filter and complexity scoring.
Provide clear recommendation with reasoning.
```

---

## THE 5-QUESTION FILTER

**Ask in order. ANY "No" → Consider human development**

### 1. Is the success criteria objective and measurable?
- ❌ "Make it better" → **HUMAN**
- ✅ "Reduce response time to <200ms" → AI OK

### 2. Are all design decisions already made?
- ❌ "Choose the best approach" → **HUMAN**
- ✅ "Use Repository pattern like in UserService" → AI OK

### 3. Can this be tested in isolation?
- ❌ "Requires full production environment" → **HUMAN**
- ✅ "Can verify with unit tests" → AI OK

### 4. Is the blast radius contained?
- ❌ "Could affect multiple critical systems" → **HUMAN**
- ✅ "Only touches one service" → AI OK

### 5. Would a junior developer succeed with clear instructions?
- ❌ "Needs senior judgment calls" → **HUMAN**
- ✅ "Follow the steps" → AI OK

---

## 🚨 HARD STOP - REQUIRES HUMAN

**Do NOT attempt with AI if work involves:**

### Creative Problem Solving
- "Figure out how to..."
- "Design a solution for..."
- "We need a novel approach..."
- No existing patterns to follow
- Greenfield architecture

**Example**: "Design a caching strategy for our new microservice"

### High Stakeholder Interaction
- Multiple rounds of feedback needed
- Iterative UI/UX refinement
- Requirements negotiation
- "Work with the team to..."

**Example**: "Build dashboard with iterative feedback from ops team"

### Complex State Management
- Distributed transactions
- Multi-service orchestration
- Complex concurrency issues
- Race condition debugging

**Example**: "Implement distributed saga pattern for order processing"

### Critical Business Logic
- Payment processing core
- Security/authentication
- Regulatory compliance
- Core algorithms

**Example**: "Rewrite billing calculation engine"

### Exploratory/Research Work
- "Investigate why..."
- "Find root cause of..."
- Performance optimization (no target)
- Debugging intermittent issues

**Example**: "Figure out why system slows down on Tuesdays"

---

## 🟡 CAUTION ZONE - PROBABLY HUMAN

**Default to human unless very well-bounded:**

### Cross-Team Dependencies
**Risk**: Coordination complexity
**When Human**:
- Multiple teams must align
- API contracts being negotiated
- Shared library modifications

**Mitigation for AI**: Get pre-approval from all teams on interfaces

### Data Migration with Business Logic
**Risk**: Data corruption, rule violations
**When Human**:
- Complex transformation rules
- Ambiguous data mapping
- Historical data cleanup

**Mitigation for AI**: Human designs rules, AI implements with validation

### Performance Optimization
**Risk**: Premature optimization, side effects
**When Human**:
- No clear performance target
- Requires profiling/analysis
- Architectural changes

**Mitigation for AI**: Only when target is specific (e.g., "reduce from 3s to <500ms")

### Legacy System Integration
**Risk**: Unknown unknowns
**When Human**:
- No documentation
- Reverse engineering required
- Multiple integration patterns

**Mitigation for AI**: Human does discovery, AI implements defined integration

---

## ✅ GREEN ZONE - GOOD FOR AI

**Well-suited for AI agents:**

### Pattern Implementation
✅ Following established patterns
✅ CRUD operations
✅ Standard API endpoints
✅ Boilerplate code
✅ Repetitive transformations

### Mechanical Changes
✅ Data format conversions
✅ Adding logging/monitoring
✅ Dependency updates
✅ Renaming/refactoring
✅ Adding fields to existing flows

### Test Coverage
✅ Adding missing tests
✅ Test data generation
✅ Regression test creation
✅ Coverage improvement
✅ Test refactoring

### Documentation
✅ API documentation
✅ Code comments
✅ README updates
✅ Migration guides
✅ Inline documentation

### Well-Defined Bugs
✅ Clear reproduction steps
✅ Obvious fix location
✅ Isolated impact
✅ Good test coverage exists
✅ Single responsibility fix

---

## COMPLEXITY SCORING MATRIX

**Rate each factor 1-5 (1=Simple, 5=Complex)**

| Factor                          | Score | Weight | Total |
| ------------------------------- | ----- | ------ | ----- |
| Business Logic Complexity       | ___   | x3     | ___   |
| Integration Points              | ___   | x2     | ___   |
| Data Sensitivity                | ___   | x3     | ___   |
| User Experience Impact          | ___   | x2     | ___   |
| Debugging Difficulty            | ___   | x2     | ___   |
| Rollback Complexity             | ___   | x2     | ___   |
| **TOTAL SCORE**                |       |        | ___   |

### Score Interpretation:
- **< 30**: ✅ Good for AI
- **30-50**: 🟡 Evaluate carefully, add constraints
- **> 50**: 🔴 Human development recommended

---

## HYBRID APPROACH PATTERNS

### Pattern 1: Human Design → AI Implementation
**When**: Complex logic but clear specification
**Example**:
- Human: Designs state machine with all transitions
- AI: Implements the state machine code

### Pattern 2: AI Scaffold → Human Refinement
**When**: Standard structure with custom logic
**Example**:
- AI: Creates CRUD API with standard patterns
- Human: Adds complex validation and business rules

### Pattern 3: Parallel Development
**When**: Clear interface boundaries
**Example**:
- AI: Implements data access layer
- Human: Implements business logic layer
- Meet at defined interfaces

### Pattern 4: Progressive Handoff
**When**: Decreasing complexity
**Example**:
- Human: Solves core algorithm
- AI: Adds error handling
- AI: Adds logging
- AI: Adds tests

---

## RED FLAG PHRASES

**If you see these → Strongly consider HUMAN:**

- "Use your judgment"
- "Figure out the best way"
- "Coordinate with the team"
- "Iterate based on feedback"
- "Optimize for..." (vague goal)
- "Handle edge cases appropriately"
- "Make it production-ready"
- "Follow best practices"
- "Ensure good UX"
- "Make it scalable"
- "Improve the architecture"
- "Refactor for maintainability"

---

## QUICK REFERENCE TABLE

| Work Type                       | AI | Human | Notes |
| ------------------------------- | -- | ----- | ----- |
| Add CRUD endpoint              | ✅ |       | Clear patterns exist |
| Fix specific bug               | ✅ |       | With clear reproduction |
| Add logging                    | ✅ |       | Mechanical change |
| Write tests                    | ✅ |       | For existing code |
| Update documentation           | ✅ |       | Based on code |
| Design new feature             |    | ✅     | Requires creativity |
| Debug intermittent issue       |    | ✅     | Requires investigation |
| Optimize performance           | 🟡 | 🟡     | Depends on specificity |
| Refactor architecture          |    | ✅     | Requires judgment |
| Handle security                |    | ✅     | Too critical |
| UI/UX improvements             |    | ✅     | Subjective |
| Integration with legacy        | 🟡 | 🟡     | Depends on documentation |
| Data migration                 | 🟡 | 🟡     | Depends on complexity |
| Add feature flag               | ✅ |       | Following pattern |
| Create new microservice        |    | ✅     | Architecture decision |

---

## DECISION COMMUNICATION TEMPLATE

```markdown
## Work Assessment: [Ticket/Feature Name]

### Decision: [AI / Human / Hybrid]

### 5-Question Filter Results:
1. Objective success criteria? [Yes/No]
2. Design decisions made? [Yes/No]
3. Testable in isolation? [Yes/No]
4. Contained blast radius? [Yes/No]
5. Junior dev could do it? [Yes/No]

### Complexity Score: [Number]
- Business Logic: [1-5]
- Integration Points: [1-5]
- Data Sensitivity: [1-5]
- UX Impact: [1-5]
- Debug Difficulty: [1-5]
- Rollback Complexity: [1-5]

### Primary Concerns:
- [Concern 1]
- [Concern 2]

### Recommendation:
[Specific recommendation with reasoning]

### If Proceeding with AI:
- [Constraint to add]
- [Risk to monitor]
- [Validation needed]

### If Requiring Human:
- [What makes this unsuitable]
- [What human should focus on]
- [Potential AI work after human completes core]
```

---

## ESCALATION TRIGGERS

**Stop and get human input when:**

1. **Scope Creep**
   - Requirements keep changing
   - "Just one more thing..."
   - Discovered complexity

2. **Technical Surprises**
   - Undocumented behavior
   - Hidden dependencies
   - Performance issues

3. **Risk Indicators**
   - Affects authentication
   - Touches payment flow
   - Modifies critical path
   - Changes data model significantly

4. **Ambiguity**
   - Multiple valid interpretations
   - Conflicting requirements
   - Unclear acceptance criteria

---

## COMMON MISTAKES TO AVOID

### Don't Assume AI Can:
- Make subjective decisions
- Understand implicit requirements
- Handle unprecedented situations
- Debug complex issues
- Navigate political considerations

### Don't Underestimate:
- Integration complexity
- Edge case handling
- Performance implications
- Security requirements
- User experience nuance

### Don't Forget to Consider:
- Rollback strategy
- Monitoring needs
- Documentation updates
- Team dependencies
- Deployment complexity

---

## THE GOLDEN RULE

> **When in doubt, choose human development.**

Better to miss an automation opportunity than to:
- Waste time on failed AI attempts
- Introduce bugs in critical systems
- Create technical debt
- Frustrate the team

**Remember**: The goal isn't maximum AI usage - it's maximum development velocity and quality.

---

## QUICK DECISION FLOWCHART

```
Start
  ↓
[Clear, measurable success?] → No → HUMAN
  ↓ Yes
[All decisions made?] → No → HUMAN
  ↓ Yes
[Testable in isolation?] → No → HUMAN
  ↓ Yes
[Contained impact?] → No → HUMAN
  ↓ Yes
[Complexity Score < 30?] → No → HUMAN*
  ↓ Yes
AI SUITABLE

* Score 30-50: Add constraints and proceed carefully
* Score > 50: Strong human recommendation
```

---

## VERSION
- **Version**: 1.0
- **Last Updated**: January 2025
- **Review Frequency**: After every 10 decisions to refine thresholds