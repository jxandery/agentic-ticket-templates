# Writing Tickets for Agentic Developer Workflows

## ⚠️ CRITICAL: First Check If Work Is Suitable for AI

**Before proceeding, consult**: [`human-vs-agentic-decision-guide.md`](human-vs-agentic-decision-guide.md)

**Quick Check** - If ANY are false, consider human development:
- [ ] Success criteria is objective and measurable
- [ ] All design decisions are already made
- [ ] Work can be tested in isolation
- [ ] Limited blast radius
- [ ] Clear patterns exist to follow

## The Collaborative Workflow

```
Light Grooming → [AI Suitable?] → Claude Code Draft → Review & Feedback → Refinement → Approval → AI Execution
     (30m)         (Decision)         (automated)         (15m)           (automated)    (5m)      (automated)
                        ↓ No
                   Human Development

Key: This is NOT a waterfall. It's an iterative loop with human checkpoints.
```

## What Makes a Ticket "Agentic-Friendly"?

Agentic developers (AI agents) excel at well-defined, deterministic tasks but struggle with ambiguity and subjective decisions. This guide helps shape tickets for maximum success through an iterative refinement process.

## Key Differences from Traditional Tickets

| Traditional Tickets                    | Agentic-Friendly Tickets                           |
| --------------------------------------- | --------------------------------------------------- |
| "Improve user experience"              | "Reduce page load time from 3s to <1s"            |
| "Fix the bug in checkout"              | "Fix null pointer exception in checkout.rb:145"   |
| "Add validation"                       | "Validate email format using RFC 5322 regex"       |
| "Make it work better"                  | "Increase success rate from 85% to 95%"           |
| "Follow best practices"                | "Follow patterns in auth_service.rb:23-45"        |

## The 5 C's of Agentic Tickets

### 1. **Clear** - No Ambiguity
❌ Bad: "Add appropriate error handling"
✅ Good: "Add try-catch blocks for DatabaseException and NetworkException, log to Sentry, return 503 status"

### 2. **Constrained** - Bounded Scope
❌ Bad: "Refactor the payment system"
✅ Good: "Extract payment validation logic from payment_controller.rb lines 45-89 into payment_validator.rb"

### 3. **Concrete** - Specific Examples
❌ Bad: "Handle edge cases"
✅ Good: "Handle these cases: null input, empty array, negative numbers, values > MAX_INT"

### 4. **Checkable** - Testable Success
❌ Bad: "Improve performance"
✅ Good: "Response time < 200ms for 95th percentile under 1000 req/sec load"

### 5. **Contextual** - Full Information
❌ Bad: "Update the API"
✅ Good: "Update /api/v1/users endpoint to include 'last_login' field, maintain backward compatibility"

## Ticket Sizing for Agents

### Ideal Size
- **Sweet Spot**: 2-8 hours of focused work
- **File Changes**: 1-5 files preferred, 10 files maximum
- **Complexity**: Single responsibility, clear boundaries

### Too Large (Split These)
- Multi-service changes
- Database migrations + API + UI changes
- Anything requiring multiple design decisions

### Too Small (Batch These)
- Single-line fixes
- Simple renaming
- Comment updates only

## Pre-Flight Checklist

Before marking a ticket as "Ready for Agentic Development":

- [ ] **Success is measurable** - Can a computer verify completion?
- [ ] **All decisions made** - No "use your judgment" points
- [ ] **Examples provided** - Input/output samples included
- [ ] **Patterns identified** - Points to existing code to follow
- [ ] **Constraints explicit** - What NOT to change is clear
- [ ] **Tests defined** - Test cases or test structure provided
- [ ] **Dependencies listed** - All integration points identified
- [ ] **Error cases covered** - How to handle failures is specified

## Common Pitfalls to Avoid

### 1. Implicit Knowledge
❌ "Follow our standard patterns"
✅ "Follow the factory pattern used in user_factory.rb"

### 2. Subjective Quality
❌ "Make the code clean"
✅ "Extract methods > 20 lines, max 3 parameters per method"

### 3. Open-Ended Research
❌ "Find the best solution"
✅ "Compare these 3 specific approaches: [A, B, C]"

### 4. UI/UX Decisions
❌ "Make it user-friendly"
✅ "Follow the design in Figma link: [specific link]"

