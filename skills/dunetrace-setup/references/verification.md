# Verification and failure handling

Shared reference. Read this in Phase D, before you claim anything worked.

The first question is always *which Dunetrace is this agent sending to*. The
answer decides what you can check yourself and what only the user can see.

---

## Step 1: Choose the target

Ask the user if the project does not make it obvious. Never guess, and never
fall back to localhost: a trace sent to the wrong place looks like silence.

| Target | How you know | Go to |
|---|---|---|
| **Hosted Dunetrace** | Dunetrace gave the user's company its own `https://` address | Step 2A |
| **Local self-hosted** | The user runs the stack on this machine | Step 2B |
| **Remote self-hosted** | The user names a Dunetrace server that they or their team run | Step 2C |
| **No reachable backend** | None of these exists yet, or none answers | Step 2D |

### What the settings mean

| Setting | Meaning |
|---|---|
| `DUNETRACE_ENDPOINT` | Base URL events are sent to. The SDK adds `/v1/ingest` itself. |
| `DUNETRACE_API_KEY` | The key that sends events. Secret. |
| `DUNETRACE_DSN` | Endpoint and key in one value. Secret. Used for whichever of the two above is not set. |
| `DUNETRACE_API_URL` | The Customer API, for approvals and packs, and for reading runs back when self-hosting. **Never where events go.** |

Both SDKs read these from the environment, and a constructor argument wins over
them. With no endpoint, the constructor raises `MissingEndpointError`. Older
versions fail silently instead, so check the installed one:

- Python before 0.6.1 and TypeScript before 0.7.2 send to
  `http://localhost:8001` when no endpoint is set.
- TypeScript before 0.7.0 ignores these variables. Upgrade, or pass `endpoint`
  and `apiKey` to the constructor.

Look settings up by name. You may show the value of `DUNETRACE_ENDPOINT`, never
that of a key or DSN. The user sets secrets privately, outside this conversation.

---

## Step 2A: Hosted Dunetrace

The key can send events but cannot read runs back, and the dashboard needs a
person to sign in. So you confirm delivery, and **the user confirms the run**.

Do not call `/v1/agents` or `/v1/runs` on a hosted address, with or without the
key, and do not use the Dunetrace MCP server for it. Do not probe `/ready`: it
leads to the sign-in page. Never ask for a password, a session cookie or an
administrator credential, and do not drive or scrape the user's signed-in
browser.

### 1. Confirm the address

The company's address serves both events and the dashboard. Take it from what
Dunetrace gave the user; do not build it from the company's name. Show the user
the `DUNETRACE_ENDPOINT` in use and ask whether it is that address. It starts
with `https://` and has no path: no `/v1/ingest`, no `/api`. With a DSN, the user
compares the part after the `@` themselves.

### 2. Agree on one synthetic run

Synthetic means **made-up input through the real, instrumented entry point**. A
separate script that opens its own run tests only the address and the key. Use
one to narrow down a failure, never as verification.

Before running anything, tell the user the address, the agent id, the exact
input, the fields that will be sent, and any real model calls or tools it will
trigger. Wait for a yes.

### 3. Run it and capture the run ID

Make two temporary changes. The first prints each event, the second shows what
the server answered.

**Python**, where the client is created:

```python
import logging
logging.basicConfig()
logging.getLogger("dunetrace").setLevel(logging.DEBUG)
dt = Dunetrace(emit_as_json=True)  # add the argument to the existing call
```

**TypeScript**: add `emitAsJson: true` to the existing `new Dunetrace({...})`.
The SDK logs no answers, so write this outside the project and run the agent
with `NODE_OPTIONS="--require /tmp/dt-status.cjs"`:

```bash
cat > /tmp/dt-status.cjs <<'EOF'
const send = globalThis.fetch;
globalThis.fetch = async (url, init) => {
  const answer = await send(url, init);
  if (String(url).endsWith("/v1/ingest")) console.error(`dt-status: HTTP ${answer.status}`);
  return answer;
};
EOF
```

Always run through this filter. Events contain the agent's inputs and outputs,
and an error can quote the key. The filter prints neither:

