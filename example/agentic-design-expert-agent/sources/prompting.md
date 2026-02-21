# Appendix A - Advanced Prompting Techniques

## Core Principles

### Clarity and Specificity
Instructions must be unambiguous. Define the task, desired output format, and limitations. Avoid vague language — what is confusing to you is confusing to the model.

### Conciseness
Specificity should not compromise conciseness. Direct phrasing, active verbs. Effective verbs: Act, Analyze, Categorize, Classify, Compare, Contrast, Create, Define, Describe, Evaluate, Extract, Find, Generate, Identify, List, Measure, Organize, Parse, Predict, Provide, Rank, Recommend, Return, Retrieve, Rewrite, Select, Show, Sort, Summarize, Translate, Write.

### Instructions Over Constraints
Positive instructions > negative constraints. Specifying what you want is more effective than listing what you don't want. Excessive constraints make the model focus on avoidance rather than the objective.

### Experimentation and Iteration
Prompt engineering is iterative. Draft, test, analyze output, identify shortcomings, refine. Document attempts — slight phrasing changes, temperature adjustments, and model variations yield different results.

---

## Basic Techniques

### Zero-Shot
No examples. Relies entirely on the model's pre-training. Use for tasks the model has seen extensively — simple QA, completion, basic summarization. Try this first.
```
Translate the following English sentence to French: 'Hello, how are you?'
```

### One-Shot
Single example of input and desired output. Use when the output format or style is specific or uncommon.
```
Translate:
English: 'Thank you.'  Spanish: 'Gracias.'
English: 'Please.'     Spanish:
```

### Few-Shot
3-5 examples of input-output pairs. Use for classification, data extraction with specific schemas, generating text in a particular style.

**Rules:**
- Examples must be accurate, representative, and cover edge cases
- For classification: **mix up the order of classes** across examples to prevent overfitting to sequence
- Even a small mistake in an example can confuse the model
- As models get stronger with long context, "many-shot" learning (hundreds of examples) is becoming effective

```
Classify sentiment as POSITIVE, NEUTRAL, or NEGATIVE:

Review: "The acting was superb and the story was engaging."
Sentiment: POSITIVE

Review: "It was okay, nothing special."
Sentiment: NEUTRAL

Review: "I found the plot confusing and the characters unlikable."
Sentiment: NEGATIVE

Review: "The visuals were stunning, but the dialogue was weak."
Sentiment:
```

---

## Structuring Prompts

### System Prompting
Sets overall context and purpose — foundational guidelines that establish rules, persona, behavior. Influences tone, style, and approach for the entire interaction. Also used for safety and toxicity control. Can be automatically optimized through LLM-based iterative refinement (e.g., Vertex AI Prompt Optimizer).

### Role Prompting
Assigns a persona with associated knowledge, tone, and communication style. Can specify style within the role.
```
Act as a seasoned travel blogger. Write a short, engaging paragraph
about the best hidden gem in Rome.
```

### Delimiters
Use triple backticks, XML tags (`<instruction>`, `<context>`), or markers (`---`) to visually and programmatically separate sections. Minimizes misinterpretation.
```
<instruction>Summarize the following article, focusing on main arguments.</instruction>
<article>[full text]</article>
```

### Context Engineering
Dynamically provides background information at runtime — unlike static system prompts. Key thesis: **the quality of output depends more on the richness of context than on model architecture.**

Layers of context:
- **System prompts:** Foundational operational parameters
- **External data:** Retrieved documents, tool outputs
- **Implicit data:** User identity, interaction history, environmental state

The "engineering" is building robust pipelines to fetch and transform data at runtime with feedback loops to improve context quality.

### Structured Output
Request JSON, XML, CSV, or Markdown tables. Returning JSON forces structure and can limit hallucinations.
```
Extract name, address, phone_number from this text as JSON:
"Contact John Smith at 123 Main St, Anytown, CA or call (555) 123-4567."
```

### Pydantic Validation
Use Pydantic models as an object-oriented facade to validate LLM output. Transform raw JSON into validated, type-hinted Python objects. Ensures interoperability between LLM components and the rest of the system. The practice of "parse, don't validate" at component boundaries leads to more robust applications.

