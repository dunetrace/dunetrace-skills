# haystack: Dunetrace instrumentation reference

<!-- GENERATED from docs/integrate-haystack-agent.md by scripts/gen_skill_references.py.
     Do not edit here. Edit the guide and regenerate. -->

## Facts

- **Language**: python
- **Install**: `pip install 'dunetrace[haystack]'`
- **Primary symbol**: `dunetrace.integrations.haystack.DunetraceHaystackTracer`
- **Mechanism**: tracer
- **Opens its own run**: true
- **Requires an open `dt.run()`**: false
- **Target file**: the module that builds the Pipeline, before the first run()
- **Typical path**: `app/pipeline.py`, `main.py`
- **Grep signals**: ["Pipeline()", "pipeline.run(", "add_component("]
- **Emits**: [run.started, run.completed, run.errored, llm.called, llm.responded, tool.called, tool.responded, retrieval.called, retrieval.responded]

## Quick Start

```bash
pip install 'dunetrace[haystack]'
```

```python
import haystack.tracing
from haystack import Pipeline
from haystack.components.generators.chat import OpenAIChatGenerator
from haystack.dataclasses import ChatMessage
from dunetrace import Dunetrace
from dunetrace.integrations.haystack import DunetraceHaystackTracer

dt = Dunetrace()   # local dev, no API key needed
haystack.tracing.enable_tracing(
    DunetraceHaystackTracer(dt, agent_id="my-pipeline", model="gpt-4o-mini")
)

pipeline = Pipeline()
pipeline.add_component("llm", OpenAIChatGenerator(model="gpt-4o-mini"))
result = pipeline.run({"llm": {"messages": [ChatMessage.from_user("What is the capital of France?")]}})
print(result["llm"]["replies"][0].text)

dt.shutdown()
```

Start the backend once, locally, before running this: `docker compose up -d`.

## Where this goes

`enable_tracing()` is process-global and goes **once at startup**,
before any pipeline runs. Nothing changes at the pipeline or component level.

Find your pipeline construction with:

```bash
grep -rn "Pipeline()\|pipeline.run(" --include=*.py .
```

Typically `app/pipeline.py` or `main.py`. Put `enable_tracing(...)` at module
import time or in your app startup hook, not inside a request handler, since
calling it per request re-registers the tracer on every call.

## Verification

Run your pipeline once, then check the dashboard at `http://localhost:3000` — the run should appear within ~15 seconds. To confirm a signal fires end-to-end, run a pipeline whose retriever returns 0 results (`RAG_EMPTY_RETRIEVAL`), or call the same component 3+ times in one run (`TOOL_LOOP`).


### If nothing arrives

Work down this list. The first two cover almost every case.

1. **Is a run open?** This integration opens its own run, so there is nothing to wrap. Confirm the registration call (`DunetraceHaystackTracer`) actually ran, and ran **before** the first agent invocation.

2. **Did the process flush?** Events ship from a background thread. Call
   `dt.shutdown()` before the process exits, or the buffer dies with it.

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

5. **Turn on debug logging.** `Dunetrace(debug=True)` logs every event as it is buffered and
   every batch as it ships.

**Runs appear but no signals?** That is usually correct, not a fault. The
detector polls every 5 seconds, and a healthy run produces no signals. Several
detectors also need cross-run baselines and stay dormant until the agent has
run history. Check `docker compose logs detector` if you expected one.

## Source

Full guide: `docs/integrate-haystack-agent.md` in the dunetrace/dunetrace repository.
