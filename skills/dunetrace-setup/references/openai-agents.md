# openai-agents: Dunetrace instrumentation reference

<!-- GENERATED from docs/integrate-openai-agents.md by scripts/gen_skill_references.py.
     Do not edit here. Edit the guide and regenerate. -->

## Facts

- **Language**: python
- **Install**: `pip install 'dunetrace[openai-agents]'`
- **Primary symbol**: `dunetrace.integrations.openai_agents.add_dunetrace_processor`
- **Mechanism**: trace-processor
- **Opens its own run**: true
- **Requires an open `dt.run()`**: false
- **Target file**: startup, before the first Runner.run()
- **Typical path**: `main.py`, `src/app.py`
- **Grep signals**: ["Runner.run", "Runner.run_sync", "from agents import"]
- **Emits**: [run.started, run.completed, run.errored, llm.called, llm.responded, tool.called, tool.responded]

## Quick Start

```bash
pip install 'dunetrace[openai-agents]'
```

```python
from agents import Agent, Runner
from dunetrace import Dunetrace
from dunetrace.integrations.openai_agents import add_dunetrace_processor

dt = Dunetrace(endpoint="http://localhost:8001")   # local stack, no API key needed

agent = Agent(name="my-agent", instructions="You are helpful.", model="gpt-4o-mini")

add_dunetrace_processor(dt, agent_id="my-agent", model="gpt-4o-mini")   # register once, before running

result = Runner.run_sync(agent, "What is the capital of France?")
print(result.final_output)

dt.shutdown()
```

Start the backend once, locally, before running this: `docker compose up -d`.

## Where this goes

`add_dunetrace_processor()` is process-global and goes **once at
startup**, before the first `Runner.run()`. Agent definitions are untouched.

Find the entry point with:

```bash
grep -rn "Runner.run" --include=*.py .
```

Register the processor in `main.py` or your app startup, above that call. A
second `add_dunetrace_processor()` in the same process is refused with a logged
warning rather than double-emitting, so one per process.

## Verification

```bash
OPENAI_API_KEY=sk-... SCENARIO=tool_loop python packages/sdk-py/examples/openai_agents_agent.py
```

Check the dashboard at `http://localhost:3000` — the run and the `TOOL_LOOP` signal should appear within ~15 seconds.


### If nothing arrives

Work down this list. The first two cover almost every case.

1. **Is a run open?** This integration opens its own run, so there is nothing to wrap. Confirm the registration call (`add_dunetrace_processor`) actually ran, and ran **before** the first agent invocation.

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

Full guide: `docs/integrate-openai-agents.md` in the dunetrace/dunetrace repository.
