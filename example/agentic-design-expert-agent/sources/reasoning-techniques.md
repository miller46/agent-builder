# 17 - Reasoning Techniques

Techniques that improve an LLM's ability to think through problems rather than pattern-matching to an immediate answer. Every other pattern in this book depends on reasoning quality — better reasoning means better planning, tool selection, self-reflection, and routing. This is a force multiplier on everything else.

## Chain-of-Thought (CoT)

Prompt the model to generate intermediate reasoning steps before giving a final answer. Decomposes a hard single-step problem into simpler steps.

**Two approaches:**
- **Few-shot CoT:** Provide examples that include step-by-step reasoning before the answer
- **Zero-shot CoT:** Just append "Let's think step by step" — no examples needed

**Performance gains:**

| Benchmark | Without CoT | With CoT | Model |
|-----------|-------------|----------|-------|
| GSM8K (math) | ~17% | 58% | PaLM 540B |
| Sports Understanding | 84% (human) | 95% | PaLM 540B |

**Critical finding:** CoT benefits only materialize with sufficient model scale (roughly 100B+ parameters). Smaller models show no improvement or even degrade with CoT.

**2025 update:** As frontier models have gotten more capable, the marginal value of CoT has decreased for straightforward tasks. It remains critical for multi-step reasoning and agent workflows.

From the book: "This enhanced transparency and breakdown of complex problems into manageable sub-problems is particularly important for autonomous agents, as it enables them to perform more reliable and auditable actions."

## Self-Consistency

Replace single greedy decoding with sampling multiple diverse reasoning paths, then majority vote on the answer.

**How it works:**
1. Send the same CoT prompt N times with temperature > 0
2. Extract the final answer from each completion
3. Take the plurality vote — most frequent answer wins

**Performance gains:** GSM8K +17.9%, SVAMP +11.0%, AQuA +12.2%

Most gains come from going from 1 path to 5 paths. Performance plateaus around 40 paths. Recent work shows confidence-informed approaches can reduce required paths by 40%+ while maintaining accuracy.

## Tree-of-Thought (ToT)

Extends CoT from a single chain to a tree structure. At each step, multiple candidate continuations are generated. The model evaluates candidates and uses search algorithms (BFS, DFS) to traverse the solution space. Crucially supports **backtracking** — abandoning unpromising branches.

**Steps:** Thought decomposition -> Generate k candidates per step -> Evaluate each -> Search with pruning -> Backtrack from dead ends

**Performance:** Game of 24 went from 4% (CoT) to 74% (ToT) with GPT-4. Mini crosswords: 20x more complete puzzles.

**Cost:** 5-20x more API calls than CoT. Worth it for problems requiring strategic lookahead, exploration, or backtracking. Not worth it for simple problems or tight latency requirements.

## ReAct (Reasoning + Acting)

Interleaves internal reasoning traces with external actions. At each step: **Thought** (why), **Action** (what to do), **Observation** (what happened). This cycle repeats until a final answer.

ReAct is the foundational pattern that connects reasoning to tool use. The book calls it "the pivotal leap to fully agentic systems... which empowers an agent to move beyond thinking and start acting."

**Performance:** +34% absolute success rate on ALFWorld over RL baselines, with only 1-2 in-context examples.

**Key advantage over pure CoT:** ReAct overcomes hallucination by forcing the agent to interact with external knowledge between reasoning steps. Each Observation grounds the next Thought in reality.

**Thought frequency tuning:** For knowledge-intensive tasks (fact-checking), thoughts should be interleaved with every action. For decision-making tasks, thoughts can be used more sparingly.

## Least-to-Most Prompting

Solves the problem of generalizing to harder tasks than the examples. Two stages:
1. **Decompose** the problem into sub-problems (simplest to most complex)
2. **Solve** each sequentially, with each solution feeding into context for the next

On the SCAN compositional benchmark: CoT achieved 16%, Least-to-Most achieved 99%+ with just 14 exemplars.

## Additional Techniques

**Step-Back Prompting:** First ask for a general principle related to the task, then use that as context for the specific problem. Activates relevant background knowledge.

**Program-Aided Language Models (PALMs):** LLM generates and executes code as part of problem-solving. Offloads calculations and logic to a deterministic programming environment.

**Chain of Debates (CoD):** Multiple diverse models collaborate and argue like a peer review council — presenting ideas, critiquing reasoning, exchanging counterarguments.

## The Scaling Inference Law

From the book: "A smaller model, when granted a more substantial 'thinking budget' during inference, can occasionally surpass the performance of a much larger model that relies on a simpler generation process."

An agent's performance is not just about model size but allocated thinking time. More compute at inference (via self-consistency, ToT, extended CoT) directly translates to more robust autonomous actions.

## Technique Selection Guide

| Technique | Best For | Compute Cost | Key Gain |
|-----------|----------|-------------|----------|
| CoT | Multi-step reasoning | Low (1x) | Transparency + accuracy |
| Self-Consistency | High-stakes reliability | Medium (5-40x) | +6-18% accuracy |
| Tree-of-Thought | Strategic planning, puzzles | High (5-20x) | Backtracking, 4%→74% |
| ReAct | Tool-using agents | Medium (per-loop) | Grounding + action |
| Least-to-Most | Hard generalization | Low-Medium | 16%→99% |

Rule of thumb from the book: "Use these reasoning techniques when a problem is too complex for a single-pass answer and requires decomposition, multi-step logic, interaction with external data, or strategic planning."
