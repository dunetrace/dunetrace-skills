# crewai: Dunetrace instrumentation reference

<!-- GENERATED from docs/integrate-crewai-agent.md by scripts/gen_skill_references.py.
     Do not edit here. Edit the guide and regenerate. -->

## Facts

- **Language**: python
- **Install**: `pip install dunetrace crewai`
- **Primary symbol**: `dunetrace.integrations.crewai.DunetraceCrewCallback`
- **Mechanism**: global-hooks
- **Opens its own run**: false
- **Requires an open `dt.run()`**: true
- **Target file**: the module that constructs the Crew and calls kickoff()
- **Typical path**: `main.py`, `src/crew.py`, or a `@CrewBase` class module
- **Grep signals**: ["Crew(", "crew.kickoff(", "@CrewBase", "Process.sequential"]
- **Emits**: [run.started, run.completed, run.errored, llm.called, llm.responded, tool.called, tool.responded, memory.written, memory.read, memory.cleared]

> **This integration emits nothing outside an open run.** No error, no
> warning. If the plan does not include a run context, the plan is wrong.

## Quick Start

```bash
pip install dunetrace crewai
```

```python
from crewai import Agent, Crew, Task, Process
from dunetrace import Dunetrace
from dunetrace.integrations.crewai import DunetraceCrewCallback

dt = Dunetrace(endpoint="http://localhost:8001")   # local stack, no API key needed
cb = DunetraceCrewCallback(dt, agent_id="my-crew", model="gpt-4o-mini")
cb.install()        # registers global LLM + tool hooks

researcher = Agent(role="Researcher", goal="...", backstory="...", llm="gpt-4o-mini")
task = Task(description="Research AI trends", agent=researcher, expected_output="A summary")
crew = Crew(agents=[researcher], tasks=[task], process=Process.sequential)

with dt.run("my-crew", user_input="AI trends", model="gpt-4o-mini") as run:
    result = crew.kickoff()
    run.final_answer()

cb.uninstall()
dt.shutdown()
```

Start the backend once, locally, before running this: `docker compose up -d`.

## Where this goes

`cb.install()` goes once at startup, before any crew runs. The
`dt.run()` goes around `crew.kickoff()`.

Find the kickoff with:

```bash
grep -rn "kickoff(\|Crew(" --include=*.py .
```

In a `crewai create`-scaffolded project that is `src/<project>/main.py`, with
the crew itself assembled in `src/<project>/crew.py`. Install the hooks in
`main.py` and wrap the `kickoff()` call there.

`install()` registers **global** hooks, so it affects every CrewAI agent in the
process, not just this crew. Call `uninstall()` if you need to scope it.

If you would rather not wrap `kickoff()`, use `dt.auto_instrument(["crewai"])`
instead: CrewAI is the one integration that patches the true top-level entry
point and can open its own run. See
[auto-instrumentation.md](./integrations/auto-instrumentation.md).

## Verification

```bash
OPENAI_API_KEY=sk-... SCENARIO=tool_loop python packages/sdk-py/examples/crewai_agent.py
```

Forces `web_search` to be called repeatedly with the same arguments, triggering `TOOL_LOOP`. Check the dashboard at `http://localhost:3000` — the signal should appear within ~15 seconds.


### If nothing arrives

Work down this list. The first two cover almost every case.

1. **Is a run open?** This integration attaches to a run that is already open. Outside one it emits nothing, silently. Confirm your top-level call is inside `dt.run(...)` (or a decorator that opens one).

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

Full guide: `docs/integrate-crewai-agent.md` in the dunetrace/dunetrace repository.
