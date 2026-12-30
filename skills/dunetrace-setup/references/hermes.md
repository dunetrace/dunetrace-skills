# hermes: Dunetrace instrumentation reference

<!-- GENERATED from docs/integrate-hermes-agent.md by scripts/gen_skill_references.py.
     Do not edit here. Edit the guide and regenerate. -->

## Facts

- **Language**: python
- **Install**: `pip install dunetrace hermes-agent`
- **Primary symbol**: `dunetrace.integrations.hermes.DunetraceHermesPlugin`
- **Mechanism**: plugin
- **Opens its own run**: true
- **Requires an open `dt.run()`**: false
- **Target file**: startup, before the first run_conversation()
- **Typical path**: `main.py`
- **Grep signals**: ["AIAgent(", "run_conversation("]
- **Emits**: [run.started, run.completed, run.errored, llm.called, llm.responded, tool.called, tool.responded]

## Quick Start

```bash
pip install dunetrace hermes-agent
```

```python
# agent.py
import os

from run_agent import AIAgent
from dunetrace import Dunetrace
from dunetrace.integrations.hermes import DunetraceHermesPlugin

dt = Dunetrace(endpoint="http://localhost:8001")   # local stack, no API key needed
plugin = DunetraceHermesPlugin(dt, agent_id="my-agent", model="hermes-3-llama-3.1-70b")
plugin.attach()   # registers hooks with the Hermes global PluginManager, once per process

agent = AIAgent(api_key=os.getenv("OPENAI_API_KEY"), model="gpt-4o-mini", quiet_mode=True)
result = agent.run_conversation("What is the capital of France?")

dt.flush()
```

Start the backend once, locally, before running this: `docker compose up -d`.

## Where this goes

`plugin.attach()` registers with the Hermes global `PluginManager` and
goes **once per process**, before the first `run_conversation()`.

```bash
grep -rn "AIAgent(\|run_conversation(" --include=*.py .
```

Each `run_conversation()` call becomes one Dunetrace run, keyed on Hermes's own
`turn_id`.

## Verification

```bash
SCENARIO=tool_loop PYTHONPATH=packages/sdk-py python packages/sdk-py/examples/hermes_agent.py
```

Check the dashboard at `http://localhost:3000` — the run and the `TOOL_LOOP` signal should appear within ~15 seconds. Other scenarios: `happy`, `retry`, `abandon`, `edge`, `real`, `real_loop`, `all` (default).


### If nothing arrives

Work down this list. The first two cover almost every case.

1. **Is a run open?** This integration opens its own run, so there is nothing to wrap. Confirm the registration call (`DunetraceHermesPlugin`) actually ran, and ran **before** the first agent invocation.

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

Full guide: `docs/integrate-hermes-agent.md` in the dunetrace/dunetrace repository.
