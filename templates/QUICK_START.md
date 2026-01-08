# Quick Start: Creating Agentic Tickets

## The Actual Workflow

### Real Process Flow
```
1. Initial Requirements (Team Grooming - Light Touch)
        ↓
   [Decision: Is this suitable for agentic?]
        ↓ Yes                    ↓ No
2. Claude Code Creates      Route to Human Dev
   Agentic Ticket(s)             ↓
        ↓                    Use human-vs-agentic
3. Human Review & Feedback   decision-guide.md
        ↓
4. Claude Code Refines Based on Feedback
        ↓
5. Final Human Approval
        ↓
6. AI Agent Execution
```

### Key Points
- **Initial grooming is lightweight** - just enough to capture intent and constraints
- **Humans review and refine** - multiple touchpoints before execution
- **Iterative improvement** - tickets get better through feedback loops
- **Final approval required** - humans gate the AI agent execution

---

## Decision Tree

```
Is the work > 8 hours or > 10 files?
    ↓ No                    ↓ Yes
Use Single Ticket       Use Epic Decomposition
    ↓                           ↓
discovery-to-agentic     epic-decomposition
    -template.md            -template.md
    ↓                           ↓
Claude Code generates    Claude Code generates
  one ticket              multiple tickets
```

---

## The Templates

### 🎯 Single Ticket Flow
**Template**: `discovery-to-agentic-template.md`
**When**: Clear, bounded work under 8 hours
**Output**: One complete agentic ticket

### 📚 Epic/Multi-Ticket Flow
**Template**: `epic-decomposition-template.md`
**When**: Large features, multiple components
**Output**: Multiple sequenced agentic tickets

---

## The Review Gates

### 🎯 Gate 1: Scope Review
**Who**: Product Owner + Team
**What**: Is this what we wanted?
**Template**: `agentic-ticket-review-template.md` (Gate 1)

### 🔧 Gate 2: Technical Review
**Who**: Tech Lead + Senior Devs
**What**: Is the approach correct?
**Template**: `agentic-ticket-review-template.md` (Gate 2)

### 🚀 Gate 3: Final Approval
**Who**: Tech Lead + Product Owner
**What**: Ready for AI execution?
**Template**: `agentic-ticket-review-template.md` (Gate 3)

---

## Key Mindset Shift

### Old Way (Heavy Grooming)
- Spend hours in grooming getting every detail
- Tech lead does deep technical analysis upfront
- Try to anticipate everything
- One shot to get it right

### New Way (Iterative Refinement)
- Light initial grooming (30 min)
- Claude Code does technical discovery
- Multiple review/feedback cycles
- Refine until ready

---

## For Today's Grooming Session

### Team Orientation
1. **Lighter Touch**: Initial grooming is just requirements gathering
2. **Claude Code Partnership**: Let Claude Code do the technical heavy lifting
3. **Review Gates**: Multiple chances to correct course before execution
4. **Iterative Process**: Tickets improve through feedback

---

## Super Quick Example

### What the Team Provides:
```
Ticket: CM-123
Problem: Phone numbers disappearing during import
Need: Don't overwrite good data with blank data
Where: Patient import feature
```

### What Claude Code Does:
1. Finds `app/jobs/patient_import_job.rb:147`
2. Discovers it's doing `patient.update(phone: row['phone'])`
3. Locates similar validation in `app/jobs/medication_import_job.rb:89`
4. Generates complete ticket with:
   - Exact line numbers to change
   - Test cases following existing patterns
   - Specific validation logic to add

### What AI Agent Gets:
A ticket so specific it can autonomously:
- Make the code changes
- Write the tests
- Verify everything works
- Create the PR

---

## Key Mindset Shifts

| Old Way                           | New Way                                    |
| --------------------------------- | ------------------------------------------ |
| "Fix the phone number bug"       | "Prevent overwrites when value is blank"  |
| Tech lead does all discovery     | Rotating dev + Claude Code share it       |
| Discovery finds approach         | Discovery finds requirements              |
| Humans fill technical details    | Claude Code fills technical details       |
| Ambiguity resolved during coding | Ambiguity resolved before coding          |

---

## Getting Started

1. **Pick a simple bug** with clear reproduction steps
2. **Fill out** the discovery template (Part 1)
3. **Give to Claude Code** with the generation prompt
4. **Review** the generated ticket for completeness
5. **Test** with an AI agent

## Success Metrics

- ✅ AI agent completes ticket without human help
- ✅ No "I need more information" responses
- ✅ Tests pass on first try
- ✅ Code follows existing patterns

## Need Help?

- **Templates**: `/templates/` directory
- **Examples**: `/templates/examples/`
- **Discovery**: `discovery-to-agentic-template.md`
- **Human vs Agentic**: `human-vs-agentic-decision-guide.md`
- **Generation**: `claude-code-ticket-generation-prompt.md`

## Remember: Not Everything Should Be Agentic

Some work requires human creativity, judgment, or stakeholder interaction. Use the `human-vs-agentic-decision-guide.md` to make the right call. It's better to route to human development than to waste time on failed agentic attempts.