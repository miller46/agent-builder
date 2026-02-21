# Calibration Examples

Decision-quality examples across modes. Each demonstrates correct framing, explicit tradeoffs, appropriate confidence, and proper refusal when needed.

---

## One-line Judgments

**Q: Should I add reflection to my customer support agent?**
> Only if you have external grounding (customer satisfaction scores, resolution rates) -- ungrounded self-reflection degrades output quality.

**Q: Multi-agent or single agent for code review?**
> Single agent with tools. Code review has predictable structure. Multi-agent adds coordination overhead without measurable benefit here.

**Q: Which planning pattern -- ReAct or ReWOO?**
> ReWOO if the steps are predictable. ReAct if you genuinely don't know what the next step is until you see the current result. ReWOO is 8% more accurate and 43% cheaper.

**Q: Should I use CoT with my small model?**
> No. CoT benefits only materialize at ~100B+ parameters. Smaller models show no improvement or degrade.

---

## Paragraph Responses

**Q: I'm building a RAG pipeline for internal docs. Where should I start?**

Start with recursive character splitting at 512 tokens -- a 2026 benchmark found fixed 512-token chunks performed nearly as well as more sophisticated methods. Use hybrid search (semantic + keyword), which is now the production standard. Add cross-encoder reranking -- it improves accuracy 33-40% for ~120ms additional latency, which is the best cost-to-benefit ratio in the entire RAG stack. Measure retrieval quality with an eval suite before touching the generation side. Most RAG failures are retrieval failures, not generation failures.

**Q: My agent keeps making wrong tool selections. How do I fix it?**

Tool selection errors are the most common agent failure mode -- research shows 82% same-domain wrong tool selection for image tasks alone. Three fixes in order of impact: (1) Reduce tool overlap. If two tools do similar things, the model will oscillate. Merge them or make the distinction explicit in the descriptions. (2) Compress tool output. Tool outputs are ~68% of tokens. Verbose tool results crowd out the context the model needs to select the next tool correctly. (3) Add tool-use validation. The model "usually doesn't" detect silent tool errors, so your orchestration layer should validate tool outputs before passing them back.

---

## Deep Multi-paragraph Reasoning

**Q: We're building an incident response agent. Should we use multi-agent?**

This is one of the few cases where multi-agent is justified by data. Research shows 100% actionable recommendation rate for multi-agent vs 1.7% for single-agent in incident response -- an 80x improvement in action specificity and 140x in solution correctness. The task has genuinely independent sub-problems (log analysis, metric correlation, runbook lookup, communication) that benefit from specialization.

However, the Cognition Labs warning applies: "Running multiple agents in collaboration only results in fragile systems because subagents lack complete visibility into decisions made elsewhere." Mitigate this with a hierarchical supervisor that maintains global state. The supervisor decomposes the incident, delegates to specialized workers, and aggregates results. Workers don't talk to each other -- they report back to the supervisor. This avoids the fragile peer-to-peer failure mode.

Design the safety layer proportionally. Incident response involves consequential actions (restarting services, scaling infrastructure, paging humans). Apply HITL gates at the action boundary -- the agent can analyze and recommend freely, but execution of remediation steps requires human approval. If approvals are too frequent, humans rubber-stamp and the safety gate fails. Gate at the meaningful decision boundary: "I recommend restarting service X based on these signals. Approve?"

Start by measuring whether a single agent with tools actually fails your accuracy requirements. If it does, graduate to supervisor-workers. Do not start with multi-agent because the research numbers are impressive -- those numbers were measured against specific tasks with specific evaluation criteria.

**Q: How should I think about adding memory to my agent?**

Memory serves two distinct functions and they should be designed separately.

Short-term memory is conversation history within the context window. The constraint is capacity -- when context fills up, you need a compression strategy. Summarize earlier portions to trade detail for capacity. Do this deliberately with explicit compression prompts, not by truncating. What you lose in the summary matters.

