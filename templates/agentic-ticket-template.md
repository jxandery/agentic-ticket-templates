# Agentic Developer Workflow - Ticket Template

## Summary
[One-line description of what needs to be accomplished]

## Context
### Current State
- **Location**: [Specific files/modules/services affected]
- **Current Behavior**: [How the system currently works]
- **Problem Statement**: [What specific issue this solves]

### Technical Environment
- **Services Involved**: [List all services/systems]
- **Database Tables**: [Specific tables if applicable]
- **API Endpoints**: [Relevant endpoints]
- **Dependencies**: [External services, libraries, etc.]

## Requirements

### Functional Requirements
1. [ ] [Specific, testable requirement]
2. [ ] [Another requirement with clear pass/fail criteria]
3. [ ] [Include edge cases explicitly]

### Non-Functional Requirements
- **Performance**: [Specific metrics, e.g., "Response time < 200ms"]
- **Security**: [Specific security requirements]
- **Backward Compatibility**: [What must remain unchanged]

## Implementation Constraints

### Must Follow
- [ ] Use existing patterns in [specify location]
- [ ] Maintain compatibility with [specify system]
- [ ] Follow naming conventions: [specify]

### Must NOT Do
- [ ] Do not modify [specific files/systems]
- [ ] Do not introduce new dependencies without approval
- [ ] Do not break existing tests

## Acceptance Criteria

### Test Coverage Required
```ruby
# Example test case structure
describe "Feature Name" do
  it "should handle normal case" do
    # Input: [specific input]
    # Expected Output: [specific output]
  end

  it "should handle edge case" do
    # Input: [edge case input]
    # Expected Output: [expected behavior]
  end
end
```

### Verification Steps
1. [ ] All existing tests pass
2. [ ] New tests cover all acceptance criteria
3. [ ] No performance regression (specify how to measure)
4. [ ] Code follows existing patterns in codebase

## Examples

### Input/Output Examples
```json
// Input Example
{
  "field1": "value1",
  "field2": "value2"
}

// Expected Output
{
  "result": "processed_value",
  "status": "success"
}
```

### Error Handling
| Scenario                  | Expected Response           | HTTP Status |
| ------------------------- | --------------------------- | ----------- |
| Invalid input format      | {"error": "Invalid format"} | 400         |
| Resource not found        | {"error": "Not found"}      | 404         |
| Unauthorized access       | {"error": "Unauthorized"}   | 401         |

## Code Location Guidance

### Where to Make Changes
- **Primary Implementation**: `app/services/[specific_service].rb`
- **Tests**: `spec/services/[specific_service]_spec.rb`
- **API Changes**: `app/controllers/api/v1/[controller].rb`

### Reference Implementations
- Similar pattern exists in: `[file:line_number]`
- Follow conventions from: `[file:line_number]`

## Definition of Done
- [ ] All acceptance criteria met
- [ ] Tests written and passing
- [ ] Code reviewed by CI/CD pipeline
- [ ] No security vulnerabilities introduced
- [ ] Documentation updated if needed
- [ ] Performance benchmarks maintained

## Notes for Agentic Execution
- **Atomic Commits**: Each logical change should be a separate commit
- **Self-Testing**: Run tests after each change
- **Incremental Progress**: Build and test incrementally
- **Explicit Logging**: Add clear logging for debugging

---
**Template Version**: 1.0
**Last Updated**: January 2025
**For Questions**: Contact Tech Lead