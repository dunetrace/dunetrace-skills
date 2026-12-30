# vercel-ai: Dunetrace instrumentation reference

<!-- GENERATED from docs/integrate-vercel-ai.md by scripts/gen_skill_references.py.
     Do not edit here. Edit the guide and regenerate. -->

## Facts

- **Language**: typescript
- **Install**: `npm install dunetrace ai`
- **Primary symbol**: `dunetrace.wrapGenerateText`
- **Mechanism**: option-injection
- **Opens its own run**: true
- **Requires an open `dt.run()`**: false
- **Target file**: the module that calls generateText or streamText
- **Typical path**: `app/api/chat/route.ts`, `src/agent.ts`
- **Grep signals**: ["generateText(", "streamText(", "from 'ai'"]
- **Emits**: [run.started, run.completed, run.errored, llm.called, llm.responded, tool.called, tool.responded]

## Quick Start

```bash
npm install dunetrace ai
```

```typescript
import { Dunetrace, wrapGenerateText } from "dunetrace";
import { generateText } from "ai";
import { openai } from "@ai-sdk/openai";

const dt = new Dunetrace({ endpoint: "http://localhost:8001" });   // local stack, no API key needed
const instrumentedGenerateText = wrapGenerateText(generateText);   // patch once, at startup

await dt.run("my-agent", { model: "gpt-4o" }, async (run) => {
  const result = await instrumentedGenerateText({ model: openai("gpt-4o"), prompt: "Hi" });
  run.finalAnswer();
});

await dt.shutdown();
```

Start the backend once, locally, before running this: `docker compose up -d`. Requires Node 22+ and Vercel AI SDK v7+.

## Where this goes

`wrapGenerateText` / `wrapStreamText` are applied **once at startup**,
to the imported function. With no run open, each wrapped call opens its own
run and closes it when the call returns or the stream finishes; the agent id
is `new Dunetrace({ defaultAgentId })`, else `DUNETRACE_AGENT_ID`, else `ai`.
`DUNETRACE_IMPLICIT_RUNS=0` turns this off, and the wrappers then need a
`dt.run()` around them.
Put a `dt.run()` around the call site when one agent turn makes several calls
or you want to name the run there; the wrapped calls then join it.

Find it with:

```bash
grep -rn "generateText(\|streamText(" --include=*.ts --include=*.tsx src app
```

In a Next.js project that is almost always a route handler under `app/api/`.
Wrap the import at module scope and open the run inside the handler.

For `streamText` the run must stay open until the stream drains, because
`onStepEnd` fires as the stream is consumed. See [Next.js App
Router](#nextjs-app-router) for the shape that gets this right.

## Verification

Run your agent, then open the dashboard at `http://localhost:3000` — the run should appear within ~15 seconds. To trigger a detector signal without a real LLM call:

```bash
SCENARIO=failures python packages/sdk-py/examples/decorator_agent.py
```


### If nothing arrives

Work down this list. The first two cover almost every case.

1. **Is the wrapped function the one being called?** The wrappers open their own run, so there is nothing else to wrap. Confirm `wrapGenerateText` / `wrapStreamText` ran at startup, a `new Dunetrace()` exists, and the call site uses the wrapped function rather than a direct `generateText` / `streamText` import.

2. **Did the process flush?** A normal exit flushes what is still buffered, but
   a process that is killed, exits through `process.exit()`, or is frozen (a
   serverless function after it returns) loses it. Call `await dt.shutdown()`
   before the process ends, or `await dt.flush()` before a handler returns. See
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

5. **Watch the events.** `new Dunetrace({ emitAsJson: true })` also prints every
   event as a JSON line.

**Runs appear but no signals?** That is usually correct, not a fault. The
detector polls every 5 seconds, and a healthy run produces no signals. Only
`STEP_COUNT_INFLATION` waits for run history (20 clean runs); the other
detectors use static thresholds until a baseline exists. Check
`docker compose logs detector` if you expected one, and see
[Troubleshooting](troubleshooting.md#2-my-run-completed-but-i-see-no-signals).

## Source

Full guide: `docs/integrate-vercel-ai.md` in the dunetrace/dunetrace repository.
