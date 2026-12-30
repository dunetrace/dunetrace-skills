# custom-python: Dunetrace instrumentation reference

<!-- GENERATED from docs/integrate-custom-python-agent.md by scripts/gen_skill_references.py.
     Do not edit here. Edit the guide and regenerate. -->

## Facts

- **Language**: python
- **Install**: `pip install dunetrace`
- **Primary symbol**: `dunetrace.Dunetrace`
- **Mechanism**: decorator
- **Opens its own run**: true
- **Requires an open `dt.run()`**: false
- **Target file**: the module defining your agent's entry function
- **Typical path**: `app/agent.py`, `src/agent.py`, or the function `main.py` calls
- **Grep signals**: ["chat.completions.create", "messages.create", "client.responses.create"]
- **Emits**: [run.started, run.completed, run.errored, llm.called, llm.responded, tool.called, tool.responded]

## Quick Start

```bash
pip install dunetrace
```

Save as `agent.py` and run it. No API key and no LLM account needed:

```python
# agent.py
from dunetrace import Dunetrace

dt = Dunetrace(endpoint="http://localhost:8001")  # local stack, no API key needed
dt.init()         # patch installed LLM/HTTP clients so their calls are recorded

@dt.tool
def web_search(query: str) -> list:
    return [f"result for {query}"]      # stand in for your real search

@dt.trace
def my_agent(question: str) -> str:
    return web_search(question)[0]

if __name__ == "__main__":
    print(my_agent("What is the capital of France?"))
    dt.shutdown()
```

```bash
python agent.py
```

Start the backend once, locally, before running this: `docker compose up -d`.

## Where this goes

Call `dt.init()` once at startup, before the first LLM call. It patches the
installed LLM clients (OpenAI, Anthropic, Mistral, Bedrock) plus httpx and
requests. **Without it, LLM calls are not recorded**: a decorated function then
reports only its `@dt.tool` calls.

Put `@dt.trace` on the **one function that represents a whole agent
turn**, and `@dt.tool` on each local function the agent calls as a tool
(outbound HTTP calls through httpx or requests are recorded without it). Nothing
else moves.

Find the entry function by locating the LLM call and walking up to the nearest
function that owns a complete request:

```bash
grep -rn "chat.completions.create\|messages.create" --include=*.py .
```

In a typical layout that function lives in `app/agent.py` or `src/agent.py`. If
the LLM call sits directly inside a FastAPI or Flask route, do not decorate the
route: after `dt.init()` each HTTP request that calls an LLM is already one run
(the ASGI/WSGI middleware in Advanced does the same by hand).

If more than one function looks like an entry point, instrument the outermost
one. Two nested `dt.run()` contexts are recorded as a parent and child run, not
as one flat run, which is usually not what you want for a single agent.

## Verification

Run your agent once, then check:

1. **Dashboard** — `http://localhost:3000` — the run appears within ~15 seconds
2. **Runs API** — `GET http://localhost:8002/v1/runs?agent_id=<your-agent-id>`

To confirm detectors and alerts fire end-to-end:

```bash
SCENARIO=failures python packages/sdk-py/examples/decorator_agent.py
```

This runs three agents that intentionally trigger `TOOL_LOOP`, `RETRY_STORM`, and `RAG_EMPTY_RETRIEVAL` — each should appear in the dashboard within ~15 seconds.


### If nothing arrives

Work down this list. The first two cover almost every case.

1. **Is a run open?** This integration opens its own run, so there is nothing to wrap. Confirm `dt.init()` actually ran, and ran **before** the first LLM call. Without it the run carries `@dt.tool` calls but no LLM calls.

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

Full guide: `docs/integrate-custom-python-agent.md` in the dunetrace/dunetrace repository.