```bash
<command that runs the agent once> 2>&1 | grep --line-buffered -oE \
  -e '^\{"ts":"[^"]*","level":"info","logger":"dunetrace","event_type":"[^"]*","agent_id":"[^"]*","run_id":"[^"]*","agent_version":"[^"]*","step_index":[0-9]+' \
  -e 'Shipped [0-9]+ events\. status=[0-9]{3}' \
  -e '^dt-status: HTTP [0-9]{3}' \
  -e 'Re-sent [0-9]+ events' \
  -e '(Ingest rejected|Failed to ship|Dropping) [0-9]+ events[^:]{0,40}' \
  -e 'Backend unreachable|MissingEndpointError|no run was open when'
```

Note the `run_id`, `agent_id` and `ts` of the `run.started` line. With
sub-agents there are several; use the entry point's. Then read the answers:

| Answers | Meaning | Next |
|---|---|---|
| Every one is `202`, or a failure was later `Re-sent` | **EVENTS ACCEPTED, NOT YET CONFIRMED** | Continue with 4 |
| Any `200` | Not Dunetrace's answer. The SDK followed a redirect, usually to the sign-in page, and counted that as sent. | E18 |
| Any other status or error | Not all events arrived | Error taxonomy, then run again |
| Events but no answer | Delivery is unknown. Silence is not success. | Check the second change took effect |
| Nothing at all | The instrumented code did not run, or this is another client | E5 |

A rerun has a new run ID. Use only the latest from here on.

### 4. The user finds that run

With the confirmed address and a captured run ID, give the user
`<address>/runs/<run-id>`. If either is missing, give no link. A link is only a
place to look: it can be written for a run that never arrived.

The user signs in on their own. The ingest key is not a sign-in; someone without
an account asks their Dunetrace contact for an invitation. Ask the user to **read
these back**, rather than whether it looks right:

| On the run's page | Required |
|---|---|
| The line at the top: run ID, agent, start time in UTC | All three equal what you captured. If not, it is another run: E19 |
| **Event log** tab, **Step** column | A number above 0. If not, nothing inside the run was recorded: E17 |
| Event log, `run.completed` or `run.errored` | Present. If not, the run is still arriving: E19 |
| Event log, click the `run.started` row | No `implicit` field. If it says `true`: E16 |
| Event log, filter `llm.called`, if the agent calls a model | At least one row. If none: E17 |

Two things on this dashboard mislead:

- **If the run is not found, the link opens the normal home page**, without an
  error. Other runs there prove nothing. Go to E19.
- **"Steps" in the page header is not the step count.** When that is zero, the
  header shows the number of events. Use the Step column.

### 5. Report

**VERIFIED** needs every row above, for this run ID. Say who confirmed it and
what was not covered:

> VERIFIED. You found run `<run-id>` of `my-agent` in your company's dashboard,
> with 7 steps, an explicit run boundary and 4 LLM calls. It was sent from this
> machine with made-up input. Your deployed environment has not been checked.

If the user cannot look now, or a row could not be checked:

> EVENTS ACCEPTED, NOT YET CONFIRMED. The server accepted run `<run-id>`.
> Not confirmed: the missing rows. Sign in at `<address>/runs/<run-id>`
> to check them.

Then undo the temporary changes and show that the diff no longer has them.

---

## Step 2B: Local self-hosted

Run both probes. They are cheap and they decide everything after this.

```bash
curl -s -m 2 -o /dev/null -w '%{http_code}' http://localhost:8001/ready; echo
curl -s -m 2 -o /dev/null -w '%{http_code}' http://localhost:8002/ready; echo
```

| Result | Case | What to do |
|---|---|---|
| Both `200` | **Stack is up** | Verify for real, below. |
| Both `000` | **No stack** | Step 2D. |
| `200` on 8001, `000` on 8002 | **Ingest only** | Events will land. You cannot read them back; give the user manual steps. |
| Either returns `503` | **Stack starting or unhealthy** | Read the body. See E2. |

A healthy `/ready` looks like this. The `schema_version` and `required` fields
matter, not just the status:

```json
{"status":"ok","version":"0.5.0","db":"ok","schema_version":13,"required":13,
 "pool":{"size":1,"min":2,"max":10,"idle":1}}
```

### Confirm events arrived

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

The run must be the one you just made. Compare its `started_at`, or its ID if you
captured one as in Step 2A. An older run proves nothing about this change.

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

---

## Step 2C: Remote self-hosted

Only for a server the user named. Ingest and the Customer API may be on different
hosts: `DUNETRACE_ENDPOINT` is the first, `DUNETRACE_API_URL` the second. Probe
`/ready` on each.

If both answer `200`, follow Step 2B with those hosts. Here an `ingest` key may
read runs. If the server requires one, add it to every command without printing
it:

```bash
printf 'Authorization: Bearer %s' "$DUNETRACE_API_KEY" \
  | curl -s -H @- "$DUNETRACE_API_URL/v1/agents/<agent-id>/runs?limit=5"
```

If one does not answer, report which failure it was (E1, E3, E12) and stop. Do
not silently fall back to localhost. If only ingest answers, the best you can
report is EVENTS ACCEPTED, NOT YET CONFIRMED. Ask the user to check the run in
their own dashboard, with the table in Step 2A.

---

## Step 2D: No reachable backend

This is normal and it is not a blocker. Finish the instrumentation, then say:

> UNVERIFIED. Instrumented, but no Dunetrace stack is reachable, so I could not
> confirm events arrived. Start one with `docker compose up -d` in your Dunetrace
> checkout, run your agent once, then check `http://localhost:3000`.

If the user expected a hosted or remote address to answer, do not suggest a
local stack. Give them the failure and its next step from the taxonomy.

Do not install Docker. Do not start containers the user did not ask for. Do not
report the integration as verified.

### If there is no runnable entry point

Some repositories cannot be exercised without credentials, a database, or a
deployed environment. Say so and hand over exact steps:

> UNVERIFIED. I could not run the agent here. To check:
>   1. `docker compose up -d` in your Dunetrace checkout
>   2. Run your agent once, however you normally do
>   3. `curl -s localhost:8002/v1/agents` and look for `my-agent`
>   4. If it is missing, work down the failure table in
>      `docs/integrate-<framework>.md` under "If nothing arrives"

For hosted, replace 1 and 3: set `DUNETRACE_ENDPOINT` and `DUNETRACE_API_KEY`
where the agent runs, then capture and check the run as in Step 2A.

---

## Error taxonomy

Every row has a specific fix. Never surface a stack trace or a raw exception to
the user; translate it into one of these.

Fix one cause, then run once more. If the same failure returns, stop and hand it
over. For hosted, that is the user's Dunetrace contact, with the address, run ID,
time and status. Never the key.

### Connectivity

**E18. Missing or incorrect endpoint.** `MissingEndpointError`, a `404`, a `405`,
or a `200` where ingest answers `202`. `DUNETRACE_ENDPOINT` must be only the base
URL, with `https://` on hosted.
With `/v1/ingest` or `/api` at the end, events go to a page that does not take
them. On hosted, a `404` can also mean a misspelled company address. Compare it
with the one Dunetrace gave the user. If it is right, check that the variable
reaches the process: `.env` is not always loaded.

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

**E12. DNS or TLS failure on a hosted or remote address.** Python prints
`URLError`, TypeScript `Backend unreachable`. Find out which failure it is:

```bash
curl -sS -m 10 -o /dev/null "$DUNETRACE_ENDPOINT"; echo "exit $?"
```

`curl` exits 6 (DNS), 28 (timeout), or 35/60 (TLS). Exit 0 means only that the
connection works. For DNS, check the spelling, then VPN or network access. For
TLS on a hosted address, a company proxy that inspects traffic is the likely
cause: the user's IT team can supply its certificate, for `SSL_CERT_FILE`
(Python) or `NODE_EXTRA_CA_CERTS` (Node). On self-hosted, a self-signed
certificate is the common case, and the operator's call. Never disable
certificate verification.

### Authentication

