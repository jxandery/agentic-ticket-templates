# Human vs Agentic Development Decision Guide

## The Fundamental Question
**Not "Can an AI do this?" but "Should an AI do this?"**

Just because something CAN be automated doesn't mean it SHOULD be. This guide helps identify work that belongs with human developers.

---

## 🚨 Hard Stop: Requires Human Development

These characteristics indicate work that should NOT be attempted with agentic workflows:

### 1. Creative Problem Solving Required
**Indicators**:
- "We need a novel approach to..."
- "Figure out how to..."
- "Design a solution for..."
- No existing patterns in codebase
- Greenfield architecture decisions

**Example**: "Design a caching strategy for our new microservice"

### 2. High Stakeholder Interaction
**Indicators**:
- Requires multiple rounds of user feedback
- Needs iterative UI/UX refinement
- Involves negotiating requirements
- "Work with the team to determine..."

**Example**: "Build admin dashboard with iterative feedback from ops team"

### 3. Complex State Management
**Indicators**:
- Distributed transaction coordination
- Multi-service orchestration with rollback
- Complex concurrency issues
- Race condition debugging

**Example**: "Implement distributed saga pattern for order processing"

### 4. Critical Business Logic
**Indicators**:
- Payment processing core logic
- Security/authentication mechanisms
- Regulatory compliance implementation
- Core algorithm changes

**Example**: "Rewrite billing calculation engine"

### 5. Exploratory/Research Work
**Indicators**:
- "Investigate why..."
- "Find the root cause of..."
- Performance optimization without clear target
- Debugging intermittent issues

**Example**: "Figure out why system slows down on Tuesdays"

---

## 🟡 Caution Zone: Probably Human

These require careful consideration - default to human unless very well-bounded:

### 1. Cross-Team Dependencies
**Risk**: Coordination complexity
**Consider Human When**:
- Multiple teams must align
- API contracts being negotiated
- Shared library modifications

**Mitigation**: If attempting with AI, get pre-approval from all teams on interfaces

### 2. Data Migration with Business Logic
**Risk**: Data corruption, business rule violations
**Consider Human When**:
- Complex transformation rules
- Ambiguous data mapping
- Historical data cleanup

**Mitigation**: Human designs transformation rules, AI implements with strict validation

### 3. Performance Optimization
**Risk**: Premature optimization, unexpected side effects
**Consider Human When**:
- No clear performance target
- Requires profiling and analysis
- Architectural changes needed

**Mitigation**: Only use AI when target is specific (e.g., "reduce query time from 3s to <500ms")

### 4. Legacy System Integration
**Risk**: Unknown unknowns, undocumented behavior
**Consider Human When**:
- No documentation available
- Reverse engineering required
- Multiple integration patterns

**Mitigation**: Human does discovery, AI implements well-defined integration

---

## ✅ Green Zone: Good for Agentic

These characteristics indicate work well-suited for AI agents:

### 1. Pattern Implementation
- Following established patterns
- CRUD operations
- Standard API endpoints
- Boilerplate code

### 2. Mechanical Transformations
- Data format conversions
- Adding logging/monitoring
- Updating dependencies
- Renaming/refactoring

### 3. Test Coverage
- Adding missing tests
- Test data generation
- Regression test creation
- Coverage improvement

### 4. Documentation
- API documentation
- Code comments
- README updates
- Migration guides

### 5. Bug Fixes (Well-Defined)
- Clear reproduction steps
- Obvious fix location
- Isolated impact
- Good test coverage exists

---

## Decision Framework

### The 5-Question Filter

Ask these questions in order. Any "No" → Consider human development:

1. **Is the success criteria objective and measurable?**
   - ❌ "Make it better" → Human
   - ✅ "Reduce response time to <200ms" → Agentic

2. **Are all design decisions already made?**
   - ❌ "Choose the best approach" → Human
   - ✅ "Use Repository pattern like in UserService" → Agentic

