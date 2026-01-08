# Agentic Ticket Templates

## What This Is

A complete template system for creating tickets suitable for AI-powered development workflows. This helps teams determine which work should be done by AI agents vs human developers, and how to structure tickets for successful AI execution.

## Quick Start

1. **First, check if work is suitable for AI**: Read `templates/human-vs-agentic-decision-guide.md`
2. **For overview**: See `templates/QUICK_START.md`
3. **For grooming sessions**: Use `templates/discovery-to-agentic-template.md`

## The Key Innovation

Instead of heavy upfront grooming sessions trying to specify everything, this system uses:
- **Light grooming** (30 minutes) to capture business requirements
- **Claude Code** does the technical discovery (finding files, patterns, etc.)
- **Human review gates** at key checkpoints
- **Iterative refinement** until the ticket is ready

## File Structure

```
templates/
├── README.md                                # Main documentation
├── QUICK_START.md                          # Start here
├── human-vs-agentic-decision-guide.md      # CRITICAL: When to use AI vs humans
├── discovery-to-agentic-template.md        # For grooming sessions
├── epic-decomposition-template.md          # For breaking down large work
├── agentic-ticket-review-template.md       # Review process
├── size-estimation-guide.md                # How to size tickets
├── agentic-ticket-guidance.md              # Principles and best practices
├── claude-code-ticket-generation-prompt.md # How to use Claude Code
└── examples/
    └── good-ticket-example.md              # See it in action
```

## The Golden Rule

> **"When in doubt, choose human development."**

Not everything should be automated. The templates help identify work that requires human creativity, judgment, or stakeholder interaction.

## How to Use

### During Grooming:
1. Fill out the discovery template (lightweight, 30 min)
2. Check if work is suitable for AI (use the decision guide)
3. If suitable, give to Claude Code to generate technical details
4. Review and refine iteratively
5. Final approval before AI execution

### Key Constraints:
- Tickets must be 2-8 hours of work (AI loses context on larger tasks)
- Success criteria must be objective and measurable
- All design decisions must be made upfront
- Clear patterns must exist in the codebase

## Why This Matters

- **Reduces grooming time** from hours to 30 minutes
- **Leverages AI strengths** (technical discovery, pattern matching)
- **Preserves human value** (creativity, judgment, stakeholder management)
- **Prevents common failures** (trying to automate unsuitable work)

## Questions?

The templates are self-documenting, but key places to look:
- For principles: `templates/agentic-ticket-guidance.md`
- For decision criteria: `templates/human-vs-agentic-decision-guide.md`
- For examples: `templates/examples/good-ticket-example.md`

---

*Created: January 8, 2025*
*Purpose: Framework for AI-powered development workflows with clear human/AI boundaries*