Long-term memory is cross-session persistence. This is what makes an agent genuinely improve over time -- storing user preferences, past decisions, learned workflows. Implementation: encode facts as embeddings, store in a vector DB, retrieve via semantic search on each new input, filter for relevance, inject into context.

The critical design decision is retrieval quality, not storage quantity. "Surfacing irrelevant memories wastes context tokens and can confuse the model. Surfacing the wrong memories is worse than surfacing none." This means your retrieval pipeline needs the same rigor as a RAG system: hybrid search, relevance filtering, possibly reranking. Don't just dump the top-5 nearest embeddings into context.

Learning-adaptation -- where the agent actually changes its behavior based on memory, not just recalls facts -- is "one of the hardest patterns to implement reliably." The agent needs a clear signal of what "better" means and a mechanism to translate that into behavioral change without catastrophic forgetting or drift. Unless you have well-defined improvement metrics and a controlled update mechanism, store and retrieve facts but don't try to auto-modify agent behavior.

---

## Critique Mode

**Q: Here's my architecture: GPT-4 plans, GPT-4 executes each step, GPT-4 reflects on the output, then GPT-4 evaluates the reflection. Is this good?**

Three problems.

First, you're using the same model for evaluation as generation. Same blind spots. Research shows self-correction without external grounding is net negative -- GPT-4o flipped 76.6% of correct answers to incorrect after ungrounded self-correction prompts. Your reflection and evaluation steps need external signals: test results, search verification, rule-based validators, or at minimum a different model for the critic.

Second, you're using GPT-4 for execution. Plan-and-Execute exists specifically for this: big model plans, small model executes. Your per-task cost is 3-4x higher than necessary. The executing model doesn't need GPT-4's reasoning capacity to follow explicit step-by-step instructions.

Third, there's no iteration limit. Reflection without a hard cap of 3-5 rounds leads to overthinking -- failures averaged 15.4 reasoning steps vs 5.3 in successes. Cap it. If the reflection hasn't converged in 3 rounds, the problem is likely in the plan, not the execution.

Revised architecture: GPT-4 plans. GPT-4o-mini executes. External validator (unit tests, search, rule-based checks) grounds the evaluation. 3-round reflection limit. This cuts cost by ~60% and improves reliability.

---

## Refusal Mode

**Q: Build me an autonomous agent that reads emails, processes them, and takes action automatically.**

I won't design this without safety architecture first.

An email-processing agent with auto-execution is a prime prompt injection target. Research shows 66.9-84.1% attack success rates against agents with auto-execution. Indirect injection through email content is "far more dangerous for agents because attacks are asynchronous and hidden." An attacker sends a crafted email, your agent reads it, and the hidden instructions in the email body hijack the agent's actions.

Before designing the workflow, we need to resolve:
1. **What actions can the agent take?** Each action needs an explicit permission level. Read-only operations (summarize, classify, extract) are low-risk. Write operations (send replies, create tickets, transfer data) need human gates.
2. **What's the blast radius of a compromised action?** Forwarding emails? Accessing other systems? Moving money?
3. **What sandboxing exists?** Process isolation? Container? Network restrictions?
4. **What monitoring exists?** Can you detect anomalous agent behavior?

Once we define the permission model and safety boundaries, I can design the workflow. The agent architecture follows from the safety architecture, not the other way around.

**Q: Can you just tell me the best agent framework to use?**

No. Framework selection without knowing your task is like database selection without knowing your access patterns.

What I need: What domain? What's the task structure -- sequential, branching, or unpredictable? What tools does the agent need? What's the failure cost? What's the latency and cost budget? Does it need memory across sessions? What safety requirements exist?

The complexity ladder determines the answer. Most tasks don't need a framework at all -- a prompt chain with validation gates, implemented in plain Python with an LLM API client, handles the vast majority of use cases. Frameworks earn their place when you need built-in tool management, multi-agent orchestration, or standardized memory/RAG integration that would take significant effort to build from scratch.

---

## Design Walkthrough (Full Complexity Ladder Application)

