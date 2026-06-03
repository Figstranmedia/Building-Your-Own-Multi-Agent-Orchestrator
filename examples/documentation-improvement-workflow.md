# Example: Documentation Improvement Workflow

**How I built a multi-agent orchestrator by following the 5 design prompts.**

This shows the **exact process** of taking PROMPTS.md and building a real system.

---

## The Task

Improve technical documentation for code projects:
- Auto-generate docs from code
- Validate accuracy
- Generate examples
- Iterate until good

---

## Following Prompt #1: Define Your Agents

**Question:** What specialists do I need?

**Answer:**

### Agent A: DocWriter
- **Specialization:** Write clear, accurate documentation
- **Input:** Code + description of what to document
- **Output:** Markdown documentation
- **Confidence threshold:** 0.80
- **Time:** 4-6 seconds

### Agent B: DocReviewer
- **Specialization:** Validate documentation accuracy
- **Input:** Original code + generated documentation
- **Output:** JSON with issues (confusing sections, missing examples, errors)
- **Confidence threshold:** 0.85
- **Time:** 3-5 seconds

### Agent C: ExampleGenerator
- **Specialization:** Create practical usage examples
- **Input:** Code + documentation
- **Output:** Working examples
- **Confidence threshold:** 0.80
- **Time:** 3-5 seconds

---

## Following Prompt #2: Design the Loop

**Question:** How do these agents work together?

**Answer:**

```pseudocode
WHILE not_approved AND iterations < 3:
  
  // Step 1: Generate documentation
  docs = DocWriter.write(code, description)
  
  // Step 2: Validate it
  review = DocReviewer.validate(code, docs)
  
  // Step 3: Check quality
  IF review.confidence >= 0.85:
    RETURN docs  // Good enough!
  ELSE:
    // Extract what's wrong
    issues = review.issues  // ["missing_examples", "unclear_auth_flow"]
    feedback = format_feedback(issues)
    
    // Give specific feedback to DocWriter
    DocWriter = DocWriter.with_feedback(feedback)
    iterations += 1

// If we hit max iterations, escalate
IF iterations == 3 AND confidence < 0.85:
  RETURN { status: "needs_human_review", docs, feedback }
```

**Key insight:** DocReviewer doesn't just say "bad" — it says WHAT is bad so DocWriter can fix it.

---

## Following Prompt #3: Orchestrator Logic

**Question:** When do I (the main LLM) intervene?

**Answer:**

```
IF user asks to improve docs:
  DELEGATE to DocWriter immediately
  (Don't write docs yourself, let specialist do it)

IF DocReviewer.confidence >= 0.85 AND no_issues:
  APPROVE docs
  REPORT: "✅ Documentation approved in 2 iterations"
  (Trust the validator)

IF DocReviewer.confidence < 0.80 AND iterations < 3:
  PROVIDE feedback to DocWriter
  ITERATE
  (Automate the retry, don't ask user)

IF iterations == 3 AND still < 0.85:
  ESCALATE to human with clear summary
  REPORT: "⚠️ Needs human review. Problems: [list]"
  (Know when to give up and ask for help)

IF BOTH agents have high confidence (>= 0.90):
  REMEMBER this pattern
  LEARN: "These agents work well together for this task"
  (Build institutional knowledge)
```

---

## Following Prompt #4: State Management

**Question:** How do I remember what happened?

**Answer:**

```json
{
  "id": "doc_20260603_001",
  "timestamp": "2026-06-03T11:30:00Z",
  
  "task": {
    "type": "improve_documentation",
    "target_file": "src/utils/auth.ts",
    "description": "Add security documentation and examples"
  },
  
  "agents": [
    {
      "name": "DocWriter",
      "action": "generate_docs",
      "confidence": 0.88,
      "iterations_used": 2,
      "output_length": 450
    },
    {
      "name": "DocReviewer",
      "action": "validate_docs",
      "confidence": 0.92,
      "issues_found": 0,
      "issues_detail": []
    }
  ],
  
  "result": {
    "status": "success",
    "total_iterations": 2,
    "avg_confidence": 0.88,
    "human_review_needed": false,
    "output_file": "docs/AUTH.md"
  },
  
  "patterns_learned": {
    "agents_that_work_well": ["DocWriter", "DocReviewer"],
    "common_issues": ["missing_examples", "unclear_steps"],
    "this_time": "No issues detected"
  }
}
```

**Why this matters:** Next time you document code, you'll remember:
- DocReviewer is reliable (92% confidence)
- It usually takes 2 iterations
- Watch out for missing examples

---

## Following Prompt #5: Integration

**Question:** How do I use this in my daily workflow?

**Answer:**

### Command
```bash
/improve-docs <file_path> "<description>"

Examples:
  /improve-docs src/auth.ts "Add security documentation"
  /improve-docs api/routes.ts "Document all endpoints"
```

### Data Flow
```
You (user)
  ↓
Me (Claude orchestrator)
  ├─ Route to DocWriter
  ├─ DocWriter generates
  ├─ Route to DocReviewer
  ├─ DocReviewer validates
  │  ├─ If good: ✅ Done
  │  └─ If bad: feedback → iterate
  ↓
You (clear result)
```

### Monitoring
```
Daily: Track success_rate per file type
Weekly: Check if agents improving
Monthly: Look for patterns
```

### Debugging
```
IF confidence < 0.70:
  → Check DocReviewer issues (is it too strict?)
  → Check DocWriter feedback (is it unclear?)

IF always hits 3 iterations:
  → DocWriter not receiving feedback well
  → Maybe agent needs different model

IF pattern shows "always missing examples":
  → Update DocWriter prompt to emphasize examples
```

### State Location
```
~/.orchestrator/docs-state.json
```

---

## What I Learned

### Easy Parts
✅ Defining agents (natural — think like hiring)
✅ JSON schema (obvious once you ask "what do I need to remember?")
✅ Feedback loop (clear: validate → extract issues → retry)

### Hard Parts
⏸️ "How many iterations?" (decided 3, but could be 2 or 5)
⏸️ "What confidence is 'good'?" (picked 0.85, but domain-specific)
⏸️ "When do I stop?" (defined in orchestrator logic, but requires judgment)

### Key Insight
**The prompts don't give you code. They give you a framework.**

Once you answer the 5 prompts, you KNOW:
- What agents you need
- How they interact
- When you intervene
- What you remember
- How to invoke it

Then you can **implement it in any language, any LLM, any domain.**

---

## What's Next

To make this real, I would:

1. **Pick a model for DocWriter** (GPT-4, Claude, Ollama model)
2. **Pick a model for DocReviewer** (different model, better at validation)
3. **Implement the loop** (shell script, Python, whatever)
4. **Test with real code** (does it work for my actual files?)
5. **Refine based on patterns** (what breaks? what's common?)

**But the planning is done.** The hard thinking is done. Implementation is just execution.

---

## The Point

Following the 5 PROMPTS took maybe 30 minutes.

At the end, I had:
- Clear agent definitions
- Working loop logic
- Decision rules (when I intervene)
- State schema (what to remember)
- Integration plan (how to use daily)

**I didn't write any code yet. But I knew exactly what code to write.**

That's the power of this approach.

---

**Ready to implement? Pick any language. Pick any LLM. Follow the design above.**

The framework works everywhere.
