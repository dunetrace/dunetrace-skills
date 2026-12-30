# Dunetrace skills

Coding-agent skills for [Dunetrace](https://github.com/dunetrace/dunetrace), the
runtime reliability layer for AI agents.

A skill is a set of instructions your coding agent loads on demand. These ones
let Claude Code, Cursor or Codex do Dunetrace work in your repository directly,
instead of you reading a guide and hand-editing files.

They version independently of the platform. The per-framework reference files
are generated from the platform's own integration guides, so they cannot drift
from the SDK.

## Skills

| Skill | What it does |
|---|---|
| **`dunetrace-setup`** | Instruments your repo with Dunetrace. Finds the real agent entry point, confirms it with you, makes the smallest change that records it, verifies events arrived, and reports which detectors are now active. Also handles debugging an integration that produces no events, and extending an existing one to a new code path. |

## Quick start

You run one command in a **terminal**, then type one prompt inside your
**coding assistant**. Installing the skill does not change your application.

### Before you start

- Codex, Claude Code or Cursor, and a repository containing your agent.
- Node.js with `npx`, for the installer only. Your application does not need to
  use Node. The installer (`skills` 1.13.1) asks for Node 22.20 or later; we
  tested 22.20.0 and 24.22.1. No Node? [Install by hand](#install-by-hand).
- Somewhere to send traces: a [hosted workspace](#hosted-workspace), or a
  [self-hosted stack](#self-hosted).

### 1. Install the skill (terminal)

From the root of your agent's repository:

```bash
npx skills add dunetrace/dunetrace-skills --skill dunetrace-setup
```

The installer may ask which assistants to install for. To choose up front, run
the one line that matches yours instead:

```bash
npx skills add dunetrace/dunetrace-skills --skill dunetrace-setup -a codex
npx skills add dunetrace/dunetrace-skills --skill dunetrace-setup -a claude-code
npx skills add dunetrace/dunetrace-skills --skill dunetrace-setup -a cursor
```

Keep the **Project** scope when asked. The installer may then offer an unrelated
`find-skills` skill. Answer **No**: Dunetrace does not need it, and it installs
into your user directory.

### 2. Set the destination (privately)

#### Hosted workspace

Your application can run on your own machine and still send traces to Dunetrace.
Dunetrace gives you:

- a **dashboard invitation**, for signing in to view runs
- an **ingest URL** and an **ingest key**, for your application to send traces

Set both values yourself, in a secret manager or a git-ignored `.env` file that
your application loads. The SDKs read the environment, not `.env` itself.

```dotenv
DUNETRACE_ENDPOINT=https://<your-ingest-host>
DUNETRACE_API_KEY=<your-ingest-key>
```

Use the ingest URL as given, not the dashboard URL, and do not add
`/v1/ingest`. Never put the key in a chat prompt, source control or a
command-line argument.

#### Self-hosted

Start a stack with the
[platform quickstart](https://github.com/dunetrace/dunetrace/blob/main/docs/quickstart.md),
then point your application at its ingest service:

```dotenv
DUNETRACE_ENDPOINT=http://localhost:8001
```

The local quickstart runs with authentication off, so it needs no key.

### 3. Run the skill (coding assistant)

Open the same repository in your assistant and type this in the chat, not the
terminal:

| Assistant | Type |
|---|---|
| Codex | `$dunetrace-setup`, or `/skills` to pick from a list |
| Claude Code | `/dunetrace-setup` |
| Cursor | `/dunetrace-setup` |

**Codex uses `$`, not `/`.** A prompt you can copy, for a hosted workspace:

```text
/dunetrace-setup Connect this repository to our hosted Dunetrace workspace.

- Send traces to the hosted endpoint, not localhost. I set DUNETRACE_ENDPOINT
  and DUNETRACE_API_KEY privately. Check that the names exist, but never read,
  print or ask for their values.
- Find our agent framework and entry points, and tell me which one you would
  instrument.
- Propose the smallest change that works: package, files and lines, where a run
  starts and ends, what data is captured and where it is sent.
- Do not install packages, edit files, run the application or send any data
  until I approve the plan.
```

In Codex, start with `$dunetrace-setup`. For a self-hosted stack, replace the
first bullet with "Send traces to my local stack at http://localhost:8001."

You can also just describe the task. Each skill's description triggers it
without you naming it, so "add Dunetrace to this repo" or "Dunetrace is
installed but no runs are showing up" can reach `dunetrace-setup` on its own.
Naming it is more reliable, especially in Codex CLI 0.176 and later, which leaves
descriptions out of its initial skill list by default.

### 4. What happens next

1. The assistant finds your framework and agent entry point.
2. You review the proposed changes, and approve or correct them.
3. The assistant adds the SDK and instruments your application.
4. You run an example you are happy to send, using synthetic data.
5. You sign in to your dashboard and find that run. Match the run ID and agent
   name, and check that it contains steps. A successful install or an error-free
   run does not prove that a trace arrived.

## Managing the installation

### What gets installed

| Assistant | Project (default) | User (`-g`) |
|---|---|---|
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Cursor | `.agents/skills/` | `~/.agents/skills/` |

Each install is a `dunetrace-setup/` folder holding `SKILL.md` and `references/`.
If you pick Claude Code together with another assistant, `.claude/skills/` holds
a link to the copy in `.agents/skills/`. Cursor also reads `.cursor/skills/`.

A project install also writes `skills-lock.json`, which records the source,
commit and content hash. Commit it with the skill folder to share the same
version with your team; `npx skills install` restores the skill from it.

Prefer a project install. A user install (`-g`) makes the skill available in all
your repositories and is not shared with your team.

The installer sends anonymous usage data to its maintainers, not to Dunetrace.
Set `DISABLE_TELEMETRY=1` to turn that off, along with its security-audit check.

### Find or reload the skill

| Assistant | See installed skills | If it is missing |
|---|---|---|
| Codex | `/skills` | Restart Codex |
| Claude Code | `/skills` | `/reload-skills` |
| Cursor | **Customize → Skills** | Restart Cursor |

### Update

```bash
npx skills check
npx skills update dunetrace-setup
```

`check` changes nothing. `update` replaces the skill's files, including any
edits you made to them.

### Remove

```bash
npx skills remove dunetrace-setup
```

Add `-g` for a user install. This removes the skill, not the SDK or the
instrumentation in your application. It leaves `skills-lock.json` behind; delete
that file only if it lists no other skills.

### Install by hand

Without Node or npm, clone or download this repository next to yours, review it,
then copy the folder from the root of your agent's repository:

```bash
mkdir -p .agents/skills
cp -R ../dunetrace-skills/skills/dunetrace-setup .agents/skills/
```

For Claude Code, use `.claude/skills` instead. To update, delete the
`dunetrace-setup` folder and copy it again. To remove it, delete the folder.

## Troubleshooting

| Problem | What to do |
|---|---|
| `npx: command not found` | Install [Node.js](https://nodejs.org/), or [install by hand](#install-by-hand). |
| `Map.groupBy is not a function` | Your Node.js is too old for the installer. We saw this on 20.18.0. Check `node --version`, switch to 22.20 or later, then run the install again. |
| Installation stopped partway | Files may be in place even though the installer failed. Run the same install command again on a supported Node.js version; it replaces only the skill's files and lockfile entry. Confirm with `npx skills list` and `npx skills check`. |
| Skill does not appear | Open the assistant at the repository root, check the folder in [What gets installed](#what-gets-installed), then [reload](#find-or-reload-the-skill). `not linked` in `npx skills list` means the installer did not detect an assistant on this machine, not that the files are missing. |
| Endpoint or key missing | Check that the process running your agent loads both variables. An `.env` file does nothing unless your application loads it. |
| No traces visible | Check that you are in the right workspace, that `DUNETRACE_ENDPOINT` is the ingest URL, and that the run finished. Then invoke the skill again with "Dunetrace is installed but no runs are showing up". If you contact Dunetrace, send the run ID and time, never the key. |

## What `dunetrace-setup` does

Five phases, with a stop before anything is written.

1. **Explore.** Language, framework, agent entry points, package manager,
   whether a Dunetrace stack is reachable.
2. **Disambiguate.** Names the entry point back to you. If there is more than
   one, it stops and asks which. It does not guess.
3. **Plan.** Which package, which files, which call site, what environment
   configuration. **Waits for your approval before touching a file.**
4. **Execute.** Installs with your package manager, instruments at the existing
   call sites, verifies the build. Two fix attempts, then it stops and reports.
5. **Report.** Confirms events actually arrived, then says which detectors can
   now fire and what instrumentation would enable the rest.

It is deliberately conservative. It instruments at existing call sites and will
not create wrapper modules, move logic between files, change function
signatures, or alter streaming behaviour. If a plan would change what your
application does, the approach is wrong.

It never reads or prints an API key value. It greps for key names.

### Detector coverage

The part that is hard to get from a guide. After instrumenting, it reports which
of Dunetrace's detectors your event stream can actually trigger:

```
Instrumented: run lifecycle, LLM calls, tool calls

Structural detectors:  25 of 34 can fire
  dormant (baselines):  1  STEP_COUNT_INFLATION (arms once baselines build)
  needs config:         1  UNRESOLVED_AMBIGUITY (set IRREVERSIBLE_TOOLS)
Semantic evaluators:    0 of 7   (opt-in, needs SEMANTIC_WORKER_ENABLED=true)
Voice pack:             0 of 9   (not enabled)

Not active:
  RAG_EMPTY_RETRIEVAL        needs retrieval.called / retrieval.responded
  MEMORY_POISONING           needs the agent memory channel

Add retrieval instrumentation to enable 2 more.
```

Counts come from a manifest generated against the live detector set, not from
anything hardcoded here. This is what catches the common failure where
instrumentation looks fine and half the detectors can never fire.

## Frameworks

Python: LangChain, LangGraph, CrewAI, AutoGen, Haystack, LlamaIndex, OpenAI
Agents SDK, Pydantic AI, smolagents, LiteLLM, Dify, Hermes, and plain
OpenAI / Anthropic / Mistral / Bedrock clients.

TypeScript: Vercel AI SDK, and plain OpenAI / Anthropic / Mistral clients.

Zero-code: any agent already emitting OpenTelemetry, via the OTLP receiver.

LangChain.js is not supported. The TypeScript SDK has no equivalent to the
Python callback-handler integration, and the skill says so rather than
improvising one.

## How the reference files stay correct

`skills/dunetrace-setup/references/*.md` are generated from `docs/integrate-*.md`
in [dunetrace/dunetrace](https://github.com/dunetrace/dunetrace) by
`scripts/gen_skill_references.py`. `detectors.manifest.json` is generated from
the live detector set by `scripts/gen_detector_manifest.py`.

Both are committed here so that installing a skill is a plain file copy with no
network call at invocation time, which matters because Dunetrace is frequently
self-hosted and sometimes air-gapped. CI regenerates both against the platform
repo and fails on any difference, so committed does not mean stale.

**Do not edit a generated file.** Edit the guide it came from and regenerate.
Every generated file says so in its header.

**Push the platform repo first.** CI here checks out `dunetrace/dunetrace` at
`PLATFORM_REF` (currently `main`) and runs its generators. A platform ref that
predates a change made here cannot verify it, so a skills-first push fails the
build until the platform side lands. The workflow detects that case and says so
rather than failing on a missing file.

The same coupling means a platform doc change turns this repo red until someone
regenerates. That is the drift gate working, not a fault. Regenerate with:

```bash
cd ../dunetrace                      # your platform checkout
python scripts/gen_skill_references.py --out ../dunetrace-skills/skills/dunetrace-setup/references
python scripts/gen_detector_manifest.py  --out ../dunetrace-skills/skills/dunetrace-setup/references
```

## Contributing

Issues and pull requests welcome. For anything that changes what a reference
file says, the change belongs in the platform repo's guide, not here.

## License

Apache 2.0. Same as the platform.
