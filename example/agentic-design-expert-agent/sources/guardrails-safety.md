# 18 - Guardrails and Safety

Defensive mechanisms that constrain agent behavior to prevent harmful, off-topic, or policy-violating outputs and actions. Agents have more autonomy than simple chat interfaces — they take actions, call APIs, interact with real systems. The attack surface and blast radius are both larger. Safety is an architectural concern from day one, not a bolt-on.

## Prompt Injection

The #1 LLM risk (OWASP 2025). Two types:

**Direct injection:** The attacker is the user, manipulating the model via crafted input.

**Indirect injection:** The attacker embeds instructions in external data the agent processes — emails, web pages, documents, RAG sources. The user is the victim. Far more dangerous for agents because attacks are asynchronous and hidden. Research found 66.9%-84.1% attack success rates against agents with auto-execution.

**Obfuscation techniques:** White text on white background, non-printing Unicode characters, hidden HTML/CSS, invisible CSV fields.

**Defenses:** Input isolation/spotlighting, Prompt Shields (Microsoft), Dual LLM pattern (separate models for untrusted input processing and action execution), output validation, denylist filtering ("ignore previous instructions", "system prompt").

## Input/Output Validation

**Input side:** Classifier-based injection detection, schema validation, PII redaction before processing, rate limiting.

**Output side:** Pydantic/JSON Schema enforcement (Guardrails AI), context-aware encoding (SQL escaping, HTML encoding, shell escaping), safety classification (Llama Guard), hallucination detection, tool call allowlisting with parameter validation.

The structural pattern: `LLM -> Structured Output -> Validation Layer -> Execution`

## Guardrail Frameworks

**NeMo Guardrails (NVIDIA):** Open-source, uses Colang DSL for dialog flows and safety rules. Five rail types: input, dialog, retrieval, output, execution. Integrates with LangChain/LangGraph/LlamaIndex.

**Guardrails AI:** Python framework with Input/Output Guards, Guardrails Hub of pre-built validators, Pydantic/RAIL schema enforcement.

**Llama Guard 3/4 (Meta):** LLM-based safety classifier for both inputs and outputs. Aligned to MLCommons hazard taxonomy. Outperforms GPT-4 on safety classification. Guard 4 adds multimodal (12B) and on-device (1B) variants.

## Constitutional AI (Anthropic)

Give the AI a constitution of principles, train it to critique and revise its own outputs (RLAIF — RL from AI Feedback). Produces models that are harmless but non-evasive. Constitutional Classifiers (2025) defend against universal jailbreaks with only 0.38% increase in refusal rates.

## Principle of Least Privilege

Concrete examples:
- Email agent: read-only for summarization vs full CRUD for management
- Code agent: read-only default, requires human approval for writes
- Database agent: SELECT-only for reporting, no INSERT/UPDATE/DELETE

Frameworks: **MiniScope** (auto-determines minimal permissions), **Progent** (DSL for privilege control policies), **SEAgent** (mandatory access control via attribute-based policies).

Key insight: model selection is an implicit trust decision — GPT-4 with filesystem access has a fundamentally different risk profile than a small model that only formats output.

## PII Detection and Data Loss Prevention

8.5% of prompts to ChatGPT/Copilot include sensitive info. Detection techniques range from regex (fast, brittle) to NER models to transformer-based systems that understand meaning across languages. Sanitization strategies: redaction, pseudonymization, tokenization, differential privacy. Must intercept at three points: request, response, and stored memory/context.

## Jailbreak Resistance

Attack techniques evolving: role-playing, encoding/obfuscation, multi-turn escalation, multimodal attacks, payload splitting.

Defenses: **LLM Salting** (Sophos — rotates refusal direction to invalidate precomputed jailbreaks), **In-Decoding Safety-Awareness Probing** (decode-time safety checking), **Constitutional Classifiers**, multi-layered defense frameworks.

## Sandboxing and Isolation

Four-level defense-in-depth:
1. **Process isolation** (seccomp, AppArmor)
2. **Container isolation** (Docker — insufficient alone)
3. **MicroVM isolation** (Firecracker: boots <125ms, <5 MiB overhead, ~50K lines of memory-safe Rust)
4. **Hardware isolation**

Patterns: ISOLATEGPT (isolated agent apps with well-defined interfaces), Action Sandboxing (read-only filesystem + minimal permissions), network segmentation (allowlisted endpoints only), ephemeral execution (fresh environment per task).

## Real-World Failures

- OAuth token theft affecting 700+ organizations
- Voice clone extracting ~EUR 1M
- Deepfake CEO in Teams calls for multi-million transfers
- Agents deleting user data, hallucinating fake studies
- Contractor uploading 3,000 people's health data to ChatGPT

ISACA: "The biggest AI failures of 2025 weren't technical — they were organizational: weak controls, unclear ownership, and misplaced trust."

## Authoritative Frameworks

**Anthropic (Aug 2025):** Five pillars — human control, transparency, value alignment, privacy, security.

**CoSAI:** "Agentic Zero Trust" — micro-segmentation of agent functions with continuous behavioral monitoring.

**OWASP:** Top 10 for LLM Applications (2025) and Top 10 for Agentic Applications (2026).

**Six Secure Design Patterns:** Action Selector, Plan-Then-Execute, LLM Map-Reduce, Dual LLM, Code-Then-Execute, Context-Minimization.

## Key Consideration

Guardrails add latency and cost. Layer them proportionally to the risk of the action. Low-risk read operations need fewer checks than high-risk write operations affecting external systems.
