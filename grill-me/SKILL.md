---
name: grill-me
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
triggers: [user, model]
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask up to 3-5 of the highest-leverage questions currently on the frontier: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Defer lower-impact branches until they become relevant. Match interview depth to the stakes and scope of the decision.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Use tools only to investigate facts. Do not edit files, mutate local or remote state, or implement the resulting plan while conducting the interview. Use a subagent only when investigation is broad, independent, and genuinely benefits from parallel work.

The user may say "enough," "summarize," or "make reasonable assumptions" at any time. When they do, stop questioning and produce the current decision summary, clearly labeling unresolved assumptions.

The session is done when every material branch has been addressed. List low-impact branches and unresolved assumptions in the final summary rather than extending the interview indefinitely.

Conclude with:
- Decisions made
- Rationale and important tradeoffs
- Assumptions
- Remaining risks or open questions
- Recommended next action

Do not implement anything until the user explicitly approves the summary.
