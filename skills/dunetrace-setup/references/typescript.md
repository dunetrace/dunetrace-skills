# typescript: Dunetrace instrumentation reference

<!-- GENERATED from docs/integrate-typescript-agent.md by scripts/gen_skill_references.py.
     Do not edit here. Edit the guide and regenerate. -->

## Facts

- **Language**: typescript
- **Install**: `npm install dunetrace`
- **Primary symbol**: `dunetrace.Dunetrace`
- **Mechanism**: context-manager
- **Opens its own run**: true
- **Requires an open `dt.run()`**: false
- **Target file**: the module exporting your agent's entry function
- **Typical path**: `src/agent.ts`, `app/api/chat/route.ts`, or `src/index.ts`
- **Grep signals**: ["new OpenAI(", "new Anthropic(", "chat.completions.create", "messages.create"]
- **Emits**: [run.started, run.completed, run.errored, llm.called, llm.responded, tool.called, tool.responded]

## Quick Start

```bash
npm install dunetrace
```

Save as `agent.ts` and run it. No API key and no LLM account needed:

```typescript
// agent.ts
import { Dunetrace } from "dunetrace";

async function webSearch(query: string): Promise<string[]> {
  return [`result for ${query}`];    // stand in for your real search
}

const dt = new Dunetrace({ endpoint: "http://localhost:8001" });          // local stack, no API key needed
const search = dt.tool(webSearch);   // wrap a tool function once

await dt.run("my-agent", { model: "gpt-4o" }, async (run) => {
  const results = await search("capital of France");
  console.log(results);
  run.finalAnswer();
});

await dt.shutdown();
```

```bash
npx tsx agent.ts
```

Start the backend once, locally, before running this: `docker compose up -d`. Requires Node 22+.

## Where this goes

`dt.run()` goes around the **one call that represents a whole agent
turn**. The client wrappers (`dt.wrapOpenAI`, `dt.wrapAnthropic`) or
`autoInstrument()` go once at startup, wherever the client is constructed.
**Without one of them, LLM calls are not recorded**: a run then reports only
`dt.tool()` functions. `autoInstrument()` also records outbound `fetch` calls.

Find the entry point by locating the LLM call:

```bash
grep -rn "chat.completions.create\|messages.create" --include=*.ts --include=*.tsx src app
```

In a Next.js App Router project that is usually a route handler such as
`app/api/chat/route.ts`, and the `dt.run()` wraps the handler body. In a plain
Node service it is usually `src/agent.ts`.

Wrapping the client without opening a run still records, as an *implicit* run
that closes after 30s idle, but its signals stay in shadow (no alerts) because
the boundary is a guess. Open a run at the entry point. If you would rather not
restructure it, `dt.trace(fn, "agent-id")` wraps a function so it opens and
closes its own run.

## Verification

Run your agent once, then check:

1. **Dashboard** — `http://localhost:3000` — the run appears within ~15 seconds
2. **Runs API** — `curl http://localhost:8002/v1/agents/my-agent/runs`

To confirm detectors fire, send a looping run:

```typescript
await dt.run("my-agent", { model: "gpt-4o", tools: ["web_search"] }, async (run) => {
  for (let i = 0; i < 5; i++) {
    run.llmCalled("gpt-4o");
    run.llmResponded({ finishReason: "tool_calls" });
    run.toolCalled("web_search", { query: "same query every time" });
    run.toolResponded("web_search", true, 256);
  }
  run.finalAnswer();
});
await dt.shutdown();
```

`TOOL_LOOP` should appear in the dashboard within ~15 seconds.


### If nothing arrives

Work down this list. The first two cover almost every case.

1. **Is a run open?** This integration opens its own run, so there is nothing to wrap. Confirm `autoInstrument()` (or the client wrapper) actually ran, and ran **before** the first LLM call. Without it the run carries `dt.tool()` calls but no LLM calls.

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

Full guide: `docs/integrate-typescript-agent.md` in the dunetrace/dunetrace repository.
