# Agentic AI Design Patterns & Intelligent Orchestration

**Meghana Gandhi | AI Architecture · AI Engineering**

Complex AI applications require different execution strategies depending on task dependencies, uncertainty, tool interactions and the need for iterative refinement. This project explores seven LangGraph architecture patterns through hands-on notebook implementation and experimentation, progressing from predefined workflows to adaptive, tool-enabled execution.

## Engineering Journey

| Milestone | Architecture patterns |
| --- | --- |
| [01 — Foundational Workflow Architecture](#milestone-01--foundational-workflow-architecture) | Prompt Chaining · Routing · Parallelisation |
| [02 — Dynamic Orchestration & Evaluation](#milestone-02--dynamic-orchestration--evaluation) | Orchestrator–Worker · Evaluator–Optimizer |
| [03 — Reasoning, Action & Self-Reflection](#milestone-03--reasoning-action--self-reflection) | ReAct · Reflexion |

These are seven complementary implementations, not stages of a single integrated application.

## Milestone 01 — Foundational Workflow Architecture

**Challenge:** Different requests and task dependencies require predictable execution strategies without unnecessary model-driven decisions.

**Engineering contribution:**

- Constructed stateful graphs using fixed and conditional edges.
- Passed intermediate outputs between dependent processing nodes.
- Used structured intent classification to select specialised handlers, including a fallback.
- Implemented fixed fan-out and aggregation for independent tasks.

### Intelligent routing architecture

```mermaid
flowchart TD
    A["User request"] --> B["Structured intent classification"]
    B --> C{"Select handler"}
    C --> D["Ride-hailing"]
    C --> E["Restaurant"]
    C --> F["Grocery"]
    C --> G["Default"]
    D --> H["Response"]
    E --> H
    F --> H
    G --> H
    classDef default fill:#ffffff,stroke:#085c49,color:#143d34,stroke-width:3px;
    classDef decision fill:#ffffff,stroke:#085c49,color:#143d34,stroke-width:3px;
    class C decision;
    linkStyle default stroke:#085c49,stroke-width:2.5px;
```

### Implementation evidence

| Pattern | Recorded experiment | Observed output |
| --- | --- | --- |
| Prompt Chaining | Job description → résumé summary → cover letter | The first generated output was passed into the second generation step. |
| Routing | Four service requests with distinct intents | Requests reached ride-hailing, restaurant, grocery and default handlers. |
| Parallelisation | Translate the same English greeting into three languages | French, Spanish and Japanese translations were aggregated into one result. |

### Routing experiment

| Input request (condensed) | Selected handler | Recorded response (condensed) |
| --- | --- | --- |
| Ride to the airport at 3 PM | Ride-hailing | Pickup, destination and time extracted. |
| Two large pepperoni pizzas for delivery | Restaurant | Order and delivery details identified. |
| Milk, bread, eggs and vegetables | Grocery | Shopping list with follow-up questions. |
| Today's weather | Default | Requested city or ZIP code. |

These responses demonstrate routing and request processing, not actual service fulfilment.

<details>
<summary><strong>View Python implementation — Conditional routing</strong></summary>

```python
def router(state: RouterState) -> str:
    return state['task_type']
```

</details>

**Outcome:** Explicit graph topology separates workflow control from the language model's classification decision.

## Milestone 02 — Dynamic Orchestration & Evaluation

**Challenge:** The number of subtasks may be unknown before execution, and generated outputs may require evaluation against explicit criteria.

**Engineering contribution:**

- Generated structured plans for runtime task decomposition.
- Used LangGraph's dynamic worker assignment and state reducers to aggregate worker results.
- Implemented evaluation-controlled routing with acceptance or feedback-driven regeneration.
- Bounded the evaluation loop using a trial limit.

### Orchestrator–Worker architecture

```mermaid
flowchart TD
    A["User request"] --> B["Orchestrator / structured plan"]
    B --> C["Worker 1"]
    B --> D["Worker 2"]
    B --> E["Worker n"]
    C --> F["State reducer"]
    D --> F
    E --> F
    F --> G["Synthesised response"]
    classDef default fill:#ffffff,stroke:#085c49,color:#143d34,stroke-width:3px;
    linkStyle default stroke:#085c49,stroke-width:2.5px;
```

### Evaluator–Optimizer architecture

```mermaid
flowchart LR
    A["Generator"] --> B["Evaluator"]
    B --> C{"Decision"}
    C -->|"Feedback"| A
    C -->|"Accepted or limit reached"| D["Stop"]
    classDef default fill:#ffffff,stroke:#085c49,color:#143d34,stroke-width:3px;
    classDef decision fill:#ffffff,stroke:#085c49,color:#143d34,stroke-width:3px;
    class C decision;
    linkStyle default stroke:#085c49,stroke-width:2.5px;
```

### Implementation evidence

| Pattern | Recorded experiment | Observed output |
| --- | --- | --- |
| Orchestrator–Worker | Spaghetti Bolognese and Chicken Stir Fry | Two dish-specific worker tasks; recipe sections combined by the synthesiser. |
| Evaluator–Optimizer | Generated plan assessed against a target risk classification | Evaluator assigned the requested high-risk category; accepted at iteration 1. |

The evaluator experiment demonstrates first-pass acceptance, not an observed regeneration cycle or independent validation of the illustrative financial plan.

<details>
<summary><strong>View Python implementation — Dynamic worker assignment</strong></summary>

```python
def assign_workers(state: State):
    return [Send("chef_worker", {"section": s}) for s in state["sections"]]
```

</details>

**Outcome:** Graph execution adapts to the structured plan, while bounded evaluation provides explicit control over iterative generation.

## Milestone 03 — Reasoning, Action & Self-Reflection

**Challenge:** Some tasks require external information, multiple tool interactions or critique-driven revision rather than a single generation call.

**Engineering contribution:**

- Implemented model-driven tool selection and observation-based reasoning.
- Routed tool responses back into the graph and terminated when no tool call remained.
- Used structured critique to identify information gaps and generate research queries.
- Revised generated answers using retrieved information and bounded tool visits.

### Tool-enabled reasoning and reflection

```mermaid
flowchart LR
    subgraph R["ReAct"]
        A["Model"] --> B{"Tool call?"}
        B -->|"Yes"| C["Tool / observation"]
        C --> A
        B -->|"No"| D["End"]
    end
    classDef default fill:#ffffff,stroke:#085c49,color:#143d34,stroke-width:3px;
    classDef decision fill:#ffffff,stroke:#085c49,color:#143d34,stroke-width:3px;
    class B decision;
    style R fill:none,stroke:#085c49,stroke-width:2px;
    linkStyle default stroke:#085c49,stroke-width:2.5px;
```

```mermaid
flowchart LR
    A["Draft + critique"] --> B["External search"]
    B --> C["Revised answer"]
    C --> D{"Tool-visit limit?"}
    D -->|"Continue"| B
    D -->|"Stop"| E["End"]
    classDef default fill:#ffffff,stroke:#085c49,color:#143d34,stroke-width:3px;
    classDef decision fill:#ffffff,stroke:#085c49,color:#143d34,stroke-width:3px;
    class D decision;
    linkStyle default stroke:#085c49,stroke-width:2.5px;
```

### Implementation evidence

| Pattern | Recorded experiment | Observed output |
| --- | --- | --- |
| ReAct | Historical Zurich weather and clothing query | External weather search informed a subsequent clothing tool call and the final response. |
| Reflexion | Research-oriented answer requiring revision | Critique produced research queries; the revised answer included more specific discussion and two references. |

The Reflexion example demonstrates the inclusion of references, not independently verified factual or clinical accuracy.

**Outcome:** The graph distinguishes tool-assisted reasoning from evidence-informed refinement and uses termination conditions to control execution.

## Choosing the Right Agentic Architecture

| Pattern | When to choose it | Enterprise application |
| --- | --- | --- |
| Prompt Chaining | Tasks have known sequential dependencies | Document processing |
| Routing | Requests require different specialised handlers | Service desk triage |
| Parallelisation | Independent tasks share an input | Multilingual content processing |
| Orchestrator–Worker | Subtasks must be discovered at runtime | Research decomposition |
| Evaluator–Optimizer | Output must satisfy an explicit criterion | Review and draft refinement |
| ReAct | Reasoning requires external tools | Tool-enabled enterprise search |
| Reflexion | A draft needs critique and external evidence | Research and report refinement |

The choice depends on task dependencies, uncertainty, external information needs and termination requirements, rather than using the most complex architecture by default.

## Technology Stack

Python · LangGraph · Pydantic · LLMs · Tavily · State Management · Conditional Routing

## About This Repository

This is a public engineering showcase of seven notebook-based implementations developed through guided LangGraph learning and hands-on experimentation. The recorded examples demonstrate functional behaviour, not comparative accuracy, latency or cost benchmarks. Full notebooks, prompts, configurations and credentials are not distributed.

[LinkedIn](https://linkedin.com/in/meghana-gandhi24) · [GitHub](https://github.com/meghnagandhi24)
