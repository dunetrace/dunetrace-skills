# autogen: Dunetrace instrumentation reference

<!-- GENERATED from docs/integrate-autogen-agent.md by scripts/gen_skill_references.py.
     Do not edit here. Edit the guide and regenerate. -->

## Facts

- **Language**: python
- **Install**: `pip install dunetrace autogen-agentchat autogen-ext`
- **Primary symbol**: `dunetrace.integrations.autogen.DunetraceAutoGenObserver`
- **Mechanism**: client-wrap
- **Opens its own run**: true
- **Requires an open `dt.run()`**: false
- **Target file**: the module that constructs the model client and runs the team
- **Typical path**: `main.py`, `src/team.py`
- **Grep signals**: ["OpenAIChatCompletionClient", "AssistantAgent(", "RoundRobinGroupChat", ".run(task="]
- **Emits**: [run.started, run.completed, run.errored, llm.called, llm.responded, tool.called, tool.responded]

## Quick Start

```bash
pip install dunetrace autogen-agentchat autogen-ext
```

```python
import asyncio
from autogen_agentchat.agents import AssistantAgent
from autogen_ext.models.openai import OpenAIChatCompletionClient
from dunetrace import Dunetrace
from dunetrace.integrations.autogen import DunetraceAutoGenObserver

dt       = Dunetrace(endpoint="http://localhost:8001")   # local stack, no API key needed
observer = DunetraceAutoGenObserver(dt, agent_id="my-agent", model="gpt-4o-mini")

async def main():
    base_client = OpenAIChatCompletionClient(model="gpt-4o-mini")
    dt_client   = observer.wrap_client(base_client)   # instruments every LLM call

    assistant = AssistantAgent("assistant", model_client=dt_client)

    async with observer.run(user_input="What is the capital of France?"):
        result = await assistant.run(task="What is the capital of France?")

    await base_client.close()
    dt.shutdown()

asyncio.run(main())
```

Start the backend once, locally, before running this: `docker compose up -d`.

## Where this goes

`observer.wrap_client()` goes where the model client is constructed.
`observer.run()` goes around the team or agent execution.

Find both with:

```bash
grep -rn "OpenAIChatCompletionClient\|AssistantAgent(\|\.run(task=" --include=*.py .
```

Usually the same module, typically `main.py`. Wrap **each** agent's model client
separately if agents use different clients; they all report into the same
`observer.run()`.

## Verification

```bash
OPENAI_API_KEY=sk-... SCENARIO=tool_loop python packages/sdk-py/examples/autogen_agent.py
```

Check the dashboard at `http://localhost:3000` — the run (and, for the tool-loop scenario, a `TOOL_LOOP` signal) should appear within ~15 seconds.


### If nothing arrives

Work down this list. The first two cover almost every case.

1. **Is a run open?** This integration opens its own run, so there is nothing to wrap. Confirm the registration call (`DunetraceAutoGenObserver`) actually ran, and ran **before** the first agent invocation.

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

Full guide: `docs/integrate-autogen-agent.md` in the dunetrace/dunetrace repository.
