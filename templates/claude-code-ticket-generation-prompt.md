# Claude Code Prompt for Agentic Ticket Generation

## How to Use This Prompt

1. Team completes the discovery template with business requirements
2. Copy this entire prompt
3. Add the team's discovery information at the bottom
4. Give to Claude Code to generate the complete technical ticket

---

## Prompt for Claude Code

I need you to transform business requirements into agentic developer ticket(s).

IMPORTANT: First assess if this work should be one ticket or multiple tickets based on:
- Estimated hours (>8 hours should be split)
- File count (>10 files should be split)
- Component boundaries (database, API, UI should usually be separate)
- Dependency chains (work that must be done sequentially)

Follow these steps:

### Step 1: Codebase Discovery
Please explore the codebase to understand:

1. **Locate the feature area**
   - Search for keywords from the business description
   - Find controllers, models, services involved
   - Identify the main code paths affected

2. **Analyze current implementation**
   - Read the current code to understand how it works
   - Find the specific lines that need changing
   - Note any complex logic or edge cases

3. **Find patterns to follow**
   - Look for similar features already implemented
   - Identify testing patterns in the test files
   - Find error handling patterns to reuse

4. **Check for impacts**
   - Search for code that calls the functions you'll modify
   - Look for related tests that might need updating
   - Find API consumers or dependent services

### Step 2: Technical Analysis
Based on your discovery:

1. **Map business requirements to code changes**
   - Which files need modification?
   - What new files might be needed?
   - What's the minimal change to achieve the goal?

2. **Identify technical decisions**
   - If multiple approaches exist, recommend one based on existing patterns
   - Flag any architectural concerns
   - Suggest whether this needs database changes

3. **Define boundaries**
   - What should NOT be changed?
   - What related code needs to remain compatible?
   - What's out of scope?

### Step 2.5: Decomposition Decision

If the work is too large for one ticket:
1. **Create a decomposition plan** showing:
   - How many tickets are needed
   - What each ticket will accomplish
   - Dependencies between tickets
   - Estimated time for each

2. **Show the dependency graph**:
   ```
   Ticket 1: [Foundation] → Ticket 2: [Core Logic]
                                ↓
                         Ticket 3: [API] → Ticket 4: [UI]
   ```

3. **Explain the reasoning** for this specific breakdown

### Step 3: Generate the Agentic Ticket(s)

For EACH ticket needed, create a complete specification using this structure:

```markdown
## [TICKET-ID]: [Technical description of the change]

## Summary
[One technical sentence about what code changes are needed]

## Context
### Current State
- **Location**: [Specific files with line numbers]
- **Current Behavior**: [Exactly how the code works now, with code snippets]
- **Problem Statement**: [Technical description of why current implementation is insufficient]

### Technical Environment
- **Services Involved**: [List actual service classes]
- **Database Tables**: [Actual table names]
- **API Endpoints**: [Actual routes]
- **Dependencies**: [Gems, services, external APIs]

## Requirements

### Functional Requirements
[Translate business requirements into specific code changes]
1. [ ] In `file.rb:123`, change X to Y
2. [ ] Add validation for Z in `model.rb:45`
3. [ ] Update API response in `controller.rb:67` to include field A

### Non-Functional Requirements
- **Performance**: [Specific metrics based on current performance]
- **Security**: [Specific security checks needed]
- **Backward Compatibility**: [What interfaces must remain unchanged]

## Implementation Constraints

### Must Follow
- [ ] Use existing pattern from [specific file:line]
- [ ] Maintain compatibility with [specific integration]
- [ ] Follow naming convention: [show example]

### Must NOT Do
- [ ] Do not modify [specific files that are off-limits]
- [ ] Do not change [existing behavior that must be preserved]
- [ ] Do not break [specific tests or contracts]

## Acceptance Criteria

### Test Coverage Required
[Generate actual test cases based on existing test patterns]

### Verification Steps
[Specific commands to run and expected outputs]

## Examples

### Input/Output Examples
[Create realistic examples based on actual data structures]

### Error Handling
[Based on existing error handling patterns in the codebase]

## Code Location Guidance

### Where to Make Changes
[Specific files and line numbers from your discovery]

### Reference Implementations
[Point to similar code that already exists]

## Definition of Done
[Checklist of everything that must be complete]

## Notes for Agentic Execution
[Any special instructions for the AI agent]
```

### Step 4: Answer Open Questions

For each open question from the team:
1. Investigate the codebase for evidence
2. Provide a recommendation based on existing patterns
3. List pros/cons if multiple valid options exist

### Step 5: Validate Completeness

Confirm that:
- [ ] Every business requirement maps to a technical requirement
- [ ] All file paths and line numbers are specific
- [ ] Test cases cover all acceptance criteria
- [ ] No ambiguous words like "appropriate", "better", "improve"
- [ ] An AI agent could execute this without asking questions

### Step 6: Provide Risk Assessment

Add a section noting:
- Potential risks or complications
- Parts that might need human review
- Suggested deployment strategy

---

## Team's Discovery Information:

[PASTE THE COMPLETED DISCOVERY TEMPLATE HERE]

---

## Additional Context:
- **Codebase**: Rails monolith
- **Testing**: RSpec
- **Database**: MySQL
- **Key patterns**: Look for concerns in app/models/concerns for shared behavior
- **Audit requirements**: Most data changes need audit logging

Please proceed with the codebase discovery and ticket generation.