**E20. 401 when sending events.** The key is missing, invalid, inactive, or
belongs to another company: on hosted, a key works only at its own company's
address. In the shell that starts the agent, see whether there is one, without
showing it:

```bash
[ -n "$DUNETRACE_API_KEY" ] && echo set || echo missing
```

If it is set, the user compares it privately with the one they were given. If
that matches, they ask whoever issued it for a new one. Do not retry unchanged:
the SDK drops these events.

**E21. 403 when sending events.** Not the key: ingest answers a bad key with 401.
A firewall or proxy in between refused the request. Try from another network, or
ask whoever runs the network. Do not replace the key.

**E8. 401 from the Customer API.** Self-hosted only; on hosted, do not call it
(Step 2A). The key is missing, invalid, or inactive.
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

**E19. Accepted, but the run is not in the dashboard.** Ingest stores events
before it answers `202`, so a run normally shows within a minute. In order:

1. Wait a minute and open the same link again. If the end of the run is still
   missing, check that the process shut down cleanly (E5).
2. Check the browser's address. Each company has its own, with its own sign-in.
   The start of it must equal `DUNETRACE_ENDPOINT`; an old bookmark or another
   company's dashboard will not have this run.
3. On **Runs**, choose Month and search for the full run ID.

An empty list, or a list of other runs, is not the run. If it is still missing,
the state stays EVENTS ACCEPTED, NOT YET CONFIRMED.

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
per-agent sub-quota. Hosted also limits each network address. Honour
`Retry-After`, or wait a minute, then run once more. Not an instrumentation
fault. The Python SDK retries while the process lives; **the TypeScript SDK
drops the events without a message**, unless a `DurableRetryEmitter` is set up.

**E22. 5xx when sending events.** The events were not stored. A `503` is usually
brief. Retries work as in E10, so wait a minute and run once more. If it
persists, the service is down or, on hosted, the company is not active: hand it
over. For self-hosted, see E2.

**E11. 413.** Batch too large. An SDK default will not hit this; a hand-rolled
client can.

**E16. The run is implicit.** Step 4 prints `implicit: True`, or `run.started`
shows `implicit` in the hosted event log. Events arrive, but the SDK guessed the
run boundary, so its signals are held in shadow and no in-path policy acts on it.
The instrumentation missed the entry point: wrap the
function that owns a whole agent turn (`@dt.agent()` / `@dt.trace`,
`dt.run()`), or use the framework entry point the reference names. Not
verified until a rerun shows `implicit: False`, or no `implicit` field on hosted.

**E17. Tool events but no LLM calls.** Step 4 prints `llm calls: 0`, or the
hosted event log has no `llm.called`, for an agent that calls a model, and
`total_tokens` is 0. The LLM client was never patched: add `dt.init()` at startup (Python) or `autoInstrument()` / a client wrapper
(TypeScript), before the first LLM call. A decorator or `dt.run()` alone records
tool functions only.

### Scope

**E14. No runnable entry point.** Not an error. Report it as unverified with
manual steps, per Step 2D.

**E15. The build was already broken.** Say so explicitly, name the pre-existing
failure, and do not attribute it to instrumentation. Two fix attempts maximum,
then stop.

---

## What "verified" is allowed to mean

Report exactly one state.

Say **VERIFIED** only when the run you just made appeared with a step count above
zero, an explicit run boundary (Step 4 shows `implicit: False`) and, for an agent
that calls a model, `llm calls` above zero. On hosted, the user has read all of
that back from their own dashboard, for the same run ID, agent and time.

Say **EVENTS ACCEPTED, NOT YET CONFIRMED** when every batch was answered with
`202` but the run has not been read back, or a requirement failed or could not be
checked. Name it, and fix what failed.

Say **UNVERIFIED** when no backend was reachable, nothing was run, or delivery
failed or is unknown. Give the next step.

None of these is verification, alone or together: a `200` or `202`, a healthy
`/ready`, an import or start without errors, a dashboard link, a sign-in page, an
earlier run, an empty list, or a separate test script.

Never infer success from the absence of an exception. The failure this whole
skill exists to prevent is instrumentation that raises nothing and records
nothing.