## Example: Good vs Bad Tickets

### ❌ Poor Ticket
```
Title: Fix user registration
Description: Users are complaining about registration.
Make it work better and add validation.
```

### ✅ Good Ticket
```
Title: Fix email validation error in user registration

Context:
- Location: app/models/user.rb, app/controllers/users_controller.rb
- Current: Email validation uses basic regex /\A.+@.+\z/
- Problem: Accepts invalid emails like "user@" or "@domain"

Requirements:
1. [ ] Implement RFC 5322 compliant email validation
2. [ ] Return 422 status with error message for invalid emails
3. [ ] Maintain backward compatibility with existing user records

Constraints:
- Must NOT change existing user data
- Must NOT break existing tests
- Must follow validation pattern in app/validators/

Acceptance Criteria:
- [ ] Rejects: "user@", "@domain", "user", "user@.com"
- [ ] Accepts: "user@domain.com", "user+tag@domain.co.uk"
- [ ] All existing user_spec.rb tests pass
- [ ] New tests cover all validation cases

Reference Implementation:
- See phone validation in app/validators/phone_validator.rb
```

## Work Decomposition Guidelines

### When to Split into Multiple Tickets

Split work when you have:
- **Multiple services** that need updates
- **Database changes** AND application changes
- **API changes** AND UI changes
- **More than 10 files** to modify
- **More than 8 hours** of estimated work
- **Independent features** that can be delivered separately

### How to Decompose Large Work

1. **Identify natural boundaries**:
   - Data layer (migrations, models)
   - Business logic (services, jobs)
   - API layer (controllers, serializers)
   - UI layer (if applicable)

2. **Sequence by dependencies**:
   ```
   Ticket 1: Database migration and model updates
      ↓
   Ticket 2: Service layer implementation
      ↓
   Ticket 3: API endpoint updates
      ↓
   Ticket 4: Background job updates
   ```

3. **Each ticket must**:
   - Be independently testable
   - Provide value on its own
   - Not break existing functionality
   - Be completable in 2-8 hours

### Example Decomposition

**Original Request**: "Add audit logging for all patient data changes"

**Decomposed into**:
1. **Ticket 1**: Add audit infrastructure (2-4 hours)
   - Create audit_logs table migration
   - Add Auditable concern
   - Set up audit service

2. **Ticket 2**: Audit patient model changes (3-5 hours)
   - Include Auditable in Patient model
   - Add audit triggers for CRUD operations
   - Add tests for patient auditing

3. **Ticket 3**: Audit related models (3-5 hours)
   - Add auditing to Address, Phone, Insurance models
   - Ensure referential integrity in audit logs
   - Test cascade scenarios

4. **Ticket 4**: Add audit UI for support team (4-6 hours)
   - Create audit log viewer in admin panel
   - Add filtering and search
   - Add CSV export functionality

## Questions for Grooming

When grooming tickets for agentic workflows, the team should ask:

1. **What exactly should change?** (files, functions, behavior)
2. **How do we know it's done?** (specific tests, metrics)
3. **What patterns should be followed?** (point to examples)
4. **What edge cases exist?** (list them explicitly)
5. **What must stay the same?** (backward compatibility)
6. **Where are similar implementations?** (reference code)

## Gradual Adoption Strategy

Start with:
1. **Bug fixes** with clear reproduction steps
2. **Test additions** for existing code
3. **Refactoring** with no behavior changes
4. **Data migrations** with clear transformations

Avoid initially:
1. **Architecture decisions**
2. **New feature design**
3. **UI/UX improvements**
4. **Performance optimization** (without clear targets)

## Measuring Success

Track these metrics:
- **First-Time Success Rate**: % of tickets completed without human intervention
- **Rework Rate**: % of tickets requiring fixes after completion
- **Velocity**: Story points completed per sprint
- **Quality**: Bugs introduced per ticket

## Getting Help

- **Template**: Use `agentic-ticket-template.md`
- **Examples**: See `/templates/examples/` directory
- **Questions**: Tag Tech Lead in Jira comments
- **Feedback**: Share what works/doesn't work in retros

---
*Remember: The goal is not to replace human creativity but to augment it by automating the deterministic parts of development.*