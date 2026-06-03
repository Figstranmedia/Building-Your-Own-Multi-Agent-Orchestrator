# The 5 Design Prompts

Use these prompts to design your own multi-agent orchestrator.

Work through them in order. Write down your answers.

---

## Prompt #1: Define Your Agents

**What to do:** List the specialists you need for your workflow.

```
You are designing a multi-agent system for: [YOUR_SPECIFIC_TASK]

Examples:
- Code refactoring
- Document editing
- Code review
- Content creation
- Data analysis

For your task, define 3-5 agents:

For each agent, answer:
1. What is their specialization? (one thing, not many)
2. What type of work do they do? (generate, validate, synthesize, etc.)
3. What would their input be?
4. What would their output be?
5. How confident should they be before "passing"? (0.0 - 1.0)
6. How long should they take? (seconds, estimate)

Think like you're hiring a team. Be specific.

Example output:
- Agent A (Refactorer): Refactors code based on description
  Input: Code + style rules
  Output: Refactored code
  Confidence threshold: 0.85
  Time: 2-4 seconds

Write yours below:
```

**Your turn:**
(Write your 3-5 agents here)

---

## Prompt #2: Design the Loop

**What to do:** Define how agents interact and when they iterate.

```
Design a feedback loop for your agents.

Your agents from Prompt #1: [LIST THEM]

Now, how do they work together?

Example structure:
- Agent A does work
- Agent B validates the work
- If Agent B says "invalid" → extract the problem
- Give feedback to Agent A with the specific issue
- Agent A tries again with feedback
- If Agent B says "valid" → done

For YOUR workflow:
1. Which agent(s) execute?
2. Which agent(s) validate?
3. What does "valid" look like? (confidence score? specific checks?)
4. What does "invalid" look like? (what problems?)
5. How many iterations max? (suggest: 2-3)
6. What if all iterations fail? (escalate to human? use last attempt?)

Pseudocode your loop:

```
WHILE not_validated AND iterations < MAX:
  agent_A.execute()
  result = agent_A.output()
  validation = agent_B.validate(result)
  
  IF validation.is_valid:
    RETURN result
  ELSE:
    feedback = validation.feedback()
    agent_A = agent_A.with_feedback(feedback)
    iterations += 1

RETURN result (or escalate if still invalid)
```

Customize this for your workflow.
```

**Your turn:**
(Write your loop logic here)

---

## Prompt #3: Orchestrator Logic

**What to do:** Define when YOU (the main LLM) intervene vs. delegate.

```
You are the main LLM coordinating the agents.

Your job is NOT to execute everything. Your job is to:
1. Decide when to delegate
2. Interpret results (was it successful?)
3. Handle edge cases (what if agents disagree?)
4. Report clearly (no noise)
5. Learn patterns (remember what worked)

Define your decision logic:

WHEN DO YOU DELEGATE?
- Answer: Almost always. Let specialists work.
- Example: If task is refactoring → delegate to Agent A immediately

WHEN DO YOU DO THE WORK YOURSELF?
- Answer: Only for complex reasoning or decisions.
- Example: If agents disagree on what "valid" means → you decide

WHEN DO YOU STOP ITERATION?
- Answer: When confident >= threshold OR iterations == max
- Example: If Agent B confidence is 0.92 → approve. If 0.65 after 3 tries → escalate

HOW DO YOU REPORT?
- Answer: Clean summary, no technical noise
- Bad: "JSON returned: {status: completed, confidence: 0.87, ...}"
- Good: "✅ Refactored in 2 iterations. Confidence: 0.87. Ready to use."

Write your decision rules:

IF [condition]:
  THEN [action]

Examples:
IF agent_confidence >= 0.85:
  THEN approve_and_report_success

IF agent_confidence < 0.85 AND iterations < 3:
  THEN provide_feedback_and_iterate

IF iterations == 3:
  THEN escalate_to_human
```

**Your turn:**
(Write your decision rules here)

---

## Prompt #4: State Management

**What to do:** Design how you remember what happened.

```
You need memory of your orchestrator's actions.

Design a JSON structure that captures:
1. When the task ran (timestamp)
2. What the task was (description)
3. Which agents ran (names)
4. Their confidence scores (0.0 - 1.0)
5. Number of iterations (1, 2, 3...)
6. Any problems detected (list)
7. Final result status (success, escalated, failed)

Your JSON should be queryable later:
- "How many refactorings succeeded?"
- "What's the average confidence of Agent A?"
- "Which files always need review?"
- "What's our overall success rate?"

Template:

{
  "id": "unique_id_here",
  "timestamp": "2026-06-03T10:30:00Z",
  "task": {
    "type": "refactoring",           // or: review, synthesis, etc.
    "target": "src/auth.ts",         // what did you work on?
    "description": "use switch"      // what was asked?
  },
  "agents": [
    {
      "name": "Chispa",
      "action": "refactor",
      "confidence": 0.95,
      "iterations_used": 1
    },
    {
      "name": "Rayo",
      "action": "validate",
      "confidence": 0.92,
      "issues_found": []
    }
  ],
  "result": {
    "status": "success",             // success, escalated, failed
    "total_iterations": 2,
    "avg_confidence": 0.93,
    "human_review_needed": false
  }
}
```

Customize for your domain. What else should you track?
```

**Your turn:**
(Design your JSON schema here)

---

## Prompt #5: Integration with Your LLM

**What to do:** Design how you invoke this from your daily work.

```
You want to use this orchestrator in your actual workflow.

Define the integration:

1. HOW DO YOU INVOKE IT?
   Example: /refactor src/file.ts "description"
   Your way: [write command structure]

2. WHAT INFORMATION DOES THE USER GIVE?
   Example: File + description
   Your way: [what does user provide?]

3. WHAT DO YOU RETURN?
   Example: ✅ Success in 2 iterations OR ⚠️ Needs review
   Your way: [what does user see?]

4. HOW DO YOU KNOW IT'S WORKING?
   Example: Check logs, see confidence scores increase
   Your way: [how do you monitor?]

5. HOW DO YOU DEBUG IF IT FAILS?
   Example: Check Agent B validation logs
   Your way: [debugging strategy]

6. WHERE DOES STATE LIVE?
   Example: ~/.orchestrator/state.json
   Your way: [state location]

7. HOW OFTEN DO YOU REVIEW STATE?
   Example: Weekly stats review
   Your way: [review cadence]

Write your integration design:

COMMAND STRUCTURE:
[write your command]

DATA FLOW:
User → [you] → Orchestrator → Agents → [you] → User

MONITORING:
[how do you track success?]

DEBUGGING:
[how do you troubleshoot?]
```

**Your turn:**
(Design your integration here)

---

## After You Answer All 5

1. **Review your answers** — Do they fit together?
2. **Identify gaps** — What's unclear?
3. **Build a prototype** — Start with 2 agents, simple loop
4. **Test with real tasks** — See what breaks
5. **Iterate** — Refine based on experience

---

## Tips

✅ **Be specific**
- Don't say "validate code" — say "check for null pointers and type errors"

✅ **Start small**
- 2-3 agents is enough to learn the pattern

✅ **Test mentally**
- Before building, walk through edge cases in your head

✅ **Document assumptions**
- "Agent A assumes the user description is clear" — what if it's not?

---

## What's Next?

Once you've answered all 5 prompts:

1. Implement your orchestrator (use any language)
2. Test with real tasks
3. Track state
4. Refine based on patterns

See [`GUIDE.md`](./GUIDE.md) for the full walkthrough.
