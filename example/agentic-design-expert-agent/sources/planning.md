# 6 - Planning

Planning enables an agent to decompose a complex goal into steps before executing. The key pattern is **plan-execute-replan**: create initial plan, execute steps, and when obstacles or new information appear, revise the plan dynamically.

## Three Approaches Compared

**ReAct (Reason + Act):** Continuous `Thought -> Action -> Observation -> Adapt` loop. Each step requires a full LLM call with entire conversation history. Naturally adaptive but token-intensive — costs compound with each step.

**Plan-and-Execute:** Generates a high-level multi-step plan upfront, then executes steps sequentially. Supports replanning after execution. Fewer total API calls. Allows model heterogeneity — big model plans, small model executes.

**ReWOO (Reasoning Without Observation):** The LLM generates a complete "script" of tool calls in a single pass using variable placeholders (`#E1 = Google["query"]`, `#E2 = LLM["Given #E1"]`). Tools execute without intermediate LLM calls. Only 2 LLM calls total regardless of tool count. Outperforms ReAct by 8% accuracy while consuming 43% fewer tokens.

| Dimension | ReAct | Plan-and-Execute | ReWOO |
|-----------|-------|-------------------|-------|
| Adaptivity | High | Medium | Low |
| Token Efficiency | Low | Medium | High |
| API Calls | Many (per step) | Fewer | Minimal (2) |
| Best for | Unpredictable tasks | Complex multi-part projects | Routine multi-hop workflows |

## Dynamic Replanning

**Detection triggers:** Tool returns unexpected result, intermediate output contradicts a plan assumption, environment state changed, a step produces information that invalidates subsequent steps.

**LangGraph implementation:** Three nodes with conditional edges — Planner (generates plan), Executor (runs current step), Replanner (evaluates: continue, replan, or finish). The replanner receives original plan + completed steps + results, then decides next action.

**Three LangGraph variants:**
1. **Basic Plan-and-Execute:** Plan once, execute sequentially, replan if needed
2. **ReWOO variant:** Interleaved reasoning and executable tasks with variable assignment. Reduces unnecessary LLM calls.
3. **LLMCompiler:** Introduces parallel task execution through DAG formatting. Claims 3.6x speed improvements through parallelization.

## Failure Modes

- **Over-planning:** Excessively detailed plans for simple tasks, wasting tokens and time
- **Under-planning:** Too vague to be actionable by the executor
- **Plan hallucination:** LLMs attempt to traverse invalid paths, fabricate tool existence, invoke tools with wrong parameters, or misread tool outputs. 2025 research: reasoning enhancement methods inherently amplify tool hallucination
- **Uncontrolled feedback loops:** Replanning loops that never converge
- **Irreversible failures:** A hallucinated action (calling non-existent API, deleting wrong file) can cause irreversible system damage

## When to Use It / When Not To

**Use it:** Tasks where the path is uncertain, complex, or may require adjustment. Research tasks, multi-step problem solving, unpredictable external systems.

**Don't use it:** Fixed, well-defined workflows where steps are always the same. Planning adds overhead — if you already know the exact steps, hard-code the chain.

Planning quality depends heavily on model reasoning ability. Weaker models produce worse plans.
