# Discovery to Agentic Ticket Template

## Purpose
This template helps teams capture initial requirements during lightweight grooming sessions. Claude Code will transform these into draft agentic tickets for team review and refinement.

---

## PART 1: Initial Requirements Gathering
*Fill this out during initial grooming - doesn't need to be complete*

### Basic Information
**Epic/Ticket ID**: [JIRA epic or ticket number]
**Feature/Bug Title**: [One line description]
**Business Goal**: [Why are we doing this? What problem does it solve?]

### Agentic Suitability Check
**Quick Assessment** (If NO to any, see `human-vs-agentic-decision-guide.md`):
- [ ] Success criteria is objective and measurable
- [ ] Design decisions are already made (no "figure out the best way")
- [ ] Can be tested in isolation
- [ ] Limited blast radius (won't break critical systems)
- [ ] Clear patterns exist in codebase to follow

**Development Mode**:
- [ ] Full Agentic (all boxes checked above)
- [ ] Human Required (failed assessment)
- [ ] Hybrid (human design → AI implementation)
- [ ] Needs Discussion (unclear, revisit in grooming)

### Scope Assessment
**Estimated Size**:
- [ ] Small (few hours - single ticket)
- [ ] Medium (1-2 days - possibly multiple tickets)
- [ ] Large (3+ days - definitely needs breakdown)
- [ ] Unknown (need Claude Code to assess)

**If Large - Suggested Phases** (optional):
1. [Phase 1 - e.g., "Database changes"]
2. [Phase 2 - e.g., "API updates"]
3. [Phase 3 - e.g., "UI changes"]

### The Problem
**What's Wrong**:
[Describe the current problem in plain language]

**How to Reproduce** (if bug):
1. [Step 1]
2. [Step 2]
3. [What happens vs what should happen]

**Who Reported It**: [Customer, internal team, monitoring alert]

### Desired Outcome
**What Success Looks Like**:
- [ ] [User-visible outcome 1]
- [ ] [User-visible outcome 2]
- [ ] [Business metric or goal]

**Example Scenario**:
```
GIVEN [initial state]
WHEN [action taken]
THEN [expected result]
```

### Known Information
**Where in the App**:
- Feature area: [e.g., "Patient registration", "Appointment scheduling"]
- User interface: [e.g., "Admin panel", "Patient portal", "API"]
- User type: [e.g., "Care coordinator", "Patient", "Provider"]

**Related Features**:
- [Features that might be affected]
- [Similar features that already exist]

**Data Involved**:
- Type of data: [e.g., "patient phone numbers", "appointment times"]
- Sensitive data?: [Yes/No - HIPAA, PII considerations]

### Constraints & Concerns
**What Must NOT Break**:
- [ ] [Critical feature that must keep working]
- [ ] [Integration that must remain stable]

**Performance Requirements**:
- Expected load: [e.g., "100 requests/minute", "2M records"]
- Response time: [e.g., "must be under 2 seconds", "not critical"]

**Timeline**:
- Sprint: [Current sprint or target]
- Blocking anything?: [Yes/No - what]

### Discovery Artifacts
**Meeting Notes**: [Link to notes doc]
**Loom Video**: [Link to recording if available]
**Slack Thread**: [Link to discussion]
**Screenshots/Designs**: [Links or attach]

### Open Questions
1. [Question that needs answering]
2. [Decision that needs to be made]
3. [Assumption that needs validation]

### Team Notes
[Any other context, gotchas, or helpful information]

---

## PART 2: Instructions for Claude Code

Copy everything above and give it to Claude Code with these instructions:

```
I need you to transform this discovery information into agentic ticket(s). Please:

1. FIRST - Assess the scope:
   - Explore the codebase to understand the full extent of changes needed
   - Estimate the complexity and interconnectedness
   - Determine if this should be ONE ticket or MULTIPLE tickets

2. IF this needs multiple tickets:
   - Break down the work into logical, atomic chunks
   - Each ticket should be 2-8 hours of work
   - Create a dependency graph showing the order
   - Ensure each ticket can be tested independently
   - Generate a separate agentic ticket for each piece

3. FOR EACH ticket you create:
   - Find the specific files and code locations involved
   - Identify similar patterns already in the codebase
   - Fill in all technical details (file paths, line numbers)
   - Create specific test cases with examples
   - Define clear constraints and boundaries
   - Add code examples from the existing codebase
   - Specify exact acceptance criteria

4. ALSO - Help answer any open questions by:
   - Investigating the codebase for patterns
   - Suggesting technical approaches based on existing code
   - Identifying potential risks or impacts

5. FINALLY - Validate each ticket is ready by:
   - Confirming all sections are specific and measurable
   - Ensuring no ambiguity remains
   - Checking that an AI agent could execute this autonomously
   - Verifying tickets are properly sequenced if multiple

Here is our discovery information:
[PASTE PART 1 HERE]
```

---

## PART 3: Review & Iteration Process

After Claude Code generates the agentic ticket(s):

### Team Review Checklist
- [ ] **Scope Correct**: Does this match what we intended?
- [ ] **Missing Requirements**: Anything important left out?
- [ ] **Too Detailed**: Any decisions Claude Code made that we disagree with?
- [ ] **Dependencies**: Are the ticket dependencies correct?
- [ ] **Risks**: Any risks or concerns not addressed?
- [ ] **Size**: Are tickets appropriately sized (2-8 hours)?

### Providing Feedback to Claude Code

```
The generated ticket looks good, but please adjust:

1. [Specific change needed]
2. [Another adjustment]
3. [Clarification required]

Also, [any additional context or constraints we forgot to mention]
```

### Common Refinements
- "This ticket is too large, please split the API changes from the database changes"
- "We need to maintain compatibility with [specific system]"
- "Add a feature flag to allow gradual rollout"
- "The test cases should also cover [specific edge case]"
- "This should follow the pattern in [different file] instead"

---

## Tips for Effective Discovery

### During Grooming Sessions
- **Record decisions**: Even small ones matter for agents
- **Capture examples**: Real data examples help immensely
- **Note boundaries**: What's in scope vs out of scope
- **List assumptions**: Make implicit knowledge explicit

### Questions to Ask
1. "Can you show me where this happens in the app?"
2. "What's an example of good vs bad data?"
3. "What other features work similarly?"
4. "What absolutely cannot break?"
5. "How do we know it's working correctly?"

### Red Flags to Address
- "Make it better" → Define "better" with metrics
- "Fix the issue" → What specifically is broken?
- "Like feature X" → What specific aspects of X?
- "Use best practices" → Which specific practices?

---

## Example Usage

### Team Fills Out:
```markdown
**Ticket ID**: CM-10579
**Feature/Bug Title**: Phone numbers getting overwritten incorrectly
**Business Goal**: Prevent patient phone numbers from being lost during imports

**What's Wrong**:
When we import patient data from HealthSystem XYZ, it overwrites existing phone numbers even when the imported ones are blank

**Desired Outcome**:
- [ ] Blank phone numbers in imports don't overwrite existing valid numbers
- [ ] We can track where each phone number came from
- [ ] Support team can see in audit log why a phone changed

**Where in the App**:
- Feature area: Patient data import
- User interface: Automated background job
- User type: System/automated

[etc...]
```

### Claude Code Responds With:
```markdown
I'll explore the codebase to transform this into an agentic ticket.

[Searches for import code, patient models, phone number handling...]

Based on my investigation, here's the complete agentic ticket:

## CM-10579: Prevent phone number overwrites during patient import

### Context
- **Location**: app/jobs/patient_import_job.rb:147, app/models/patient.rb:89
- **Current Behavior**: Import unconditionally calls patient.update(phone: row['phone'])
- **Problem**: Overwrites valid numbers with blank values

### Requirements
1. [ ] Modify patient_import_job.rb:147 to check for blank values
2. [ ] Add phone_number_source enum to track origin
[etc... fully detailed technical specification]
```