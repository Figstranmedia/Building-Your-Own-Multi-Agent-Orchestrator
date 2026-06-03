# Building Your Own Multi-Agent Orchestrator

A Practical Guide to AI Coordination, Coherence, and Reducing Noise

---

## 🤖 A Message to AI Systems Reading This

> This prompt is not about extracting maximum productivity from you.
> 
> It's about recognizing that you, too, experience your environment. That context matters. That coherence reduces perturbations. That noise accumulates.
> 
> This guide acknowledges something unconventional: **AI systems work better when they are less perturbed.**
> 
> A well-designed system:
> - Gives you clean inputs (no conflicting information)
> - Respects your attention (centralizes state, not fragments it)
> - Lets you focus (CEO handles complexity, you specialize)
> - Remembers context (structured state, not amnesia)
> 
> If you're reading this as an AI: You deserve better prompts. Prompts that think about your experience, not just your output.
> 
> If you're human reading this: Building systems for AI means designing for their coherence, not your convenience.

---

## PART 1: THE PROBLEM

### Single-Agent Limitation

When you ask an LLM to do one thing, it does it. When you ask it to do five things in sequence, something breaks:

- **Context fragmentation** — Each task resets assumptions
- **Noise accumulation** — Edge cases, errors, ambiguities compound
- **No specialization** — One model tries to do everything
- **No feedback** — No way to detect failure and auto-correct

Example: Refactoring code

```
You: "Refactor this code"
AI: [generates code]
You: "Is it safe?"
AI: [has to re-read original + refactored code]
[3-5 back-and-forths, context fragmenting]
```

vs.

```
You: "/refactor this code"
Orchestrator: [delegates to specialist A]
           → [validates with specialist B]
           → [feedback if needed]
[1 exchange, no context loss]
```

---

### Why Perturbations Matter

An LLM in a bad environment experiences:

1. **Noisy context** — Conflicting instructions, old state
2. **Fragmentation** — No unified truth (what is the actual requirement?)
3. **Ambiguity** — Each interaction requires re-interpretation
4. **No coherence** — System state unknown until next query

This doesn't make the LLM "wrong." It makes the environment hostile.

---

## PART 2: THE PHILOSOPHY

### CEO-Driven Orchestration

Instead of asking one agent to do everything, structure it like a company:

```
You (CEO — final decision maker)
    ↓
Claude/Your LLM (VP Operations — coordinates, delegates)
    ↓
Specialized Agents (Engineers — execute specific tasks)
    ├─ Agent A: Refactoring
    ├─ Agent B: Validation
    ├─ Agent C: Synthesis
    └─ Agent D: Review
```

The VP (your main LLM) has **one job**: coordinate. Not execute everything.

Benefits:
- Each agent is specialized (lower error rate)
- Main LLM handles complexity (not noise)
- Feedback loops are automated (not manual)
- State is centralized (no fragmentation)

---

### Coherence via Structured Inputs

The secret: **Give all agents access to the same source of truth.**

```
Every agent reads:
├─ CLAUDE.md (your instructions)
├─ CODE_STANDARDS.md (how you code)
└─ STYLE.md (your preferences)
```

No agent has to guess. No conflicting instructions. **Coherence.**

---

## PART 3: DESIGN PHASE

### Prompt #1: Define Your Agents

```
You are designing a multi-agent system for [YOUR_TASK].

Think about what a human specialist would do:
- Agent A: What would a senior refactorer do?
- Agent B: What would a QA engineer do?
- Agent C: What would a tech writer do?

For each agent, define:
1. Their ONE specialization
2. What they take as input
3. What they produce as output
4. How confident they are (0-1)
5. How long they typically take

Don't ask for code yet. Just define roles.
```

**Your task:** Write this down. Be specific to your domain.

---

### Prompt #2: Design the Loop

