# vercel-ai: Dunetrace instrumentation reference

<!-- GENERATED from docs/integrate-vercel-ai.md by scripts/gen_skill_references.py.
     Do not edit here. Edit the guide and regenerate. -->

## Facts

- **Language**: typescript
- **Install**: `npm install dunetrace ai`
- **Primary symbol**: `dunetrace.wrapGenerateText`
- **Mechanism**: option-injection
- **Opens its own run**: false
- **Requires an open `dt.run()`**: true
- **Target file**: the module that calls generateText or streamText
- **Typical path**: `app/api/chat/route.ts`, `src/agent.ts`
- **Grep signals**: ["generateText(", "streamText(", "from 'ai'"]
- **Emits**: [run.started, run.completed, run.errored, llm.called, llm.responded, tool.called, tool.responded]

> **This integration emits nothing outside an open run.** No error, no
> warning. If the plan does not include a run context, the plan is wrong.

## Quick Start

```bash
npm install dunetrace ai
```

```typescript
import { Dunetrace, wrapGenerateText } from "dunetrace";
import { generateText } from "ai";
import { openai } from "@ai-sdk/openai";

const dt = new Dunetrace();   // local dev, no API key needed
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
to the imported function. The `dt.run()` goes around the call site.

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

1. **Is a run open?** This integration attaches to a run that is already open. Outside one it emits nothing, silently. Confirm your top-level call is inside `dt.run(...)` (or a decorator that opens one).

2. **Did the process flush?** Events ship from a background thread. Call
   `await dt.shutdown()` before the process exits, or the buffer dies with it.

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

5. **Turn on debug logging.** `new Dunetrace({ debug: true })` logs every event as it is buffered and
   every batch as it ships.

**Runs appear but no signals?** That is usually correct, not a fault. The
detector polls every 5 seconds, and a healthy run produces no signals. Several
detectors also need cross-run baselines and stay dormant until the agent has
run history. Check `docker compose logs detector` if you expected one.

## Source

Full guide: `docs/integrate-vercel-ai.md` in the dunetrace/dunetrace repository.
