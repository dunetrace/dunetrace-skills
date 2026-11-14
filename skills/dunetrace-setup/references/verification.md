# Verification and failure handling

Shared reference. Read this in Phase D, before you claim anything worked.

Dunetrace is self-hosted. There is no cloud endpoint to assume, so the first
question is always *which deployment am I talking to*, and the answer changes
what "verified" means.

---

## Step 1: Classify the deployment

Run both probes. They are cheap and they decide everything after this.

```bash
curl -s -m 2 -o /dev/null -w '%{http_code}' http://localhost:8001/ready; echo
curl -s -m 2 -o /dev/null -w '%{http_code}' http://localhost:8002/ready; echo
```

If a `DUNETRACE_API_URL` is configured in the project, probe that host too
instead of assuming localhost.

| Result | Case | What to do |
|---|---|---|
| Both `200` | **Local stack** | Verify for real. Full Phase E. |
| Both `000` and no remote URL configured | **No stack** | Instrument anyway. Do not block. See below. |
| Both `000` but a remote `DUNETRACE_API_URL` exists | **Remote stack** | See Remote below. |
| `200` on 8001, `000` on 8002 | **Ingest only** | Events will land. You cannot read them back; give the user manual steps. |
| Either returns `503` | **Stack starting or unhealthy** | Read the body. See E2. |

A healthy `/ready` looks like this. The `schema_version` and `required` fields
matter, not just the status:

```json
{"status":"ok","version":"0.5.0","db":"ok","schema_version":13,"required":13,
 "pool":{"size":1,"min":2,"max":10,"idle":1}}
```

### No stack

This is normal and it is not a blocker. Finish the instrumentation, then say:

> Instrumented. No Dunetrace stack is reachable, so I could not confirm events
> arrived. Start one with `docker compose up -d` in your Dunetrace checkout,
> run your agent once, then check `http://localhost:3000`.

Do not install Docker. Do not start containers the user did not ask for. Do not
report the integration as verified.

### Remote

A remote deployment needs an endpoint and usually a key. The Python SDK reads
`DUNETRACE_API_URL` and `DUNETRACE_API_KEY` from the environment. **The
TypeScript SDK reads neither**, so in a TS project those values must be passed
to the constructor explicitly.

Probe the remote `/ready` the same way. If it answers, verify against it by
substituting the host in every command below. If it does not, report which
failure it was (E1, E12) and stop; do not silently fall back to localhost.

---

## Step 2: Confirm events arrived

Only after a run has actually executed. The detector polls every 5 seconds, so
allow about 10 before concluding anything.

```bash
# 1. Does the agent exist at all?
curl -s "http://localhost:8002/v1/agents" \
  | python3 -c "import json,sys; print([a['agent_id'] for a in json.load(sys.stdin)['agents']])"

# 2. Did runs land?
curl -s "http://localhost:8002/v1/agents/<agent-id>/runs?limit=5"

# 3. Did anything fire?
curl -s "http://localhost:8002/v1/agents/<agent-id>/signals?limit=5"

# 4. Is the run exact, and did the LLM calls land in it? (<run-id> from step 2)
curl -s "http://localhost:8002/v1/runs/<run-id>" | python3 -c "import json,sys; ev=json.load(sys.stdin)['events']; s=next(e['payload'] for e in ev if e['event_type']=='run.started'); print('implicit:', s.get('implicit') is True, '| llm calls:', sum(e['event_type']=='llm.called' for e in ev))"
```

Step 4 is what separates a working integration from one that only looks like
it. `implicit: True` means no run boundary was found: the SDK opened the run
itself on the first LLM call, and every signal from it is held in shadow (E16).
`llm calls: 0` on an agent that calls a model means the LLM client was never
patched (E17).

Response shapes: `{"agents": [...], "page": {...}}`,
`{"runs": [...], "page": {...}}`, `{"signals": [...], "page": {...}}`.

**A 200 is not evidence.** `GET /v1/agents/<anything>/runs` returns `200` with
an empty `runs` list for an agent that has never reported. Check the list, not
the status code.

A verified run looks like this. `step_count` above zero is the thing worth
reading; it means events were correlated into a run, not just accepted.

```json
{"run_id":"0a0b7fa5-...","agent_id":"my-agent","exit_reason":"run.completed",
 "step_count":12,"total_tokens":720,"signal_count":1,"has_signals":true}
```

### If the Dunetrace MCP server is already connected

Tools like `list_agents`, `get_agent_runs` and `get_run_detail` are read-only
and available by default. Use them instead of curl when they are already in
session. Do not install or configure the MCP server as part of this work; it is
a separate setup and not a dependency of instrumentation.

### If there is no runnable entry point

Some repositories cannot be exercised without credentials, a database, or a
deployed environment. Say so and hand over exact steps:

> I could not run the agent here, so events are unverified. To check:
>   1. `docker compose up -d` in your Dunetrace checkout
>   2. Run your agent once, however you normally do
>   3. `curl -s localhost:8002/v1/agents` and look for `my-agent`
>   4. If it is missing, work down the failure table in
>      `docs/integrate-<framework>.md` under "If nothing arrives"

