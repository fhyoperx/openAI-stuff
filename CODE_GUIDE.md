# Code guide: Halcyon Air Data Agent

## What this agent does

This programme answers questions about made-up airline routes, flights and passenger comments. It can look up rows, calculate new values, and estimate whether comments sound positive or negative. It shows its plan, tool calls and review result alongside the answer.

## Every file in the repo

| File | Layer | What it does | Built in stage |
|---|---|---|---|
| `README.md` | Project | Overview, safety note, quick start and endpoint list. | Starter |
| `HANDBOOK.md` | Workshop | Full student lab instructions and troubleshooting. | Starter |
| `AGENTS.md` | Project rules | Instructions Codex follows in this repository. | Starter |
| `SETUP.md` | Workshop | Laptop setup steps before the workshop. | Starter |
| `pyproject.toml` | Dependencies | Project metadata, Python requirement and packages. | Starter |
| `uv.lock` | Dependencies | Exact resolved package versions for reproducible installs. | Starter |
| `.env.example` | Configuration | Safe template for OpenRouter and Hugging Face settings; copy it to the ignored `.env` for local secrets. | Starter |
| `.gitignore` | Safety | Keeps `.env`, virtual environments and cache files out of Git. | Starter |
| `.gitattributes` | Git configuration | Git attributes for consistent repository handling. | Starter |
| `.codex/hooks.json` | Codex configuration | Runs the workshop guard at session start and before supported tool actions. | Starter |
| `.codex/hooks/guard.py` | Safety | Blocks unsafe secret, test-file, package-install and Git actions. | Starter |
| `.agents/skills/explain-code/SKILL.md` | Codex skill | Instructions for producing this guide. | Starter |
| `.agents/skills/preflight-check/SKILL.md` | Codex skill | Checklist for checking the repository before publishing. | Starter |
| `.agents/skills/tutor/SKILL.md` | Codex skill | Instructions for explaining code without editing it. | Starter |
| `.agents/skills/workshop-stage/SKILL.md` | Codex skill | Rules for implementing one workshop stage at a time. | Starter |
| `.agents/skills/workshop-stage/references/stage-1.md` | Workshop spec | Stage 1 tool requirements. | Stage 1 |
| `.agents/skills/workshop-stage/references/stage-2.md` | Workshop spec | Stage 2 ReAct loop requirements. | Stage 2 |
| `.agents/skills/workshop-stage/references/stage-3.md` | Workshop spec | Stage 3 planning and calculation requirements. | Stage 3 |
| `.agents/skills/workshop-stage/references/stage-4.md` | Workshop spec | Stage 4 sentiment model requirements. | Stage 4 |
| `.agents/skills/workshop-stage/references/stage-5.md` | Workshop spec | Stage 5 judge requirements. | Stage 5 (stretch) |
| `.agents/skills/workshop-stage/references/stage-6.md` | Workshop spec | Stage 6 guide requirements. | Stage 6 |
| `app/__init__.py` | Application | Marks `app` as a Python package. | Starter |
| `app/main.py` | API | Serves the chat page and exposes health and chat endpoints. | Starter |
| `app/graph.py` | Orchestration | Runs the plan, act, judge and answer nodes. | Stages 2, 3, 5 |
| `app/llm.py` | Model connection | Creates the OpenRouter client and makes model and structured-output calls. | Starter |
| `app/tools.py` | Tools | Loads airline tables and implements the tools available to the agent. | Stages 1, 3, 4 |
| `app/predict.py` | Prediction | Classifies feedback with Hugging Face or the offline fallback. | Stage 4 |
| `app/schemas.py` | Data contracts | Defines Pydantic models for requests, tool arguments, plans, verdicts and state. | Starter |
| `app/static/index.html` | Interface | Browser chat UI, sample prompts and expandable trace display. | Starter |
| `data/routes.csv` | Data | Synthetic route information. | Starter data |
| `data/flights.csv` | Data | Synthetic September 2026 flight information. | Starter data |
| `data/feedback.csv` | Data | Synthetic passenger comments attached to routes and flights. | Starter data |
| `tests/test_stages.py` | Checks | Automated checks for the six workshop stages; do not edit this answer key. | Starter |
| `submission-qr.png` | Workshop asset | QR code image supplied with the workshop repository. | Starter |
| `CODE_GUIDE.md` | Documentation | This file: map of the repository and the main workflows. | Stage 6 |

## The journey of one question

For "What is the average load factor for each route?":