3. **Can this be tested in isolation?**
   - ❌ "Requires full production environment" → Human
   - ✅ "Can verify with unit tests" → Agentic

4. **Is the blast radius contained?**
   - ❌ "Could affect multiple critical systems" → Human
   - ✅ "Only touches one service" → Agentic

5. **Would a junior developer succeed with clear instructions?**
   - ❌ "Needs senior judgment calls" → Human
   - ✅ "Follow the steps" → Agentic

---

## Complexity Scoring Matrix

Rate each factor 1-5 (1=Simple, 5=Complex):

| Factor                      | Score | Weight | Total |
| --------------------------- | ----- | ------ | ----- |
| Business Logic Complexity   |       | x3     |       |
| Integration Points          |       | x2     |       |
| Data Sensitivity           |       | x3     |       |
| User Experience Impact     |       | x2     |       |
| Debugging Difficulty       |       | x2     |       |
| Rollback Complexity        |       | x2     |       |
| **Total Score**            |       |        |       |

### Thresholds:
- **< 30**: Good for agentic
- **30-50**: Evaluate carefully, add constraints
- **> 50**: Human development recommended

---

## Anti-Patterns to Avoid

### 🚫 Never Use Agentic For:

1. **"Figure It Out" Tasks**
   - ❌ "Make the API more RESTful"
   - ❌ "Improve the database schema"
   - ❌ "Optimize the algorithm"

2. **Ambiguous Success**
   - ❌ "Fix the performance issues"
   - ❌ "Make it more user-friendly"
   - ❌ "Clean up the code"

3. **Critical Path Changes**
   - ❌ Core authentication flow
   - ❌ Payment processing pipeline
   - ❌ Data privacy controls

4. **Unbounded Scope**
   - ❌ "Refactor the service"
   - ❌ "Modernize the codebase"
   - ❌ "Implement best practices"

---

## Hybrid Approach Patterns

### Pattern 1: Human Design, AI Implementation
**When**: Complex logic but clear specification
**Example**:
- Human: Designs state machine with all transitions
- AI: Implements the state machine following the design

### Pattern 2: AI Scaffold, Human Refinement
**When**: Standard structure with custom business logic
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

## Red Flags in Tickets

If you see these phrases, strongly consider human development:

- "Use your judgment"
- "Figure out the best way"
- "Coordinate with the team"
- "Iterate based on feedback"
- "Optimize for [vague goal]"
- "Handle edge cases appropriately"
- "Make it production-ready"
- "Follow best practices"
- "Ensure good UX"
- "Make it scalable"

---

## Team Communication Template

When routing to human development:

```markdown
## Routing Decision: Human Development

**Ticket**: [TICKET-ID]
**Decision**: Requires human developer

**Reasoning**:
- [ ] Creative problem solving needed
- [ ] High stakeholder interaction
- [ ] Complex state management
- [ ] Critical business logic
- [ ] Exploratory work
- [ ] Other: [specify]

**Specific Concerns**:
[What makes this unsuitable for agentic development]

**Suggested Approach**:
[How a human developer should tackle this]

**Potential for Future Automation**:
[Which parts might be agentic after human solves core problem]
```

---

## Success Metrics

Track these to refine your decision-making:

| Metric | Target | Indicates |
| ------ | ------ | --------- |
| AI Task Success Rate | >90% | Good task selection |
| Human Intervention Rate | <10% | Proper boundaries |
| Rework Rate | <5% | Clear specifications |
| Completion Time vs Estimate | ±20% | Accurate sizing |
| Rollback Frequency | <2% | Appropriate risk assessment |

---

## The Golden Rule

**When in doubt, choose human development.**

It's better to miss an automation opportunity than to waste time on failed agentic attempts or, worse, introduce bugs in critical systems.

Remember: The goal isn't to maximize AI usage - it's to maximize overall development velocity and quality.