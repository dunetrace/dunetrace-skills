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

## Install

```bash
npx skills add dunetrace/dunetrace-skills --skill dunetrace-setup
```

That installs into the current project. Add `-g` for your user directory, and
`-a` to pick an agent:

```bash
npx skills add dunetrace/dunetrace-skills --skill dunetrace-setup -a claude-code -g
```

### Install directories

| Agent | Project | User |
|---|---|---|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Cursor | `.agents/skills/` or `.cursor/skills/` | `~/.agents/skills/` or `~/.cursor/skills/` |
| Codex | `.agents/skills/` | `$HOME/.agents/skills` |

> **Codex users: prefer a project install.** `npx skills add -g -a codex` writes
> to `~/.codex/skills/`, which is not in the directory list OpenAI documents for
> Codex (`$CWD/.agents/skills`, `$REPO_ROOT/.agents/skills`,
> `$HOME/.agents/skills`, `/etc/codex/skills`). A project-scope install lands in
> `.agents/skills/`, which both sources agree on. We have not verified whether
> `~/.codex/skills/` is read; if you confirm it either way, please open an issue.

Installing by hand works too. Copy `skills/dunetrace-setup/` into any of the
directories above, keeping the folder name.

## Invoke

| Agent | Syntax |
|---|---|
| Claude Code | `/dunetrace-setup` |
| Cursor | `/dunetrace-setup` |
| Codex | `$dunetrace-setup`, or `/skills` to pick from a list |

**Codex uses `$`, not `/`.** That is the one difference worth remembering.

You can also just describe the task. Each skill's description triggers it
without you naming it, so "add Dunetrace to this repo" or "Dunetrace is
installed but no runs are showing up" reaches `dunetrace-setup` on its own.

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