1. The student enters the question in `app/static/index.html`. The browser JavaScript `ask` function sends it as JSON to `POST /api/chat`.
2. `chat` in `app/main.py` passes the message to `run_graph` in `app/graph.py`.
3. `run_graph` creates an `AgentState` and follows node names from the `NODES` map. First, `plan_node` calls `llm.parse` with the `Plan` model and puts the plan into the conversation.
4. `act_node` calls `llm.respond`. The model chooses `compute` and supplies arguments to derive `load_factor = passengers / seats`, group by route, and calculate the mean.
5. `run_tool` validates those arguments using `ComputeArgs`, then calls `compute`. That function copies the flight rows, derives the new column and calculates a mean for each route.
6. `act_node` sends the tool result back to the model. Once the model replies in ordinary text, `judge_node` checks the draft against the recorded tool results and `answer_node` stores the final answer.
7. `chat` returns the answer, plan, tool calls, verdict and trace. The browser renders the answer and the **How I got this answer** details.

## Key workflows with code

### Tools and their schemas

`app/tools.py` - `TOOLS`, `tool_schemas`, `run_tool`:

```python
TOOLS: dict[str, Tool] = {
    t.name: t
    for t in [
        Tool(name="list_tables", description="List every table in the Halcyon Air catalogue.", args_model=ListTablesArgs, fn=list_tables),
        Tool(name="describe_table", description="Get column names, types and example values for one table.", args_model=DescribeTableArgs, fn=describe_table),
        Tool(name="read_rows", description="Read rows from a table, with optional filters.", args_model=ReadRowsArgs, fn=read_rows),
        Tool(name="compute", description="Do arithmetic feature engineering on rows in memory, then aggregate (mean, sum, min, max, count), optionally grouped.", args_model=ComputeArgs, fn=compute),
        Tool(name="predict_sentiment", description="Predict POSITIVE or NEGATIVE sentiment for passenger feedback comments with a Hugging Face model, and count the labels.", args_model=PredictSentimentArgs, fn=predict_sentiment),
    ]
}
```

Each registry entry connects a public tool name to its Pydantic argument model and Python function. `tool_schemas` converts those models to the function descriptions sent to the model; `run_tool` validates a model's JSON arguments before calling the matching function and returns errors as dictionaries.

### The ReAct loop

`app/graph.py` - `act_node`:

```python
for round_number in range(1, MAX_TOOL_ROUNDS + 1):
    response = await llm.respond(AGENT_INSTRUCTIONS, state.messages, tool_schemas())
    state.messages.extend(response.output)
    calls = [item for item in response.output if item.type == "function_call"]
    if not calls:
        state.draft_answer = response.output_text
        state.log("act", f"answered after {round_number - 1} tool round(s)")
        return "judge"

    for call in calls:
        result = await asyncio.to_thread(run_tool, call.name, call.arguments)
        result_text = json.dumps(result, default=str)
```

ReAct means the model reasons, acts by requesting a tool, then observes the result before continuing. The loop returns to the model with each result and stops when the model answers or reaches `MAX_TOOL_ROUNDS`.

### Planning with structured output

`app/graph.py` - `plan_node`; `app/llm.py` - `parse`; `app/schemas.py` - `Plan`:

```python
async def plan_node(state: AgentState) -> str:
    """Chain-of-thought made visible: write a structured plan before acting."""
    state.plan = await llm.parse(PLANNER_INSTRUCTIONS, state.question, Plan)
    state.log("plan", "; ".join(f"{step.step}. {step.tool}: {step.purpose}" for step in state.plan.steps))
    state.messages = [{
        "role": "user",
        "content": f"Question: {state.question}\n\nPlan:\n{state.plan.model_dump_json(indent=2)}",
    }]
    return "act"
```

`llm.parse` asks the model for output matching the `Plan` Pydantic model, so the plan has a goal and typed steps instead of an unstructured paragraph. `plan_node` records the steps and includes them with the original question for the acting node.

### Feature engineering

`app/tools.py` - `compute`:

```python
rows = [dict(row) for row in apply_filters(load_table(args.table), args.filters)]
for derive in args.derive:
    for row in rows:
        left = _operand(row, derive.left)
        right = _operand(row, derive.right)
        if derive.op == "add":
            row[derive.name] = left + right
        elif derive.op == "subtract":
            row[derive.name] = left - right
        elif derive.op == "multiply":
            row[derive.name] = left * right
        elif derive.op == "divide":
            row[derive.name] = left / right if right != 0 else 0.0
```

Feature engineering means creating useful values from existing columns; here, `compute` can add ratios such as passengers divided by seats. It copies filtered rows first, so adding a derived column does not alter the cached table data.

### The predictive model

`app/tools.py` - `predict_sentiment`; `app/predict.py` - `classify_comments`:

```python
rows = apply_filters(load_table("feedback"), args.filters)[: args.limit]
predictions, source = classify_comments([row["comment"] for row in rows])
per_row = []
counts: dict[str, int] = {}
for row, prediction in zip(rows, predictions):
    label = prediction["label"]
    per_row.append({
        "feedback_id": row["feedback_id"], "route": row["route"],
        "label": label, "score": prediction["score"],
    })
    counts[label] = counts.get(label, 0) + 1
```

`predict_sentiment` filters and limits feedback, calls the classifier, and returns each label with its confidence score plus label counts. `classify_comments` uses the Hugging Face model when configured and falls back to a small offline keyword model if no token is present or the remote call fails.

### LLM-as-a-judge

`app/graph.py` - `judge_node`; `app/schemas.py` - `Verdict`:

```python
evidence = "\n".join(
    f"- {call.tool}({call.arguments}) -> {call.result_preview}"
    for call in state.tool_calls
) or "- (no tools called)"
prompt = (
    f"Question: {state.question}\n\nTool results:\n{evidence}"
    f"\n\nDraft answer:\n{state.draft_answer}"
)
state.verdict = await llm.parse(JUDGE_INSTRUCTIONS, prompt, Verdict)
```

The judge receives the question, tool evidence and draft, and returns a structured verdict with a grounded flag, score and feedback. If it rejects the draft, `judge_node` can send the agent back to act once, as controlled by `MAX_REVISIONS`.

### Graph orchestration and state

`app/graph.py` - `NODES`, `run_graph`; `app/schemas.py` - `AgentState`:

```python
NODES: dict[str, Callable[[AgentState], Awaitable[str]]] = {
    "plan": plan_node,
    "act": act_node,
    "judge": judge_node,
    "answer": answer_node,
}

async def run_graph(question: str, start: str = "plan") -> AgentState:
    state = AgentState(question=question)
    node, steps = start, 0
    while node != "END":
        steps += 1
        if steps > MAX_GRAPH_STEPS:
            state.final_answer = state.draft_answer or "Stopped: the graph took too many steps."
            state.log("graph", "stopped: step limit reached")
            break
        node = await NODES[node](state)
    return state
```

The graph is a dictionary of node names to functions; each node returns the next name to run. `AgentState` is the shared Pydantic object carrying the question, plan, conversation, tool history, draft, verdict and final answer between nodes.

### Async Python

`app/graph.py` - `act_node`:

```python
async def act_node(state: AgentState) -> str:
    for round_number in range(1, MAX_TOOL_ROUNDS + 1):
        response = await llm.respond(AGENT_INSTRUCTIONS, state.messages, tool_schemas())
        state.messages.extend(response.output)
        calls = [item for item in response.output if item.type == "function_call"]
        if not calls:
            state.draft_answer = response.output_text
            return "judge"

        for call in calls:
            result = await asyncio.to_thread(run_tool, call.name, call.arguments)
```

An `async def` function can pause while waiting for network work, and `await` lets other tasks run during that pause. `asyncio.to_thread` moves the ordinary blocking Python tool call to a worker thread so it does not hold up the async event loop.

### Safety

`.gitignore` - secret and generated-file rules; `.codex/hooks/guard.py` - blocked actions; `app/graph.py` - loop limits:

```text
# Secrets: never commit these
.env
.env.*
!.env.example

# Python and uv
.venv/
__pycache__/
*.pyc
.pytest_cache/
```

The ignore rules keep local credentials out of normal Git tracking, while the Codex hook blocks attempts to read `.env` or edit tests. The agent also has `MAX_TOOL_ROUNDS`, `MAX_REVISIONS` and `MAX_GRAPH_STEPS` limits so a model cannot keep the workflow looping indefinitely.

## Glossary

- **Agent:** a programme that uses a model and tools to complete a task.
- **API:** a way for one programme to send a request to another.
- **Async:** Python code that can pause for slow work while other work proceeds.
- **CSV:** a plain-text table format with comma-separated values.
- **Feature engineering:** making a new data column from existing columns.
- **Graph:** named steps connected by rules about which step comes next.
- **LLM:** a large language model that reads and produces text.
- **Pydantic:** a Python library that checks data against declared models.
- **ReAct:** a loop of model reasoning, tool action and observing the result.
- **Schema:** a description of the fields and types a piece of data should have.
- **Structured output:** model output constrained to a known data shape.
- **Tool:** a regular function an agent can ask the programme to run.
- **Verdict:** the judge model's structured review of an answer.

## Three things to try next

1. Add a sample prompt in `app/static/index.html` that asks for the highest average delay by route.
2. Ask `compute` for the mean of a different numeric column, such as `fuel_kg`, grouped by route.
3. Change the number of allowed tool rounds in `MAX_TOOL_ROUNDS` and compare the trace for a question needing multiple tools.