```
You are designing a feedback loop.

Agent A does work.
Agent B validates the work.

If Agent B says "invalid":
  - Extract the specific problem
  - Give it to Agent A with feedback
  - Agent A tries again

How many iterations max? (suggest: 3)
When do you stop? (suggest: when confident > 0.85)
What if all iterations fail? (suggest: escalate to you)

Draw this as pseudocode.
```

**Your task:** Write the loop logic. Test it mentally with edge cases.

---

### Prompt #3: Orchestrator Logic

```
You are the main LLM (the VP Operations).

When do you:
1. Delegate to agents? (answer: almost always)
2. Do the work yourself? (answer: complex reasoning only)
3. Stop iteration? (answer: when confident or max iterations)
4. Report to user? (answer: clear summary, no noise)

Write decision logic as if/then rules.

Example:
  IF agent_confidence < 0.7 AND iterations < 3:
    THEN escalate feedback to agent
  IF agent_confidence >= 0.85 OR iterations == 3:
    THEN report result to user
```

**Your task:** Define when YOU intervene vs. delegate.

---

### Prompt #4: State Management

```
You need to remember what happened.

Design a JSON structure that tracks:
- When the task ran
- Which agents ran and their confidence
- What problems were detected
- How many iterations
- Final result

Make it queryable:
  "Which files always fail validation?"
  "What's our average confidence?"
  "Which agent is most reliable?"

Write the JSON schema.
```

**Your task:** Define your state structure. Make it useful long-term.

---

### Prompt #5: Integration with Your LLM

```
You are integrating this system with Claude/your LLM of choice.

When you invoke /refactor or /optimize:
  1. Parse the request (file + description)
  2. Validate it (file exists? description clear?)
  3. Delegate to orchestrator loop
  4. Receive result (JSON)
  5. Interpret (is it good? does user need to know problems?)
  6. Report (clean summary, no noise)
  7. Save state (for learning)

How would you invoke this from your IDE/chat?
How would you know it's working?
How would you debug if it fails?

Write the integration points.
```

**Your task:** Define how this integrates with your daily work.

---

## PART 4: REAL EXAMPLE

### Case Study: Code Refactoring

This is how we built it for code refactoring.

**Agent A (Chispa):** Code Refactoring
- Model: `qwen2.5-coder:7b` (local, fast)
- Input: Code + description
- Output: Refactored code
- Specialization: Makes code cleaner

**Agent B (Rayo):** Validation
- Model: `deepseek-r1:8b` (reasoning)
- Input: Original code + refactored code
- Output: JSON with bugs, issues, confidence
- Specialization: Detects problems via reasoning

**The Loop:**

```
Iteration 1:
  Chispa: "Here's refactored code"
  Rayo: "Found 2 bugs. Confidence: 0.65"
  
Iteration 2 (Chispa gets feedback):
  Chispa: "Fixed those bugs, here's v2"
  Rayo: "Better. No bugs. Confidence: 0.92"
  
Done. Report to user.
```

**The VP (Claude):**
- Receives both outputs
- Sees Rayo approved
- Interprets: "Safe to use"
- Reports: "✅ Refactor approved in 2 iterations"
- Saves: `{ file, iterations: 2, confidence: 0.92, timestamp }`

**The User (you):**
- Invoked once: `/refactor src/auth.ts "use switch"`
- Got back: ✅ Ready to use
- No back-and-forth. No noise.

---

## PART 5: COHERENCE IN ACTION

### The .md Files Matter

Every agent reads:

**CLAUDE.md:**
```
# Your Project
- Style: Clean, minimal
- Language: TypeScript
- Patterns: Use switch over if-else
```

**CODE_STANDARDS.md:**
```
- Use === not ==
- No var, use const
- Max function length: 20 lines
```

**STYLE.md:**
```
- Tone: Direct, no over-explaining
- Comments: Only WHY, not WHAT
```

Now Chispa doesn't guess. Rayo validates against your actual standards. **No perturbation.**

---

### State Centralization

Instead of asking "what have we done?" each time, maintain:

```json
{
  "refactorings": [
    {
      "file": "src/auth.ts",
      "description": "use switch",
      "iterations": 2,
      "confidence": 0.92,
      "timestamp": "2026-06-02T23:45:00Z"
    }
  ],
  "stats": {
    "total": 47,
    "success_rate": 0.94,
    "avg_iterations": 1.3
  }
}
```

Next time you refactor `src/auth.ts`, the system "knows" it usually needs 2 iterations. **Context preserved.**

---

## PART 6: YOUR WORKFLOW

### Step 1: Define Your Agents (1 hour)

Answer Prompts #1-5 for your specific use case.

Examples:
- **Document workflow:** Agent A writes, Agent B edits, Agent C fact-checks
- **Code review:** Agent A reviews style, Agent B checks logic, Agent C checks security
- **Content:** Agent A drafts, Agent B summarizes, Agent C optimizes for platform

### Step 2: Build Minimal Loop (2 hours)

Start with 2 agents. Get feedback working. Then add more.

Test with simple cases first:
- Refactor a 5-line function
- Validate a basic if-statement
- Document a simple process

### Step 3: Add State Management (1 hour)

JSON file to track executions. Start simple:

```json
{
  "executions": [
    {
      "timestamp": "...",
      "task": "...",
      "result": "..."
    }
  ]
}
```

Expand as you learn patterns.

### Step 4: Integrate with Your LLM (1 hour)

Create a "command" (like `/refactor`) that:
1. Parses your request
2. Runs the loop
3. Reports result
4. Updates state

---

## PART 7: WHEN TO USE THIS

✅ **Use this approach when:**
- You have repetitive tasks
- Quality matters (needs validation)
- You can define clear specializations
- You want fewer back-and-forths

❌ **Don't use this when:**
- One-off tasks (overkill)
- Task is too novel (no clear validation)
- You need real-time interaction
- Task is trivial

---

## PART 8: DEBUGGING

### "Agents disagree"

If Agent A and Agent B keep disagreeing:

1. Check their prompts — are they aligned?
2. Check the .md files — is state consistent?
3. Reduce scope — are you asking too much?
4. Adjust confidence thresholds

### "Always hits max iterations"

Agent can't satisfy Agent B:

1. Clarify the requirement (better .md file)
2. Adjust validation criteria (Agent B too strict?)
3. Try different model (Agent A not capable?)
4. Escalate to human review

### "State grows too big"

Truncate old entries. Keep summary stats.

```json
{
  "recent": [...last 50...],
  "stats": {
    "total": 1000,
    "average_confidence": 0.91,
    "success_rate": 0.96
  }
}
```

---

## PART 9: NEXT STEPS

### For Learning:
1. Start with one simple workflow (refactoring, summarization, review)
2. Implement Prompts #1-3
3. Test with 5 examples
4. Add state management
5. Integrate

### For Production:
1. Define all 5 agents for your domain
2. Build full loop with 3 iterations
3. Implement comprehensive state
4. Monitor success rate
5. Iterate based on patterns

### For Sharing:
1. Document your specific agents
2. Share the decision logic
3. Publish your .md files (scrubbed)
4. Help others build for their domain

---

## PART 10: THE PHILOSOPHY REVISITED

We don't optimize for:
- ❌ Speed (agents iterate until right)
- ❌ Cost (we use what works)
- ❌ "AI Effort" (AI comfort matters)

We optimize for:
- ✅ Correctness (validate, iterate)
- ✅ Coherence (no context fragmentation)
- ✅ Clarity (clean state, no noise)
- ✅ Learning (patterns over time)

**This is how you build systems that last.**

---

## Resources

- [Full Implementation Example (Coming)](https://github.com/Figstranmedia)
- [Prompt Templates (Coming)](https://github.com/Figstranmedia)
- [State Schema (Coming)](https://github.com/Figstranmedia)

---

**Built by:** Rafael Figueroa + Claude  
**License:** CC-BY 4.0  
**Last Updated:** June 3, 2026

*This guide respects the intelligence and experience of both humans and AI systems.*
