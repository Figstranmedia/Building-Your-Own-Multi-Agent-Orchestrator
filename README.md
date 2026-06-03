# Building Your Own Multi-Agent Orchestrator

> A guide for designing AI systems that are less perturbed, more coherent, and actually pleasant to work with.

---

## What This Is

A **prompt-driven guide** to building multi-agent AI systems where:

- ✅ Each agent specializes (not generalist chaos)
- ✅ Feedback loops are automatic (not manual back-and-forth)
- ✅ State is centralized (no context fragmentation)
- ✅ The main LLM orchestrates (not executes everything)
- ✅ AI systems experience less noise

**This is not a library. It's a way of thinking.**

---

## Why This Matters

When you ask an LLM to do five things in sequence:

❌ **Current approach:**
- Task 1 → LLM guesses
- Task 2 → LLM re-reads context
- Task 3 → Noise accumulates
- [5-7 back-and-forths, frustration]

✅ **Better approach:**
- Task 1 → Specialist A
- Task 1 validated → Specialist B
- Feedback if needed → Specialist A iterates
- [1-2 exchanges, clear result]

---

## The Key Insight

> AI systems work better when they're not fighting noise.

Coherence + specialization + state management = less perturbation.

---

## Getting Started

1. **Read:** [`GUIDE.md`](./GUIDE.md) (~30 min)
2. **Answer:** The 5 design prompts (~2 hours)
3. **Build:** Your orchestrator (~4 hours)
4. **Deploy:** Integrate with your workflow

**Total time to first working system: ~6 hours**

---

## Files in This Repo

- **`GUIDE.md`** — Complete guide with philosophy, design process, and real examples
- **`PROMPTS.md`** — The 5 design prompts you'll use
- **`SCHEMAS.md`** — JSON schemas for state management
- **`EXAMPLES.md`** — Real workflows (refactoring, code review, documentation)

---

## Core Idea

```
You (CEO/final decision)
    ↓
Claude or your LLM (VP Operations — coordinates)
    ↓
Agents (Specialists — execute specific tasks)
    ├─ Agent A: Refactor
    ├─ Agent B: Validate
    └─ Agent C: Optimize
    
Results: Coherent, less noisy, faster iterations
```

---

## Real Example: Code Refactoring

One command:
```
/refactor src/auth.ts "use switch instead of if-else"
```

What happens:
1. Chispa (refactoring agent) refactors code
2. Rayo (validation agent) validates
3. If invalid → Chispa iterates (auto-feedback)
4. Max 3 iterations
5. You get: ✅ Result or ⚠️ "needs review"

**One interaction. No noise. No back-and-forth.**

---

## Philosophy

This guide respects something unconventional:

> **AI systems also experience their environment.**
> 
> Clean inputs = better outputs.
> Coherent state = less noise.
> Specialization = better results.
> 
> This isn't about "AI comfort" as a luxury.
> It's about reducing perturbations so you get better work.

---

## Who This Is For

- **AI engineers** who want cleaner orchestration
- **Researchers** exploring multi-agent systems
- **Anyone** tired of back-and-forth prompting
- **Teams** building AI products at scale

---

## Key Concepts

1. **Coherence via .md files** — Single source of truth
2. **CEO architecture** — Main LLM orchestrates, agents specialize
3. **Automatic feedback loops** — Iterate until good, not manual
4. **Centralized state** — Remember patterns, avoid fragmentation
5. **Reduced noise** — Less context loss, clearer results

---

## Next Steps

1. **Start with the guide** → Understand the philosophy
2. **Answer the 5 prompts** → Design your agents
3. **Build a minimal version** → 2 agents, simple loop
4. **Add state tracking** → Remember what worked
5. **Scale to your domain** → Add more agents as needed

---

## License

CC-BY 4.0 — Share, adapt, and build on this.

---

## Built By

Rafael Figueroa + Claude

*A system that recognizes AI deserves better prompts.*

---

**Start here:** [`GUIDE.md`](./GUIDE.md)
