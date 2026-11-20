# langchain: Dunetrace instrumentation reference

<!-- GENERATED from docs/integrate-langchain-agent.md by scripts/gen_skill_references.py.
     Do not edit here. Edit the guide and regenerate. -->

## Facts

- **Language**: python
- **Install**: `pip install 'dunetrace[langchain]' langchain-openai`
- **Primary symbol**: `dunetrace.integrations.langchain.DunetraceCallbackHandler`
- **Mechanism**: callback-handler
- **Opens its own run**: true
- **Requires an open `dt.run()`**: false
- **Target file**: the module that builds and invokes the graph or executor
- **Typical path**: `app/graph.py`, `src/agent.py`
- **Grep signals**: ["create_agent", "create_react_agent", "create_deep_agent", "define_deep_agent", "StateGraph", "AgentExecutor", "builder.compile(", ".invoke(", ".ainvoke("]
- **Emits**: [run.started, run.completed, run.errored, llm.called, llm.responded, tool.called, tool.responded, retrieval.called, retrieval.responded, memory.written, memory.read, memory.cleared]

## Quick Start

```bash
pip install 'dunetrace[langchain]' langchain-openai
```

```python
from dunetrace import Dunetrace
from dunetrace.integrations.langchain import DunetraceCallbackHandler
from langchain_openai import ChatOpenAI
from langchain.agents import create_agent

dt = Dunetrace()   # local dev, no API key needed
callback = DunetraceCallbackHandler(dt, agent_id="my-agent", model="gpt-4o")

agent = create_agent(ChatOpenAI(model="gpt-4o"), tools=[])
result = agent.invoke(
    {"messages": [("human", "What is the capital of France?")]},
    config={"callbacks": [callback]},   # <-- this is the whole integration
)

dt.shutdown()
```

Start the backend once, locally, before running this: `docker compose up -d`.

## Where this goes

The handler is passed at the **top-level** `.invoke()` / `.ainvoke()`,
the one call that runs the whole agent. That is the only place it can open a run
from, because run creation hangs off LangChain's `on_chain_start`, which fires
only for a callback attached at the top-level chain or agent invoke.

Find it with:

```bash
grep -rn "create_agent\|create_react_agent\|AgentExecutor\|StateGraph\|\.invoke(" --include=*.py .
```

Typically `app/graph.py` or `src/agent.py`. Attach the handler where the graph
is invoked, not where a node is defined. A handler passed to a node's own
`config` records that node's LLM call but never opens a run, so the events have
nothing to attach to.

Two call sites to be careful about: a `.stream()` / `.astream()` loop takes the
same `config={"callbacks": [...]}`, and a LangServe or FastAPI route invokes the
graph inside the request handler, which is still the right place.

## Known limitations

**`get_current_run()` returns `None` inside a tool on the async path.** Verified
against langchain-core 1.4.8: it works under `invoke()`, returns `None` under
`ainvoke()`. Always write `if run:` before using it, or your tool raises
`AttributeError` and your agent fails. Event capture is unaffected. Full
explanation under [Accessing the run inside a
tool](#accessing-the-run-inside-a-tool).

**The stale sweep can drop one invocation on the async path.** Only after a run
is abandoned without completing for 30 minutes, and it self-heals on the next
invocation. See [Concurrent invocations](#concurrent-invocations).

**`auto_instrument()` never opens its own run for LangChain.** Wrap the
top-level call in `dt.run(...)`, or use the callback handler shown above, which
does open one.

## Verification

```bash
SCENARIO=tool_loop python packages/sdk-py/examples/langchain_agent.py
```

Calls `web_search` six times in one run, triggering `TOOL_LOOP`. Check the dashboard at `http://localhost:3000` — the signal should appear within ~15 seconds.


### If nothing arrives

Work down this list. The first two cover almost every case.

1. **Is a run open?** This integration opens its own run, so there is nothing to wrap. Confirm the registration call (`DunetraceCallbackHandler`) actually ran, and ran **before** the first agent invocation.

2. **Did the process flush?** A normal exit flushes what is still buffered, but
   a process that is killed, exits through `os._exit()`, or is frozen (a
   serverless function after it returns) loses it. Call `dt.shutdown()` before
   the process ends, or `dt.flush(block=True)` before a handler returns. See
   [Troubleshooting](troubleshooting.md#14-did-the-process-flush-before-exit).

3. **Is the backend reachable?** Both should return `{"status":"ok",...}`:

   ```bash
   curl -s localhost:8001/ready   # ingest
   curl -s localhost:8002/ready   # customer API
   ```

4. **Did anything land?** If your agent id is listed here, instrumentation is
   working and the problem is downstream:

   ```bash
   curl -s localhost:8002/v1/agents
   curl -s "localhost:8002/v1/agents/<your-agent-id>/runs?limit=5"
   ```

5. **Watch the events.** `Dunetrace(emit_as_json=True)` also prints every event
   as a JSON line, and `Dunetrace(debug=True)` logs each batch as it ships, with
   its event count and HTTP status.

**Runs appear but no signals?** That is usually correct, not a fault. The
detector polls every 5 seconds, and a healthy run produces no signals. Only
`STEP_COUNT_INFLATION` waits for run history (20 clean runs); the other
detectors use static thresholds until a baseline exists. Check
`docker compose logs detector` if you expected one, and see
[Troubleshooting](troubleshooting.md#2-my-run-completed-but-i-see-no-signals).

## Source

Full guide: `docs/integrate-langchain-agent.md` in the dunetrace/dunetrace repository.
