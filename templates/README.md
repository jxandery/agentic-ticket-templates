# Agentic Ticket Templates

A comprehensive template system for creating tickets suitable for AI-powered development workflows, with clear boundaries between human and AI work.

## 🎯 Purpose

Transform lightweight grooming sessions into well-structured tickets that AI agents can successfully execute, while recognizing when human development is the better choice.

## 🚦 Start Here: Is This Work Suitable for AI?

**Before creating any agentic ticket**, use the decision guide:
→ [`human-vs-agentic-decision-guide.md`](human-vs-agentic-decision-guide.md)

### Quick Check - If ANY are false, consider human development:
- [ ] Success criteria is objective and measurable
- [ ] All design decisions are already made
- [ ] Work can be tested in isolation
- [ ] Limited blast radius (won't break critical systems)
- [ ] Clear patterns exist in codebase to follow

## 📁 Template Structure

```
templates/
├── README.md                                # This file
├── QUICK_START.md                          # Start here for overview
├── human-vs-agentic-decision-guide.md      # Critical: Routing decision
├── discovery-to-agentic-template.md        # Initial requirements gathering
├── epic-decomposition-template.md          # Breaking down large work
├── agentic-ticket-review-template.md       # Review gates before execution
├── size-estimation-guide.md                # Determining ticket size
├── agentic-ticket-guidance.md              # Overall principles
├── claude-code-ticket-generation-prompt.md # Instructions for Claude Code
└── examples/
    └── good-ticket-example.md              # Concrete example
```

## 🔄 The Workflow

```
1. Light Grooming (30 min)
        ↓
   ⚠️ Decision Point: Suitable for AI?
        ↓ Yes                    ↓ No
2. Claude Code Draft        Route to Human Dev
        ↓
3. Human Review & Feedback
        ↓
4. Refinement
        ↓
5. Final Approval
        ↓
6. AI Agent Execution
```

## 🚨 When NOT to Use Agentic Development

### Hard Stops - Route to Human:
- **Creative Problem Solving**: "Figure out how to..."
- **Stakeholder Iteration**: "Work with team to determine..."
- **Complex Debugging**: "Find out why it's broken"
- **Critical Business Logic**: Payment processing, security, compliance
- **Architecture Decisions**: "Design a solution for..."

### Red Flag Phrases:
- "Use your best judgment"
- "Optimize for better performance"
- "Make it more user-friendly"
- "Follow best practices"
- "Handle edge cases appropriately"

## ✅ When Agentic Development Excels

- **Pattern Implementation**: Following established patterns
- **Mechanical Transformations**: Data conversions, refactoring
- **Test Coverage**: Adding missing tests
- **Bug Fixes**: With clear reproduction steps
- **Documentation**: API docs, comments, READMEs

## 📊 Key Principles

1. **Explicit Over Implicit**: Every ambiguity is a potential failure
2. **Small Over Large**: 2-8 hour tickets maximum
3. **Objective Over Subjective**: Measurable success criteria only
4. **Known Over Unknown**: Must follow existing patterns
5. **Safe Over Risky**: Limited blast radius

## 🎓 Getting Started

### For Teams New to Agentic Development:
1. Read [`QUICK_START.md`](QUICK_START.md)
2. Review [`human-vs-agentic-decision-guide.md`](human-vs-agentic-decision-guide.md)
3. Start with simple bug fixes with clear reproduction steps
4. Use [`discovery-to-agentic-template.md`](discovery-to-agentic-template.md) in grooming
5. Let Claude Code do the technical discovery
6. Review using [`agentic-ticket-review-template.md`](agentic-ticket-review-template.md)

### First Test Cases:
- Bug with clear reproduction steps
- Adding missing tests to existing code
- Simple refactoring with no behavior change
- Documentation updates

### Avoid Initially:
- New feature design
- Performance optimization without clear targets
- Anything requiring stakeholder feedback
- Cross-team dependencies

## 📈 Success Metrics

| Metric | Good | Warning | Action |
| ------ | ---- | ------- | ------ |
| AI Success Rate | >90% | <80% | Review task selection |
| Human Intervention | <10% | >20% | Improve specifications |
| Rework Rate | <5% | >10% | Better upfront clarity |
| Wrong Tool Choice | <10% | >20% | Review decision guide |

## 🤝 Hybrid Patterns

When work partially suits AI development:

1. **Human Design → AI Implementation**: Human creates state machine design, AI implements
2. **AI Scaffold → Human Logic**: AI creates structure, human adds business logic
3. **Parallel Development**: Human and AI work on separate layers
4. **Progressive Handoff**: Human solves core, AI adds polish

## ⚠️ The Golden Rule

> **When in doubt, choose human development.**
>
> It's better to miss an automation opportunity than to waste time on failed agentic attempts or introduce bugs in critical systems.

## 📝 Templates Overview

| Template | Purpose | When to Use |
| -------- | ------- | ----------- |
| `human-vs-agentic-decision-guide.md` | Decide if work suits AI | ALWAYS check first |
| `discovery-to-agentic-template.md` | Capture initial requirements | Light grooming session |
| `epic-decomposition-template.md` | Break down large work | Work > 8 hours |
| `size-estimation-guide.md` | Estimate ticket size | Unsure if needs splitting |
| `agentic-ticket-review-template.md` | Review before execution | Every AI ticket |
| `claude-code-ticket-generation-prompt.md` | Generate technical details | After discovery |

## 🔗 Integration Points

- **JIRA**: Custom fields for agentic metadata
- **CI/CD**: Gate deployments on review approval
- **Slack**: Notifications at review gates
- **Git**: Branch protection for AI-generated PRs

## 📚 Further Reading

- [Agentic Ticket Guidance](agentic-ticket-guidance.md) - Deep dive into principles
- [Size Estimation Guide](size-estimation-guide.md) - Quantitative sizing
- [Example Ticket](examples/good-ticket-example.md) - See it in practice

## 🚀 Next Steps

1. **Test** with a real ticket from your backlog
2. **Measure** success rate and iteration time
3. **Refine** templates based on what you learn
4. **Share** lessons with the team

## 📞 Support

- **Questions**: Post in #agentic-dev Slack channel
- **Issues**: Create ticket with "agentic-process" label
- **Improvements**: PR to this repository

---

*Remember: The goal isn't to maximize AI usage - it's to maximize overall development velocity and quality by using the right tool for each job.*