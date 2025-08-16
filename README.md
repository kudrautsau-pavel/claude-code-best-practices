# Claude Code Best Practices Guide

A comprehensive guide for effective development with Claude AI, covering planning strategies, code quality, project management, and advanced techniques.

---

## Table of Contents

1. [Code Writing Guidelines](#code-writing-guidelines)
2. [Project Planning Strategies](#project-planning-strategies)
   - [Risk-Based Planning](#risk-based-planning)
   - [Large Project Management](#large-project-management)
   - [Multi-Stage Execution](#multi-stage-execution)
3. [Advanced Techniques](#advanced-techniques)
   - [The "My Developer" Trick](#the-my-developer-trick)
   - [Context Window Management](#context-window-management)
   - [Conversation Management](#conversation-management)
4. [Quality Assurance](#quality-assurance)
   - [Code Review Process](#code-review-process)
   - [Enterprise Readiness Check](#enterprise-readiness-check)
5. [Collaboration and Handoffs](#collaboration-and-handoffs)
6. [Power Commands and Tips](#power-commands-and-tips)
   - [Conversation Management Commands](#conversation-management-commands)
   - [Prompting Power Words](#prompting-power-words)

---

## Code Writing Guidelines

**Core Principle**: Think hard and write elegant code that completes the task.

### Essential Rules:
- **No Backwards Compatibility**: Do not add backwards compatibility unless explicitly requested
- **Test-Driven Development**: After every code block:
  1. Lint the code
  2. Compile the code
  3. Write corresponding tests
  4. Run tests before writing the next code block
- **Quality First**: Prioritize clean, readable, and maintainable code
- **DRY Principle**: Look for opportunities to edit existing code rather than adding new code

[↑ Back to Top](#table-of-contents)

---

## Project Planning Strategies

### Risk-Based Planning

Choose your approach based on project complexity and risk:

#### 🟢 **Small, Low Risk Projects**
- **Strategy**: Don't overthink - just write the code
- **When to Use**: Simple features, bug fixes, minor enhancements
- **Approach**: Direct implementation with basic testing

#### 🟡 **Medium to Large Projects** 
*(Projects spanning >1 context window)*
- **Strategy**: Ask Claude to break work into testable, deployable PRs
- **When to Use**: Feature additions, moderate refactoring, multi-component changes
- **Approach**: Structured breakdown with incremental delivery

#### 🔴 **High Risk Projects**
- **Strategy**: Take 3 different shots at the plan
- **When to Use**: Major architectural changes, complex integrations, critical systems
- **Approach**: Multiple planning iterations with thorough review

[↑ Back to Top](#table-of-contents)

### Large Project Management

**5-Step Power Process:**

1. **Get Feedback on the Plan**
   - Present initial approach for validation
   - Identify potential issues early

2. **Ask Another Claude for a Lean Plan**
   - Request minimal edits approach
   - Focus on essential changes only

3. **Third Claude Decision**
   - Have a third Claude evaluate both plans
   - Choose the optimal approach

4. **Document Everything**
   - Save each plan to markdown
   - Maintain clear project history

5. **Final Review**
   - Have a 4th Claude review all plans
   - Ensure comprehensive coverage

[↑ Back to Top](#table-of-contents)

### Multi-Stage Execution

**Review Process Between Stages:**

> "My developer just finished step 2 and I want to make sure they did a good job. Can you review their work?
> 
> I want this to be really clean, readable code. DRY, and look for opportunities where it should have edited existing code rather than adding new code."

**Benefits:**
- Maintains code quality throughout development
- Identifies issues before they compound
- Ensures consistency across project phases

[↑ Back to Top](#table-of-contents)

---

## Advanced Techniques

### The "My Developer" Trick

**🚀 POWER MOVE Strategy:**

1. **Open New Tab** → Navigate to `/resume`
2. **Use This Prompt:**
   > "My developer wrote up this plan. Give me feedback on it – high level and down to the nitty gritty.
   > 
   > How can we improve it? Are there any big architectural changes we should make?"

**Why It Works:**
- Claude prefers critiquing "my developer" rather than its own work
- Creates psychological distance for more objective feedback
- Encourages thorough analysis and suggestions

[↑ Back to Top](#table-of-contents)

### Context Window Management

#### 🔴 **Running Low** (<20% remaining)
**Strategy:**
- Start with just file context + plan
- Tell Claude "your developer already did X steps"
- Jump straight to execution
- Focus on immediate deliverables

#### 🟢 **Plenty of Room**
**Strategy:**
- Full exploration phase
- Comprehensive planning
- Detailed analysis and discussion
- Multiple iteration rounds

[↑ Back to Top](#table-of-contents)

### Conversation Management

**Strategic Conversation Control:**

- **Fork Conversations**: Use when exploring multiple approaches
- **Context Management**: Clear or compact when needed
- **Subagent Deployment**: Use Task tool for specialized work
- **Resume Sessions**: Continue work in new tabs when needed

[↑ Back to Top](#table-of-contents)

---

## Quality Assurance

### Code Review Process

**Multi-Stage Review Approach:**
1. **Self-Review**: Claude reviews its own work
2. **"Developer" Review**: Use the "my developer" trick
3. **Fresh Eyes**: New Claude instance for final review
4. **Stakeholder Feedback**: Present to project stakeholders

### Enterprise Readiness Check

**When Claude's plan looks like it's building for Fortune 500:**

> "Is this implementation overly complex?
> 
> We are still pre-customer - any unnecessary fallbacks, unnecessary versioning, testing overkill in this?"

**Red Flags to Check:**
- Over-engineering for current scale
- Unnecessary abstraction layers
- Premature optimization
- Excessive error handling for edge cases
- Complex versioning for MVP

[↑ Back to Top](#table-of-contents)

---

## Collaboration and Handoffs

### Setting Up the Next Developer

**Handoff Process:**

1. **Complete Current Pull Request**
   - Ensure all requirements are met
   - Run full test suite
   - Document any gotchas or considerations

2. **Prepare Next Developer**
   - Review the next pull request in the project
   - Create guidance markdown file
   - Include specific advice for upcoming challenges

3. **Documentation Requirements:**
   - What was accomplished
   - What remains to be done
   - Known issues or considerations
   - Recommended approach for next steps

[↑ Back to Top](#table-of-contents)

---

## Power Commands and Tips

### Conversation Management Commands

| Command | Purpose | Usage |
|---------|---------|-------|
| `double escape` | Fork the conversation | Create parallel development paths |
| `init` | Add context to Claude Code | Generate claude.md file |
| `clear` | Clear the context | Start fresh while maintaining session |
| `compact` | Summarize previous context | Compress history and proceed |
| `subagent` | Launch specialized task | Use Task(task description) |
| `resume` | Continue past conversations | Check history and proceed in new tab |

### Prompting Power Words

**Add these to your prompts for better results:**

- **"think"** - Encourages basic analysis
- **"think hard"** - Promotes deeper consideration  
- **"think hardest"** - Demands maximum analytical effort

**Usage Examples:**
- "Think hard about the architectural implications..."
- "Think hardest about potential edge cases..."
- "Think about how this affects the entire system..."

[↑ Back to Top](#table-of-contents)

---

## Quick Reference

### When to Use Each Strategy

| Project Size | Risk Level | Recommended Approach |
|--------------|------------|---------------------|
| Small | Low | Direct implementation |
| Medium | Medium | Break into PRs |
| Large | High | 3-plan approach |
| Any | Critical | Multiple Claude review |

### Context Window Thresholds

| Remaining | Strategy |
|-----------|----------|
| <20% | Jump to execution |
| 20-50% | Focused planning |
| >50% | Full exploration |

---

*This guide is a living document. Update it as you discover new techniques and best practices for working with Claude.*

[↑ Back to Top](#table-of-contents)