```python
class User(BaseModel):
    name: str = Field(..., description="The full name of the user.")
    email: EmailStr
    date_of_birth: Optional[date] = None
    interests: List[str] = Field(default_factory=list)

user = User.model_validate_json(llm_output)
```

---

## Reasoning Techniques

### Chain of Thought (CoT)
Prompt the model to generate intermediate reasoning steps before the final answer.

**Zero-shot CoT:** Add "Let's think step by step."

**Few-shot CoT:** Provide examples with step-by-step reasoning shown.

**Best practices:**
- Final answer AFTER reasoning (generation of reasoning influences subsequent token predictions)
- For tasks with a single correct answer, set temperature to 0

**Tradeoff:** Longer output = more tokens = higher cost and latency.

### Self-Consistency
Generate multiple diverse reasoning paths (higher temperature), extract answers, **majority vote**.

Steps: Same CoT prompt -> multiple runs with temp > 0 -> extract answer from each -> most frequent answer wins.

Cost: Running the model multiple times per query.

### Step-Back Prompting
First ask for a **general principle** related to the task, then use that response as context for the specific problem. Activates broader relevant knowledge.
```
Prompt 1: "What are the key factors that make a good detective story?"
Prompt 2: "Using those factors, write a short mystery plot set in a small town."
```

### Tree of Thoughts (ToT)
Explore multiple reasoning paths concurrently in a tree structure. Each node is a "thought" — a coherent intermediate step. Enables backtracking and evaluation of multiple possibilities. More computationally demanding than linear CoT.

---

## Action Techniques

### Tool Use / Function Calling
Model interprets tool descriptions, determines if a tool is needed, selects the appropriate one, and formats arguments as structured JSON. The model does NOT execute — it generates the request, the orchestration layer executes and returns results.

### ReAct (Reason & Act)
Interleaves CoT reasoning with tool actions.

The loop: **Thought** (reasoning about what to do) -> **Action** (tool call) -> **Observation** (tool result) -> repeat until **Final Answer**.

```
Thought: I need the capital of France and its population.
Action: Search({"query": "capital of France"})
Observation: Paris

Thought: Now I need population data.
Action: Search({"query": "current population of Paris"})
Observation: ~2.1 million (2023)

Final Answer: Paris, population ~2.1 million.
```

---

## Advanced Techniques

### Automatic Prompt Engineering (APE)
LLMs generate, evaluate, and refine prompts automatically. A meta-model takes a task description, generates candidate prompts, tests them against samples, selects the best performing ones.

**DSPy approach:** Treats prompts as programmatic modules. Two components — a goldset (ground truth examples) and an objective function (scoring metric). Optimizer adjusts few-shot example selection and prompt wording to maximize scores.

### Iterative Prompting
Human-driven refinement loop (not automated). Start simple, analyze results, refine, repeat.
```
Attempt 1: "Write a product description for a coffee maker." (too generic)
Attempt 2: "...Highlight speed and ease of cleaning." (better, lacks detail)
Attempt 3: "...for the 'SpeedClean Coffee Pro'. Brew in under 2 min,
           self-cleaning cycle. Target busy professionals." (on target)
```

### Negative Examples
Show undesired outputs to teach the model what NOT to do. Useful when positive instructions alone don't prevent a specific unwanted behavior.

### Analogies
Frame tasks using analogies to help the model understand the desired output.
```
Act as a "data chef". Take raw ingredients (data) and prepare a
"summary dish" (report) highlighting key flavors (trends).
```

### Factored Cognition / Decomposition
Break complex goals into smaller sub-tasks, prompt separately on each. For a research paper: generate outline -> write intro -> write each section -> combine and conclude.

