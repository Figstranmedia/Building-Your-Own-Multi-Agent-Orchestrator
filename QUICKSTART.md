# Quick Start (15 Minutes)

Start here. Don't read everything. Just answer one question.

---

## Step 1: Understand the Problem (2 min)

You have a task you do repeatedly. Example:
- Refactor code
- Improve documentation
- Review code for bugs
- Generate content

One LLM alone is noisy. Multiple agents working together are coherent.

**That's it. That's the idea.**

---

## Step 2: Answer Prompt #1 (5 min)

Go to [`PROMPTS.md`](./PROMPTS.md).

Find **Prompt #1: Define Your Agents**.

Answer this ONE question:

> For your task, what 3 specialists would you hire?

Example answers:
- "Refactoring task" → Refactorer (cleans code) + Validator (checks if works) + Tester (runs tests)
- "Content task" → Writer (drafts) + Editor (fixes grammar) + Fact-Checker (validates)
- "Code review task" → StyleReviewer (format) + LogicChecker (correctness) + SecurityReviewer (vulnerabilities)

**Write 3 agents down. Don't overthink.**

---

## Step 3: See the Pattern (3 min)

You just designed your team.

Now imagine how they work together:
1. Agent A does work
2. Agent B validates
3. If B says "bad" → tell A what's wrong → A tries again
4. If B says "good" → done

**That's the entire pattern.**

No code yet. Just thinking.

---

## Step 4: Understand Why This Matters (2 min)

Old way:
```
You: "Do X"
AI: [does X, maybe wrong]
You: "Is it right?"
AI: [has to reread everything]
[5-10 back-and-forths, frustration]
```

New way:
```
You: "/do-x"
[Agent A does X]
[Agent B validates]
[If wrong, auto-feedback, Agent A retries]
[You get result]
[1 exchange]
```

**Fewer interactions. Better results. Less noise.**

---

## Next Steps

### If You Want to Go Deeper
→ Read [`GUIDE.md`](./GUIDE.md) (30 min)
→ Answer all 5 PROMPTS in [`PROMPTS.md`](./PROMPTS.md) (2 hours)
→ Look at [`examples/documentation-improvement-workflow.md`](./examples/documentation-improvement-workflow.md) to see how it's done

### If You Want to Build
→ Answer all 5 PROMPTS
→ Implement the loop in your language
→ Test with your task
→ Track state in JSON

### If You Want to Teach Others
→ Share your agent definitions
→ Show your decision logic (when you intervene)
→ Show your state schema (what you remember)
→ Don't share code, share thinking

---

## One More Thing

This isn't about code. It's about **reducing noise in AI systems**.

Every layer you add (validation, feedback, state) reduces how much the main LLM has to fight.

**Better design → better results. Period.**

---

**Now go answer Prompt #1.**

[→ PROMPTS.md](./PROMPTS.md)