---

## Error taxonomy

Every row has a specific fix. Never surface a stack trace or a raw exception to
the user; translate it into one of these.

### Connectivity

**E1. Connection refused.** `curl` exits 7, HTTP code `000`.
Nothing is listening. Locally: `docker compose up -d`. Remote: the host is down
or the port is not exposed. Compose binds every port to `127.0.0.1`, so a stack
on another machine is not reachable without a tunnel or a published port.

**E2. Ready returns 503.** The body names the cause.
`"db":"no_pool"` or an exception class means Postgres is not up yet; wait and
retry. `schema_version` below `required` means migrations have not finished, or
the image is newer than the database. Wait, then check
`docker compose logs ingest`. Do not instrument around this; it resolves itself
or it is an operator problem.

**E3. 404 on `/ready`.** Something is listening on that port, but it is not
Dunetrace. Check for a port collision before assuming the stack is broken.

**E12. DNS or TLS failure on a remote host.** `curl` exits 6 (DNS), 28
(timeout), or 35/60 (TLS). Report which. A self-signed certificate on a
self-hosted deployment is the common case; that is the operator's call, not
something to work around by disabling verification.

### Authentication

**E8. 401 from the Customer API.** The key is missing, invalid, or inactive.
Keys are stored as a SHA-256 hash and verified with
`WHERE key_hash = ... AND active = TRUE`. A key inserted into `api_keys` by hand
never authenticates. Mint one properly: the `ADMIN_API_KEY`-gated bootstrap on
ingest, then `POST /v1/keys` with `{"scopes": ["ingest"]}` for the agent.

**E9. 403 with a scope message.** The key is valid but lacks the scope. Agent
keys carry `ingest` only, by design. This is correct behaviour, not a
misconfiguration: report it and do not try to widen the key.

**E13. Dev mode accepts anything.** With `AUTH_MODE=dev`, the default in local
compose, authentication is skipped entirely and **an invalid key still returns
200**. Verified locally in this state. So a local success proves nothing about
whether the production key is right. Say so rather than implying the key was
validated.

### Ingestion

**E5. Agent missing from `/v1/agents` after a run.** In order of likelihood:

1. No run was open, on an integration whose reference says **Requires an open
   `dt.run()`: true**. Those still record nothing outside a run. Elsewhere, a
   patched LLM call with no run open is recorded as an implicit run under the
   configured agent id (`dt.init(agent_id=...)`, `defaultAgentId`,
   `DUNETRACE_AGENT_ID`) or else the script's name, so look for the agent under
   that name before concluding nothing arrived.
2. The process exited without flushing. Python registers an `atexit` hook, but
   `dt.shutdown()` at a point you control is the reliable answer. TypeScript
   needs `await dt.shutdown()`.
3. The SDK is pointed somewhere else. Check the endpoint actually in use.
4. The code path never executed. Confirm the instrumented function ran at all.

**E6. Runs present, no signals.** Usually correct, not a fault. A healthy run
produces no signals. Several detectors are also gated on cross-run baselines
and stay dormant until the agent has history, and the manifest's
`structural_shadow` detectors write signals that do not alert. Every signal of
an implicit run is shadow too (E16). Check `docker compose logs detector` only
if a signal was genuinely expected.

**E7. 422 from `POST /v1/ingest`.** The payload did not validate. This means
hand-rolled ingestion, not the SDK. Point the user at the SDK.

**E10. 429.** Rate limited. The key's `rate_limit_rpm` defaults to 600, with a
per-agent sub-quota. Honour `Retry-After`. Not an instrumentation fault.

**E11. 413.** Batch too large. An SDK default will not hit this; a hand-rolled
client can.

**E16. The run is implicit.** Step 4 prints `implicit: True`. Events arrive, but
the SDK guessed the run boundary, so its signals are held in shadow and no
in-path policy acts on it. The instrumentation missed the entry point: wrap the
function that owns a whole agent turn (`@dt.agent()` / `@dt.trace`,
`dt.run()`), or use the framework entry point the reference names. Not
verified until a rerun shows `implicit: False`.

**E17. Tool events but no LLM calls.** Step 4 prints `llm calls: 0` for an agent
that calls a model, and `total_tokens` is 0. The LLM client was never patched:
add `dt.init()` at startup (Python) or `autoInstrument()` / a client wrapper
(TypeScript), before the first LLM call. A decorator or `dt.run()` alone records
tool functions only.

### Scope

**E14. No runnable entry point.** Not an error. Report it as unverified with
manual steps, per Step 2.

**E15. The build was already broken.** Say so explicitly, name the pre-existing
failure, and do not attribute it to instrumentation. Two fix attempts maximum,
then stop.

---

## What "verified" is allowed to mean

Say **verified** only when a run appeared with `step_count > 0` and Step 4
shows `implicit: False` and, for an agent that calls a model, `llm calls` above
zero.

Say **events accepted, not yet confirmed** when the SDK shipped without error
but you could not read them back.

Say **unverified** when no stack was reachable or nothing was run.

Never infer success from the absence of an exception. The failure this whole
skill exists to prevent is instrumentation that raises nothing and records
nothing.
