# Agentic Ticket Generation Command

## Purpose
Generate AI-ready tickets with all necessary technical details, constraints, and acceptance criteria.

## When to Use
- Creating new tickets from scratch
- Converting vague requirements into actionable tickets
- Breaking down features into implementable tasks

## Expected Output
Complete ticket(s) ready for AI agent execution with specific file paths, line numbers, and test cases.

## Time Estimate
- Single ticket: 15-30 minutes
- Multi-ticket epic: 45-60 minutes

---

## QUICK START PROMPT

```
I need to create an agentic ticket for [describe the work].

Please help me:
1. Assess if this work is suitable for AI development
2. Determine if it should be one ticket or multiple
3. Generate complete agentic ticket(s) with all technical details
4. Include specific file paths, patterns, and test cases

Here's what needs to be done:
[Describe the requirement/bug/feature]

Current behavior:
[What happens now]

Desired behavior:
[What should happen]

Known constraints:
[What must not break, performance requirements, etc.]
```

---

## THE 5 C'S OF AGENTIC TICKETS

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

---

## COMPLETE TICKET TEMPLATE

```markdown
# [TICKET-ID]: [Technical description of the change]

## Summary
[One technical sentence about what code changes are needed]

## Context

### Current State
- **Location**: [Specific files with line numbers, e.g., app/services/user_service.rb:45-89]
- **Current Behavior**: [Exactly how the code works now, with code snippets]
- **Problem Statement**: [Technical description of why current implementation is insufficient]

### Technical Environment
- **Services Involved**: [List actual service classes]
- **Database Tables**: [Actual table names]
- **API Endpoints**: [Actual routes]
- **Dependencies**: [Gems, services, external APIs]

## Requirements

### Functional Requirements
1. [ ] [Specific, testable requirement with file/line reference]
2. [ ] [Another requirement with clear pass/fail criteria]
3. [ ] [Include edge cases explicitly]

Example format:
1. [ ] In `user_service.rb:123`, change validation to use RFC 5322 regex
2. [ ] Add phone_source field to users table via migration
3. [ ] Update UserSerializer to include new field in API response

### Non-Functional Requirements
- **Performance**: [Specific metrics, e.g., "Response time < 200ms"]
- **Security**: [Specific security requirements]
- **Backward Compatibility**: [What must remain unchanged]

## Implementation Constraints

### Must Follow
- [ ] Use existing pattern from [specific file:line]
- [ ] Maintain compatibility with [specific integration]
- [ ] Follow naming convention: [specific example]

### Must NOT Do
- [ ] Do not modify [specific files/systems that are off-limits]
- [ ] Do not change [existing behavior that must be preserved]
- [ ] Do not break [specific tests or contracts]

## Acceptance Criteria

### Test Coverage Required
```ruby
# Example test case structure
describe "Feature Name" do
  it "should handle normal case" do
    # Input: {"email": "user@example.com"}
    # Expected Output: {valid: true}
  end

  it "should handle edge case" do
    # Input: {"email": "invalid-email"}
    # Expected Output: {valid: false, error: "Invalid email format"}
  end
end
```

### Verification Steps
1. [ ] Run `rspec spec/services/user_service_spec.rb` - all tests pass
2. [ ] Run `rubocop app/services/user_service.rb` - no violations
3. [ ] Check performance: response time < 200ms for test payload
4. [ ] Verify backward compatibility: old API still returns same format

## Examples

### Input/Output Examples
```json
// Input Example
{
  "user_id": 123,
  "email": "new@example.com",
  "source": "admin_panel"
}

// Expected Output
{
  "success": true,
  "user": {
    "id": 123,
    "email": "new@example.com",
    "email_source": "admin_panel",
    "updated_at": "2024-01-15T10:30:00Z"
  }
}
```

### Error Handling
| Scenario                  | Expected Response                    | HTTP Status |
| ------------------------- | ------------------------------------ | ----------- |
| Invalid email format      | {"error": "Invalid email format"}   | 400         |
| User not found           | {"error": "User not found"}         | 404         |
| Unauthorized access      | {"error": "Unauthorized"}           | 401         |
| Database error           | {"error": "Service unavailable"}    | 503         |

## Code Location Guidance

### Where to Make Changes
- **Primary Implementation**: `app/services/user_service.rb:45-89`
- **Tests**: `spec/services/user_service_spec.rb`
- **API Changes**: `app/controllers/api/v1/users_controller.rb:23-45`
- **Migration**: Create new file `db/migrate/[timestamp]_add_email_source_to_users.rb`

### Reference Implementations
- Similar validation pattern: `app/validators/phone_validator.rb:12-34`
- Audit logging pattern: `app/models/concerns/auditable.rb:5-28`
- API response format: `app/serializers/base_serializer.rb:10-15`

## Definition of Done
- [ ] All functional requirements implemented
- [ ] All tests written and passing
- [ ] Code reviewed by CI/CD pipeline
- [ ] No security vulnerabilities introduced
- [ ] Documentation updated if API changed
- [ ] Performance benchmarks maintained
- [ ] Backward compatibility verified

## Notes for Agentic Execution
- Run tests after each file change
- Commit after each logical unit of work
- If migration needed, run it before modifying code
- Check for deprecation warnings in test output
```

