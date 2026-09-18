# langdock: Dunetrace instrumentation reference

<!-- GENERATED from docs/integrate-langdock.md by scripts/gen_skill_references.py.
     Do not edit here. Edit the guide and regenerate. -->

## Facts

- **Language**: none
- **Install**: `none`
- **Primary symbol**: `POST /v1/otlp/traces`
- **Mechanism**: otlp
- **Opens its own run**: true
- **Requires an open `dt.run()`**: false
- **Target file**: no code change; a URL in Langdock workspace settings
- **Typical path**: Workspace Settings, Assistants settings, Tracing cloud URL
- **Grep signals**: []
- **Emits**: [run.started, run.completed, run.errored, llm.called, llm.responded, tool.called, tool.responded, retrieval.called, retrieval.responded]

## Quick Start

Langdock emits OpenTelemetry traces natively — no code changes, just a URL:

```
Langdock → Workspace Settings → Assistants settings
→ Enable "Allow assistant logs"
→ Tracing cloud URL: https://<your-public-dunetrace-url>/v1/otlp/traces
```

Locally, expose the ingest service first with `ngrok http 8001` and use the printed `https://...ngrok-free.app/v1/otlp/traces` URL. In production, point it at a real public hostname instead.

## Where this goes

There is no file to edit. Langdock emits OpenTelemetry natively, and
the integration is a URL in its workspace settings pointing at Dunetrace's OTLP
receiver.

The only local requirement is that your ingest service is reachable from
Langdock's servers. A loopback-bound `localhost:8001` is not, which is why the
quick start uses `ngrok`.

## Verification

Trigger any assistant execution, then:

```bash
docker compose logs ingest --tail=20   # look for "OTLP traces received"
```

Open the dashboard at `http://localhost:3000` — the assistant appears as an agent under its `service.name`. Detectors run within ~5-10 seconds of the run completing.


### If nothing arrives

Work down this list. The first two cover almost every case.

1. **Is a run open?** Confirm "Allow assistant logs" is enabled and the tracing URL is reachable from Langdock's servers, not a loopback address.

2. **Did the process flush?** Events ship from a background thread. Call
   `await dt.shutdown()` before the process exits, or the buffer dies with it.

3. **Did the traces reach ingest?**

   ```bash
   docker compose logs ingest --tail=20   # look for "OTLP traces received"
   ```

**Runs appear but no signals?** That is usually correct, not a fault. The
detector polls every 5 seconds, and a healthy run produces no signals. Several
detectors also need cross-run baselines and stay dormant until the agent has
run history. Check `docker compose logs detector` if you expected one.

## Source

Full guide: `docs/integrate-langdock.md` in the dunetrace/dunetrace repository.
