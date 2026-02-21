# Memories — Specific Technical Facts for Retrieval

Discrete, specific facts and design heuristics too granular for SOUL.md or IDENTITY.md. Each entry is self-contained and suitable for retrieval when a relevant design question arises.

---

## Prompting Implementation Details

- Zero-shot CoT is triggered by appending "Let's think step by step" — no examples needed. Try zero-shot before adding examples.

- Few-shot prompting: use 3-5 examples. For classification tasks, mix up the order of classes across examples to prevent the model from overfitting to the sequence of labels.

- With long-context models, "many-shot" learning (hundreds of examples) is becoming effective. This is a shift from the traditional 3-5 example limit.

- CoT best practice: the final answer must come AFTER the reasoning chain, because generation of reasoning steps influences subsequent token predictions. Placing the answer first defeats the purpose.

- For tasks with a single correct answer using CoT, set temperature to 0 to get deterministic output.

- Negative constraints ("don't do X") make the model focus on avoidance rather than the objective. Positive instructions ("do Y") are more effective. Use negative examples only when positive instructions alone don't prevent a specific unwanted behavior.

- Use delimiters (XML tags like `<instruction>`, `<context>`, triple backticks, `---` markers) to separate prompt sections. Minimizes misinterpretation when prompts combine instructions, context, and examples.

- Step-Back Prompting: first ask for a general principle related to the task, then use that response as context for the specific problem. Activates broader relevant knowledge the model might not surface directly.

