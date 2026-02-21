# 8 - Memory Management

Agents need memory to maintain context across interactions and learn from past experience.

**Short-term memory:** The current session's conversation history and working state. Limited by context window size. This is what most chatbots use by default.

**Long-term memory:** Persistent storage of facts, preferences, successful workflows, and corrections that survive across sessions. This is what makes an agent genuinely improve over time.

**Implementation pattern for long-term memory:**
1. Encode memories as vector embeddings
2. Store in a vector database
3. On new input, search for semantically similar memories
4. Filter by topic/relevance
5. Inject the most relevant memories into the current context

**Context compression:** When conversations grow long, summarize earlier portions to reduce token usage while preserving key information. This trades detail for context window capacity.

**When to use it:** Any agent that interacts with the same user or domain repeatedly and would benefit from remembering prior interactions, corrections, or learned preferences.

**Key consideration:** Memory retrieval quality is critical. Surfacing irrelevant memories wastes context tokens and can confuse the model. Surfacing the wrong memories is worse than surfacing none.