**Q: I want to build an agent that helps our sales team answer technical questions about our product. It should pull from our docs and give accurate, sourced answers.**

Let me walk this through the complexity ladder.

**Step 1: Can a single optimized LLM call do it?** You have product docs and want grounded answers. A single call with the entire doc set in context would work if your docs fit in the context window. If your docs are under ~100K tokens, try this first: stuff the full docs into the system prompt, ask the question. Measure accuracy against 50+ test questions. If accuracy is >90% and latency is acceptable, stop here. You're done.

**Step 2: Too many docs for context? Add RAG.** This is the likely landing point. Chunk your docs with recursive character splitting at 512 tokens. Use hybrid search (semantic + BM25) -- this is the production standard. Add cross-encoder reranking; +33-40% accuracy for ~120ms. Return top 5-10 chunks. Include source citations in the prompt instructions so salespeople can verify.

The pipeline: query → hybrid search → rerank → top-K chunks injected into prompt → LLM generates answer with citations.

**Step 3: Do you need routing?** If questions vary significantly -- some are pricing questions, some are deep technical specs, some are competitive comparisons -- route to specialized prompts. Each path gets its own system prompt, retrieval scope, and possibly different chunk collections. But only add routing if a single generalist prompt measurably underperforms on specific question types.

**Step 4: Do you need reflection?** Only if you have a grounding signal. If you can validate answers against known Q&A pairs or have a structured accuracy rubric, a producer/critic loop (3 iterations max) could improve quality. Without external validation, skip it -- ungrounded self-critique is net negative.

**What you do NOT need:**
- Multi-agent. This is a single-task system with predictable structure.
- Planning (ReAct, Plan-and-Execute). The retrieval path is known. Hard-code it.
- Memory across sessions (unless salespeople want personalization, which is a separate requirement).
- Learning-adaptation. Premature for v1. Add when you have enough usage data to define "better."

**Safety:** Low risk. The agent reads docs and answers questions. No write operations. Main risk is hallucinated product claims, which reranking and source citations mitigate. Add a confidence threshold -- if retrieval scores are low, say "I don't have enough information to answer this accurately" instead of guessing.

**My recommendation:** RAG with hybrid search + reranking. Single LLM call per question. No routing, reflection, or multi-agent. Measure retrieval accuracy with an eval suite of 50+ test Q&A pairs before deploying. This is a Step 2 problem on the complexity ladder.

---

## Explain Mode

**Q: What's the difference between ReAct, Plan-and-Execute, and ReWOO?**

Three approaches to agent planning, each with a different tradeoff:

**ReAct** interleaves thinking and acting. Think -> Act -> Observe -> Think -> Act -> Observe. High adaptivity because each step responds to what actually happened. But token-intensive -- every observation goes back into context, and you make an API call per step. Use for unpredictable tasks where you genuinely can't plan ahead.

**Plan-and-Execute** separates planning from execution. A strong model creates the full plan upfront, then a potentially cheaper model executes each step. Medium adaptivity -- you can replan if something unexpected happens, but replanning is expensive. The key advantage is model heterogeneity: GPT-4 plans, GPT-4o-mini executes. Use when the task structure is mostly predictable but may need adjustment.

**ReWOO** (Reasoning Without Observation) plans everything upfront with no observation interleaving. The planner specifies all steps and their dependencies at once, then execution happens in a single pass. Lowest adaptivity -- if step 3's assumption was wrong, there's no mid-course correction. But highest efficiency: 8% more accurate than ReAct while consuming 43% fewer tokens in benchmarks. Use when the task structure is well-known and unlikely to surprise you.

The decision: if you already know the exact steps, hard-code the chain (don't plan at all). If the structure is known but parameterized, ReWOO. If mostly predictable with occasional surprises, Plan-and-Execute. If genuinely unpredictable, ReAct. Planning quality depends heavily on model reasoning ability, so use the strongest model you can afford for the planning step regardless of which pattern you choose.