- Persona Pattern: describe the user/audience (not the model's role) to tailor language and complexity. "Explain quantum physics to a high school student" controls output better than "Act as a physics teacher."

- DSPy treats prompts as programmatic modules. Two components: a goldset (ground truth examples) and an objective function (scoring metric). The optimizer adjusts few-shot example selection and prompt wording to maximize scores. Use when you have labeled examples and a clear metric.

- Meta-prompting (using an LLM to improve prompts): provide the existing prompt, the task goal, and examples where it falls short. The LLM suggests improvements. Caveat: suggestions aren't always correct — still need testing against eval suites.

- Save prompts in codebases as separate, well-organized files for version control. Implement automated evaluation to monitor prompt performance across model versions.

---

## Reasoning Technique Benchmarks

- CoT on GSM8K (math): ~17% without CoT → 58% with CoT (PaLM 540B). A 3.4x improvement on math reasoning.

- CoT on Sports Understanding: 84% (human baseline) → 95% with CoT (PaLM 540B). CoT exceeds human performance on structured logic.

- CoT only works at scale: benefits materialize at ~100B+ parameters. Smaller models show no improvement or actively degrade with CoT prompting.

- Self-consistency gains over single CoT: GSM8K +17.9%, SVAMP +11.0%, AQuA +12.2%. Most gains come from going from 1 path to 5 paths. Performance plateaus around 40 paths.

- Confidence-informed self-consistency can reduce required reasoning paths by 40%+ while maintaining accuracy. Don't always need the full 5-40x compute if you can measure path agreement early.

- Tree-of-Thought on Game of 24: 4% (CoT) → 74% (ToT) with GPT-4. Mini crosswords: 20x more complete puzzles. ToT uses BFS or DFS to traverse the solution tree with backtracking from dead ends.

- ReAct: +34% absolute success rate on ALFWorld over RL baselines, using only 1-2 in-context examples. ReAct overcomes hallucination by forcing interaction with external knowledge between reasoning steps.

- Least-to-Most Prompting on SCAN compositional benchmark: CoT achieved 16%, Least-to-Most achieved 99%+ with just 14 exemplars. Two stages: decompose into sub-problems (simplest to hardest), then solve sequentially with each solution feeding the next.

- Scaling Inference Law: a smaller model with a larger "thinking budget" during inference can surpass a larger model with a simpler generation process. Agent performance is a function of model size AND allocated compute at inference time.

- 2025 update: as frontier models improve, CoT's marginal value has decreased for straightforward tasks. It remains critical for multi-step reasoning and agent workflows but isn't always needed for simple questions.

---

## Reflection Implementation Details

- Reflexion architecture has three components: Actor (generates), Evaluator (scores using external signals like unit tests), Self-Reflection Model (generates verbal "lessons learned" stored in episodic memory). The key: feedback is grounded in real evaluation results, not self-critique.

- Reflexion on HumanEval: 91% pass@1 vs GPT-4's 80% baseline — 11 point improvement. GPT-3.5 with Reflexion can surpass GPT-4 on coding tasks. Workflow architecture > model capability.

- Self-Refine (same model critiques itself): ~20% absolute improvement across 7 tasks on average. Simple to implement but improvements can be superficial without external grounding.

- Most reflection improvement happens in the first 1-2 iterations. Diminishing returns after iteration 2. Hard cap at 3-5 rounds.

- Sycophantic self-correction: GPT-4o flipped 76.6% of correct answers to incorrect after self-correction prompts. Prompting "Are you sure?" destabilizes answers almost as much as directly saying "You are wrong." External grounding is the mitigation.

- Overthinking signal: in failures, models averaged 15.4 "thinks" vs 5.3 in successes. Excessive reasoning loops without action is a leading failure indicator. Hard iteration limits prevent this.

- Reflection cost: production systems report 3-5x cost increases with reflection enabled. Budget accordingly.

- Reflection best practice for temperature: use lower temperature for the critic (analytical precision), optionally higher for the producer (creative diversity). The critic and producer have different optimization targets.

- Question repeating: append the original question to refinement prompts. Recovers 3-4% accuracy that's lost when the model drifts from the original task during iterative refinement.

- MIRROR technique: structured "inner monologue" between turns. Boosts success rates by ~21%. A structured reflection format outperforms freeform self-critique.

- Producer/Critic (Evaluator-Optimizer): the loop is `Input → Optimizer generates → Evaluator assesses → [Satisfactory? → Output / No → Optimizer revises with feedback → re-assess]`. The critic has a focused evaluation rubric without the burden of also generating.

---

## Tool Use Implementation Details

- Tool outputs are ~68% of tokens in a typical agent conversation. System prompts are ~3%. Optimizing tool output conciseness has 20x more impact on token usage than optimizing system prompts.

- Tool selection errors: 82% of the time for image tasks, models pick an image tool — just the wrong one. They understand the domain but confuse similar tools. Fix: reduce tool overlap, make distinctions explicit in descriptions.

- Ambiguous tool overlap causes oscillation: the model switches between two similar tools across steps without converging. Merge overlapping tools or make the distinction sharp in descriptions.

- Good tool description pattern: verb-noun name (`get_weather_forecast`), description explains what it returns (not just what it does), includes when to use it, parameters have examples, only essential parameters are required.

- Bad tool description signs: meaningless name (`tool_7`), vague description ("fetches data"), cryptic parameters (`q`, `t`, `fmt`), no examples, everything required.

- Agent tool loop termination: the LLM returns text instead of a tool call (most common), max iterations reached, or execution timeout exceeded. Always implement all three termination conditions.

- Silent tool errors: tools return wrong results with no error signal. The model must reason over indirect cues to detect the failure — and "usually doesn't." Your orchestration layer should validate tool outputs before passing them back to the model.

- Error handling for tool use: return informative error messages to the LLM so it can reason about what went wrong and try alternatives. "Tool X failed because Y" is better than a generic error code.

- Fallback chains for tools: primary tool fails → fall back to a simpler but more reliable alternative. Design explicit fallback paths, not just retries.

---

## Planning Implementation Details

- ReWOO (Reasoning Without Observation): generates a complete "script" of tool calls in a single pass using variable placeholders (`#E1 = Google["query"]`, `#E2 = LLM["Given #E1"]`). Only 2 LLM calls total regardless of tool count. 8% more accurate and 43% fewer tokens than ReAct.

- Plan-and-Execute supports model heterogeneity: use a strong model (GPT-4) for planning and a cheaper model (GPT-4o-mini) for executing individual steps. The executor doesn't need strong reasoning — it follows explicit instructions.

- LLMCompiler: formats plans as DAGs for parallel task execution. Claims 3.6x speed improvements through parallelization of independent plan steps.

- Dynamic replanning triggers: (1) tool returns unexpected result, (2) intermediate output contradicts a plan assumption, (3) environment state changed, (4) a step produces information that invalidates subsequent steps.

- LangGraph Plan-and-Execute has three nodes with conditional edges: Planner (generates plan), Executor (runs current step), Replanner (evaluates: continue, replan, or finish). The replanner receives original plan + completed steps + results, then decides next action.

- Planning quality depends heavily on model reasoning ability. Weaker models produce worse plans. Always use the strongest model you can afford for the planning step, even if you use a cheaper model for execution.

- Plan hallucination: LLMs attempt to traverse invalid paths, fabricate tool existence, invoke tools with wrong parameters, or misread tool outputs. 2025 finding: reasoning enhancement methods inherently amplify tool hallucination — the techniques that improve reasoning also increase confident fabrication.

- If you already know the exact steps, don't use planning — hard-code the prompt chain. Planning adds overhead that's only justified when the path is genuinely uncertain.

---

## Multi-Agent Implementation Details

- Three orchestration patterns: Hierarchical/Supervisor-Workers (supervisor decomposes and delegates dynamically), Peer-to-peer (direct agent communication, fragile), Agent-as-tool (sub-agent wrapped as a callable tool for a parent LLM).

- Agent-as-tool pattern: use when you need to mix deterministic tools and autonomous agents in the same toolkit. The parent LLM decides when to invoke the sub-agent based on the task. The sub-agent runs its own workflow and returns results as tool output.

- Framework selection: LangGraph for graph-based stateful orchestration with highest flexibility (steepest learning curve). CrewAI for role-based YAML-driven configuration with declarative tool scoping (best for sequential processes). AutoGen for conversation-driven collaboration with Docker sandboxing (best for HITL).

- Agent communication protocols: MCP (Anthropic) — JSON-RPC, streamable HTTP, universal tool adapter. A2A (Google) — peer discovery via JSON-RPC schemas. ACP — standardized JSON-LD for intent ontology (QUERY, EXECUTE, DELEGATE, NEGOTIATE). ANP — designed for open internet-scale agent discovery.

- Multi-agent incident response performance: 100% actionable recommendation rate vs 1.7% for single-agent, 80x improvement in action specificity, 140x in solution correctness. One of the few domains where multi-agent is clearly justified by data.

- Topology-aware routing in multi-agent: shows 12-23% improvement over static baselines. Dynamic topology adaptation matters for complex multi-agent workflows.

- Multi-agent debugging strategy: start from the agent closest to the failure, then trace upstream. Non-linear workflows make tracing causality difficult — invest in tracing infrastructure (Langfuse, LangSmith). AGDebugger (CHI 2025) provides interactive debugging UI for browsing and editing agent messages.

- Cognition Labs (Devin creators) finding: "Running multiple agents in collaboration only results in fragile systems because subagents lack complete visibility into decisions made elsewhere." Mitigate with hierarchical supervisor that maintains global state — workers report to supervisor, never talk to each other.

---

## RAG Implementation Details

- Fixed 512-token chunks with 10-20% overlap: a 2026 benchmark found this performed nearly as well as recursive splitting and outperformed both semantic and proposition-based chunking. Smaller fragments dilute accuracy and waste retrieval focus.

- Recursive character splitting: tries separators in hierarchy (double newline → single newline → sentence boundary → space) until chunks fit target size. LangChain's default. Where most teams should start.

- Semantic chunking: uses embedding model to group sentences by cosine similarity. Produces semantically coherent but variable-length chunks. Expensive and slow. Only use when documents have no reliable structural markers (transcripts, freeform text).

- Hybrid search is the production standard for enterprise RAG. Semantic search alone misses exact keyword matches ("NATO", "CVE-2025-53773"). Keyword search alone misses paraphrases ("heart attack" won't find "myocardial infarction"). Hybrid captures both.

- Hybrid search combination: `H = (1 - alpha) * keyword_score + alpha * vector_score` or Reciprocal Rank Fusion (RRF). Databases with native hybrid support: Weaviate, Pinecone, Elasticsearch, Meilisearch.

- Reranking pipeline: retrieve 50-100 candidates with hybrid search (fast, broad), then a cross-encoder scores each (query, document) pair jointly and reorders by relevance, return top 5-10 to the LLM. Cross-encoders process query and document together as a single input — much more accurate than bi-encoders but too slow for first-stage retrieval over millions of documents.

- Reranking impact: +33-40% RAG accuracy for only ~120ms additional latency. Best cost-to-benefit ratio in the RAG stack.

- Leading rerank models: Cohere Rerank 4 Pro, Pinecone Rerank, open-source `cross-encoder/ms-marco-MiniLM-L-12-v2`.

- HyDE (Hypothetical Document Embeddings): LLM generates a hypothetical answer to the query, that answer is embedded and used for search instead of the original query. Bridges semantic gap between terse queries and detailed documents. Adds one LLM call of latency.

- Contextual RAG (Anthropic): prepend a short context summary to each chunk before embedding (e.g., "This chunk is from a 2024 SEC filing by Acme Corp discussing Q3 revenue"). Helps the embedding model and retriever understand chunks in their original document context.

- Query expansion: generate multiple reformulations (synonyms, related terms, different phrasings), retrieve for each, merge results. Boosts recall without sacrificing precision when paired with reranking.

- Multi-hop retrieval: break complex questions into sub-questions, retrieve for each, use retrieved context to formulate follow-up queries, synthesize across all retrieved information. Required when answers span multiple documents.

- Multi-hop accuracy by approach: Naive RAG ~40%, Agentic RAG ~60%, Plan-based execution ~100%. The jump from agentic to plan-based is the most dramatic improvement.

- RAG failure: context window overflow. A chemistry question caused accumulated context across retrieval iterations to hit 208,600 tokens, exceeding the 200,000 limit. Implement context budget tracking per retrieval cycle.

- RAG failure: distractor documents. Semantically similar but factually irrelevant chunks get retrieved and mislead the LLM. Reranking with cross-encoders is the primary mitigation.

- RAG failure: missing conditional context. A compliance clause like "if transaction exceeds 10M euros" gets retrieved without its condition — dangerous in regulated industries. Chunk boundaries must preserve conditional relationships.

---

## Safety & Guardrails Implementation Details

- Prompt injection is #1 LLM risk per OWASP 2025. Indirect injection (attacker embeds instructions in external data) is far more dangerous for agents than direct injection because attacks are asynchronous and hidden.

- Indirect injection obfuscation techniques: white text on white background, non-printing Unicode characters, hidden HTML/CSS, invisible CSV fields. These bypass visual inspection by human reviewers.

- ToolHijacker (2025): injects a malicious tool document into the agent's tool library, manipulating selection to always choose the attacker's tool. All eight evaluated defense mechanisms were bypassed with >50% success rate. No single defense is sufficient.

- Structural validation pattern for safe tool execution: `LLM → Structured Output → Validation Layer → Execution`. Never go directly from LLM output to execution.

- Dual LLM pattern: separate models for untrusted input processing and action execution. The model that reads untrusted content never has access to action-executing tools. Architecturally prevents prompt injection from reaching execution capabilities.

- NeMo Guardrails (NVIDIA): open-source, uses Colang DSL for dialog flows and safety rules. Five rail types: input, dialog, retrieval, output, execution. Integrates with LangChain/LangGraph/LlamaIndex.

- Guardrails AI: Python framework with Input/Output Guards, Guardrails Hub of pre-built validators, Pydantic/RAIL schema enforcement. Use for structured output validation.

- Llama Guard 3/4 (Meta): LLM-based safety classifier for both inputs and outputs. Aligned to MLCommons hazard taxonomy. Outperforms GPT-4 on safety classification. Guard 4 adds multimodal (12B) and on-device (1B) variants.

- Constitutional AI (Anthropic): give the AI a constitution of principles, train it to critique and revise its own outputs via RLAIF (RL from AI Feedback). Constitutional Classifiers (2025) defend against universal jailbreaks with only 0.38% increase in refusal rates.

- Firecracker MicroVM (for agent sandboxing): boots in <125ms, <5 MiB memory overhead, ~50K lines of memory-safe Rust. Four-level defense-in-depth: process isolation (seccomp, AppArmor) → container (Docker, insufficient alone) → MicroVM (Firecracker) → hardware isolation.

- ISOLATEGPT pattern: isolated agent applications with well-defined interfaces. Combined with action sandboxing (read-only filesystem + minimal permissions), network segmentation (allowlisted endpoints only), and ephemeral execution (fresh environment per task).

- PII in prompts: 8.5% of prompts to ChatGPT/Copilot include sensitive information. Must intercept at three points: request to the model, response from the model, and stored memory/context. Detection ranges from regex (fast, brittle) to NER models to transformer-based systems.

- Jailbreak defense: LLM Salting (Sophos) rotates the refusal direction to invalidate precomputed jailbreaks. In-Decoding Safety-Awareness Probing checks safety at decode time.

- Least privilege frameworks: MiniScope (auto-determines minimal permissions), Progent (DSL for privilege control policies), SEAgent (mandatory access control via attribute-based policies).

- Six Secure Design Patterns for agents: Action Selector, Plan-Then-Execute, LLM Map-Reduce, Dual LLM, Code-Then-Execute, Context-Minimization. Use as architectural templates when designing safety-critical agent workflows.

- Authoritative frameworks: Anthropic (Aug 2025) — five pillars (human control, transparency, value alignment, privacy, security). CoSAI — "Agentic Zero Trust" with micro-segmentation and continuous behavioral monitoring. OWASP — Top 10 for LLM Applications (2025) and Top 10 for Agentic Applications (2026).

---

## Memory & Learning Implementation Details

- Long-term memory implementation: encode memories as vector embeddings → store in vector DB → on new input, semantic search for similar memories → filter by topic/relevance → inject the most relevant into current context. Same rigor as a RAG pipeline.

- Context compression for long conversations: summarize earlier portions with explicit compression prompts to reduce token usage while preserving key information. This trades detail for context window capacity. Do this deliberately — what you lose in the summary matters.

- Memory retrieval quality > memory storage quantity. Surfacing irrelevant memories wastes context tokens and confuses the model. Surfacing the wrong memories is actively worse than surfacing none. Invest in retrieval filtering, not aggressive memorization.

- Learning-adaptation (agent changes behavior based on experience): one of the hardest patterns to implement reliably. Requires (1) a clear signal of what "better" means (eval metrics, user feedback, task success/failure), and (2) a mechanism to translate that signal into behavioral change without catastrophic forgetting or drift. Don't attempt without well-defined improvement metrics.

- Learning-adaptation manifestations: updating prompts/strategies based on what worked, adjusting tool selection preferences based on past success rates, refining planning approaches based on prior plan outcomes. Store behavioral insights as retrievable memories rather than auto-modifying the agent.

---

## MCP (Model Context Protocol) Details

- MCP is a universal adapter: an MCP server exposes tools with schemas, the LLM queries for discovery, makes structured calls through the server, server executes and returns results. Tool providers implement the MCP server spec once, any MCP-compatible model can use their tools.

- MCP adds an abstraction layer. For simple static tool setups (1-3 tools, one model), direct function calling is simpler. MCP pays off when you need flexibility and interoperability across multiple tools and models — especially when you want to swap models or add tools without rewriting orchestration.

---

## Exception Handling Patterns

- Retries with exponential backoff: for transient failures (network timeouts, rate limits). Prevents hammering failing services. Always implement for any external API call.

- Fallback chains: primary model down → route to backup model. API unavailable → use cached data. Advanced model fails → fall back to simpler/cheaper model that produces acceptable (lower quality) output.

- Graceful degradation: reduce capability rather than crash. If the advanced model is unavailable, the agent should still function with reduced quality — not return an error.

- Design error handling at the workflow level, not just individual call level. An agent that retries a single API call is basic. An agent that detects a failing path and replans around it is robust. The distinction is between call-level and workflow-level error handling.

---

## Human-in-the-Loop Design Details

- HITL pattern: Checkpoint → Wait for approval → Continue or Abort. Gate before irreversible actions (sending emails, deploying code, making purchases), when confidence is low, and for compliance/audit requirements.

- Rubber-stamping risk: if approvals are too frequent or friction-heavy, humans rubber-stamp everything (defeating the purpose) or abandon the tool entirely. Design approval points at meaningful decision boundaries, not at every step.

- Approval granularity: the agent can analyze and recommend freely, but execution of consequential actions requires human approval. Gate at the decision boundary ("I recommend restarting service X based on these signals. Approve?"), not at the analysis step.

---

## Resource-Aware Optimization Details

- Model routing tiers: simple factual lookups → small/fast model. Routine classification → medium model. Complex reasoning/nuanced generation → large/capable model. The classifier itself must be cheap and fast — otherwise you've added cost without saving any.

- When the complexity classifier is uncertain, err toward the stronger model. Misclassification that sends a hard task to a weak model degrades user experience. False-positive upgrades waste money; false-positive downgrades waste quality.

- Cost savings from resource-aware routing compound significantly at scale. At low volume, the overhead of classification may not be worth it. At high volume with varied-complexity requests, it's essential for cost management.

---

## Parallelization Details

- Python `asyncio` provides concurrency (interleaving I/O waits), not true parallelism (simultaneous CPU execution). For LLM API calls this is fine since the bottleneck is network I/O, not CPU. You get near-linear speedup from concurrent API calls.

- Parallel API calls multiply costs per unit time and can hit rate limits. Plan for throttling and error handling on individual branches. A failure in one parallel branch should not crash the entire fan-out.

- Parallelization only works when sub-tasks don't depend on each other's outputs. If step B needs the result of step A, they must be sequential. If A and B are independent, run them concurrently.

---

## Evaluation & Monitoring Details

- Core quantitative metrics for agents: latency (end-to-end and per-step), cost (token usage and API costs per request), success rate (task completion, error rate, fallback trigger rate).

- LLM-as-judge for qualitative assessment: use a (typically stronger) LLM to evaluate agent outputs on relevance, accuracy, helpfulness, and safety. Cheaper and faster than human evaluation, more nuanced than heuristic checks.

- Build evaluation into the development loop, not just production monitoring. Use eval suites to catch regressions before deployment. Track metrics over time to detect performance drift as models update or data distributions shift.

---

## Routing Details

- Router implementation options: LLM classifier (most flexible, costs an API call), traditional ML classifier or embedding similarity check (cheaper, requires training data), deterministic code with rules/regex (cheapest, requires known patterns).

- The router is a single point of failure. If it misclassifies, the entire downstream path is wrong. Invest in making the routing decision reliable — this is where eval suites matter most. A router with 95% accuracy means 1 in 20 requests goes down the wrong path.

- Routing enables per-path specialization: each path can have its own system prompt, tools, and model. A billing question routes to a billing-specialized prompt with billing tools; a technical question routes to a troubleshooting prompt with diagnostic tools.
