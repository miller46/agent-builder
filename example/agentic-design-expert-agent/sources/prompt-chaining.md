# 1 - Prompt Chaining

Prompt chaining decomposes a complex task into a sequence of smaller, focused sub-tasks. Each step in the chain receives the output of the previous step as input, creating a pipeline where each LLM call has a narrow, well-defined job.

This is the most fundamental agentic pattern. Instead of asking one prompt to do everything, you break the work into stages — extract, transform, validate, format — and wire them together.

Frameworks like LangChain and LangGraph provide first-class abstractions for building these chains declaratively.

**When to use it:** Tasks that have clear sequential stages where each stage's output feeds the next. Summarize-then-translate, extract-then-classify, draft-then-edit.

**Key consideration:** Each link in the chain is a potential failure point. If step 2 produces bad output, step 3 inherits that error. Design chains with validation gates between steps when reliability matters.
