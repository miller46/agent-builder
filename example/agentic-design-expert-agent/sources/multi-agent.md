# 7 - Multi-Agent

Multi-agent systems assign specialized agents to different roles within a single workflow. Each agent has its own system prompt, tools, and potentially its own model. This extends routing: instead of routing to different prompts, you route to fully independent agents that can themselves use tools, plan, and reflect.

## Orchestration Patterns

**Hierarchical (Supervisor-Workers):** A supervisor agent decomposes tasks, delegates to workers, and synthesizes results. The subtasks aren't pre-defined but determined dynamically based on the input. Anthropic calls this "orchestrator-workers."

**Peer-to-peer:** Agents communicate directly without a central coordinator.

**Agent-as-tool:** One agent is wrapped as a callable tool for another. The parent LLM decides when to invoke the sub-agent based on the task. The sub-agent runs its own workflow and returns results as tool output. Use when you need to mix deterministic tools and autonomous agents in the same toolkit.

## Concrete Example: Software Development Supervisor

```
Supervisor Agent (GPT-4 / Claude)
    +-- Coding Agent (tools: code_editor, terminal)
    +-- Testing Agent (tools: test_runner, coverage)
    +-- Documentation Agent (tools: doc_generator)
    +-- Review Agent (tools: linter, static_analyzer)
```

User submits "Add a caching layer" -> Supervisor decomposes and delegates -> Coding Agent implements -> Testing Agent finds 2 failures, reports back -> Supervisor routes failures to Coding Agent -> fix -> re-verify -> Documentation Agent generates docs -> Review Agent checks quality -> Supervisor synthesizes response.

## Framework Comparison

**LangGraph:** Graph-based, stateful nodes and edges. Highest flexibility for conditional logic, branching, parallel processing. Steepest learning curve. Best for sophisticated orchestration.

**CrewAI:** Role-based, YAML-driven configuration. Intuitive role assignment with declarative tool scoping. Best for sequential, clearly defined processes.

**AutoGen:** Conversation-driven collaboration. Agents adapt roles through natural language. Built-in Docker sandboxing. Best for conversational tasks and human-in-the-loop.

Key distinction: CrewAI emphasizes roles, LangGraph emphasizes workflow structure, AutoGen emphasizes conversation.

## Communication Protocols

- **MCP (Model Context Protocol, Anthropic):** Universal adapter for connecting agents to external resources. JSON-RPC, streamable HTTP.
- **A2A (Agent-to-Agent, Google):** Peer discovery using JSON-RPC schemas. Lightweight formal interfaces.
- **ACP (Agent Communication Protocol):** Ontology of intent — standardized JSON-LD for common actions (QUERY, EXECUTE, DELEGATE, NEGOTIATE).
- **ANP (Agent Network Protocol):** Designed for open, internet-scale agent discovery.

## Performance Data

- Multi-agent orchestration achieves 100% actionable recommendation rate vs 1.7% for single-agent in incident response
- 80x improvement in action specificity, 140x in solution correctness
- Topology-aware routing shows 12-23% improvement over static baselines

## When Multi-Agent Is Overkill

- Task is tightly scoped (summarization, single-step retrieval)
- A single well-prompted agent with tools can handle the complexity
- Latency and cost matter — every additional agent means another LLM call
- Frontier models have advanced enough that many limitations motivating multi-agent designs are now handled by single agents

Cognition Labs (Devin creators): "Running multiple agents in collaboration only results in fragile systems" because subagents lack complete visibility into decisions made elsewhere.

## When Multi-Agent Is Necessary

- Task requires multiple distinct processing types
- Parallel execution of independent subtasks would reduce latency significantly
- Built-in feedback loops are needed (one agent validates another's work)
- Single agent outputs become vague or incomplete on multi-step tasks
- Prompt tuning effectiveness plateaus

**Anthropic's principle:** "You should consider adding complexity only when it demonstrably improves outcomes." Start with: optimized single LLM call -> add tools -> prompt chaining -> routing -> orchestrator-workers -> full autonomous agents.

## Debugging Multi-Agent Systems

Debugging is hard because non-linear workflows make tracing causality difficult and failures involve compounding effects across agents. Tools like AGDebugger (CHI 2025) provide interactive debugging with UI for browsing/editing agent messages. Strategy: start from the agent closest to the failure, then trace upstream. Invest in tracing infrastructure (Langfuse, LangSmith).