### Persona Pattern
Describe the **user/audience** (not the model's role) to tailor language, complexity, and tone.
```
Explain quantum physics to a high school student with no prior knowledge.
Use simple analogies they'd understand.
```

### Meta-Prompting (Using LLMs to Refine Prompts)
Use an LLM to analyze and improve your prompts. Provide the existing prompt, the task goal, and examples of where it falls short. The LLM suggests improvements.

Benefits: accelerated iteration, blind spot identification, scalable optimization. Caveat: suggestions aren't always correct — still need testing.

---

## Task-Specific Prompting

### Code Prompting
Writing, explaining, translating, debugging/reviewing code. Provide sufficient context, specify language and version, be clear about functionality or issue.

### Multimodal Prompting
Combining text with images, audio, or video. Example: provide a diagram image and ask the model to explain the process shown.

---

## Best Practices (Complete List from Appendix)

1. **Provide examples** — few-shot is one of the most effective ways to guide the model
2. **Design with simplicity** — concise, clear, no unnecessary jargon
3. **Be specific about output** — format, length, style, content
4. **Use instructions over constraints** — tell it what you want, not what you don't
5. **Control max token length** — via configuration or explicit prompt instructions
6. **Use variables in prompts** — for dynamic, reusable application prompts
7. **Experiment with input formats** — try questions, statements, instructions; different tones
8. **Mix up classes in few-shot classification** — randomize order to prevent overfitting
9. **Adapt to model updates** — test existing prompts on new model versions
10. **Experiment with output formats** — try JSON, XML, tables for non-creative tasks
11. **Collaborate with other prompt engineers** — different perspectives surface improvements
12. **CoT best practices** — answer after reasoning; temperature 0 for single-answer tasks
13. **Document prompt attempts** — track what works, what doesn't, and why
14. **Save prompts in codebases** — separate, well-organized files for version control
15. **Rely on automated tests** — implement automated evaluation to monitor prompt performance

---

## The Prompting Hierarchy (from the book's conclusion)

1. **Core principles** (clarity, conciseness, iteration) — reduce ambiguity, steer probabilistic outputs
2. **Basic techniques** (zero/one/few-shot) — demonstrate expected behavior through examples
3. **Structuring** (roles, system prompts, delimiters) — architectural control
4. **Reasoning patterns** (CoT, ToT) — externalize logical steps for complex operations
5. **Structured output + validation** (JSON + Pydantic) — absolute necessity for robust automation; without it, agent components cannot communicate reliably
6. **Action frameworks** (ReAct, function calling) — the agent's "hands" for tool use
7. **RAG and Context Engineering** — the agent's "senses" for retrieving real-time information

The full spectrum elevates a generalist model from a text generator into a sophisticated agent capable of autonomy, awareness, and intelligence.

---

## 27 Techniques Covered (Complete Index)

| # | Technique | Category |
|---|-----------|----------|
| 1 | Zero-Shot | Basic |
| 2 | One-Shot | Basic |
| 3 | Few-Shot (+ Many-Shot) | Basic |
| 4 | System Prompting | Structuring |
| 5 | Role Prompting | Structuring |
| 6 | Delimiters | Structuring |
| 7 | Context Engineering | Structuring |
| 8 | Structured Output (JSON/XML/CSV) | Structuring |
| 9 | Pydantic Validation | Structuring |
| 10 | Chain of Thought (Zero + Few-Shot) | Reasoning |
| 11 | Self-Consistency | Reasoning |
| 12 | Step-Back Prompting | Reasoning |
| 13 | Tree of Thoughts | Reasoning |
| 14 | Tool Use / Function Calling | Action |
| 15 | ReAct | Action |
| 16 | Automatic Prompt Engineering (APE) | Advanced |
| 17 | DSPy Programmatic Optimization | Advanced |
| 18 | Iterative Prompting | Advanced |
| 19 | Negative Examples | Advanced |
| 20 | Analogies | Advanced |
| 21 | Factored Cognition / Decomposition | Advanced |
| 22 | RAG | Advanced |
| 23 | Persona Pattern | Advanced |
| 24 | Google Gems | Specialized |
| 25 | Meta-Prompting (LLMs Refining Prompts) | Specialized |
| 26 | Code Prompting | Task-Specific |
| 27 | Multimodal Prompting | Task-Specific |