---

## TICKET SIZING GUIDE

### Ideal Size for AI Agents
- **Sweet Spot**: 2-8 hours of focused work
- **File Changes**: 1-5 files preferred, 10 files maximum
- **Complexity**: Single responsibility, clear boundaries

### When to Split Tickets

Split when you have:
- **Multiple services** needing updates
- **Database changes** AND application changes (beyond simple field addition)
- **API changes** AND UI changes
- **More than 10 files** to modify
- **More than 8 hours** of estimated work
- **Independent features** that can be delivered separately

### Decomposition Example

**Original**: "Add audit logging for all patient data changes"

**Split into**:
1. **Ticket 1**: Add audit infrastructure (2-4 hours)
   - Create audit_logs table migration
   - Add Auditable concern
   - Set up audit service

2. **Ticket 2**: Audit patient model (3-5 hours)
   - Include Auditable in Patient model
   - Add audit triggers for CRUD operations
   - Add tests for patient auditing

3. **Ticket 3**: Audit related models (3-5 hours)
   - Add auditing to Address, Phone, Insurance models
   - Ensure referential integrity
   - Test cascade scenarios

---

## PRE-FLIGHT CHECKLIST

Before marking ticket "Ready for AI":
- [ ] **Success is measurable** - Can a computer verify completion?
- [ ] **All decisions made** - No "use your judgment" points
- [ ] **Examples provided** - Input/output samples included
- [ ] **Patterns identified** - Points to existing code to follow
- [ ] **Constraints explicit** - What NOT to change is clear
- [ ] **Tests defined** - Test cases or test structure provided
- [ ] **Dependencies listed** - All integration points identified
- [ ] **Error cases covered** - How to handle failures is specified

---

## GOOD VS BAD EXAMPLES

### ❌ Poor Ticket
```
Title: Fix user registration
Description: Users are complaining about registration.
Make it work better and add validation.
```

### ✅ Good Ticket
```markdown
Title: Fix email validation error in user registration

Context:
- Location: app/models/user.rb:45, app/controllers/users_controller.rb:123
- Current: Email validation uses basic regex /\A.+@.+\z/
- Problem: Accepts invalid emails like "user@" or "@domain"

Requirements:
1. [ ] Implement RFC 5322 compliant email validation in user.rb:45
2. [ ] Return 422 status with specific error in users_controller.rb:130
3. [ ] Maintain backward compatibility with existing 50K user records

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
- See phone validation in app/validators/phone_validator.rb:15-45
```

---

## COMMON PITFALLS TO AVOID

### 1. Implicit Knowledge
❌ "Follow our standard patterns"
✅ "Follow the factory pattern used in user_factory.rb:23-45"

### 2. Subjective Quality
❌ "Make the code clean"
✅ "Extract methods > 20 lines, max 3 parameters per method"

### 3. Open-Ended Research
❌ "Find the best solution"
✅ "Compare these 3 specific approaches: [A, B, C]"

### 4. UI/UX Decisions
❌ "Make it user-friendly"
✅ "Follow the design in Figma link: [specific link]"

---

## RED FLAG PHRASES

If you see these, add specificity or reconsider AI suitability:
- "Use your judgment"
- "Figure out the best way"
- "Make it better"
- "Optimize for [vague goal]"
- "Handle appropriately"
- "Follow best practices"
- "Make it production-ready"
- "Ensure good UX"

---

## PROMPT FOR AI TO GENERATE TICKET

```
I need you to transform this requirement into agentic developer ticket(s).

Follow these steps:

1. ASSESS SCOPE:
   - Explore the codebase to understand changes needed
   - Estimate complexity and file count
   - Determine if this should be ONE or MULTIPLE tickets

2. IF MULTIPLE TICKETS NEEDED:
   - Break into logical 2-8 hour chunks
   - Create dependency graph
   - Ensure each is independently testable
   - Generate separate ticket for each

3. FOR EACH TICKET:
   - Find specific files and line numbers
   - Identify similar patterns in codebase
   - Fill in ALL template sections
   - Create specific test cases with examples
   - Define clear constraints
   - Add code examples from existing codebase

4. VALIDATE:
   - All sections specific and measurable
   - No ambiguity remains
   - AI agent could execute autonomously
   - Properly sequenced if multiple

Business Requirement:
[PASTE REQUIREMENT HERE]

Current System Context:
[ANY KNOWN TECHNICAL DETAILS]
```

---

## VERSION
- **Version**: 1.0
- **Last Updated**: January 2025
- **Compatibility**: Rails/Ruby, adaptable to other stacks