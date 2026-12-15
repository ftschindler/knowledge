---
type: Tool
title: Freehand
description: Microsoft Research's agent harness that gives a model one bash tool, a 200-word
  runtime prompt and control of its own context, and leaves every other decision to the model.
tags:
- tools
- freehand
- ai-agents
- agents
- python
- cli
status: draft
generated:
  by: opencode/deepseek-v4.1-flash-1017
  at: '2026-12-15T13:37:52Z'
sources:
- id: freehand-repo
  resource: https://github.com/microsoft/FreeHand
  title: 'microsoft/FreeHand: the agent harness that leaves the decisions to the model'
  last_modified: '2026-12-15'
- id: freehand-pypi
  resource: https://pypi.org/project/freehand-ai/
  title: 'freehand-ai on PyPI'
  last_modified: '2026-12-09'
- id: freehand-paper
  resource: https://arxiv.org/abs/2612.02442
  title: 'Freehand: The Bitter Lesson Comes to Agent Harnesses'
  last_modified: '2026-12-09'
---
Freehand[^freehand-repo] is an agent harness from Microsoft Research that gives a model one
`bash` tool, a runtime description of about 200 words and control of its own context, and adds
nothing else. It is alpha, it is part of the AgentOpt series, and it installs from PyPI as
`freehand-ai`[^freehand-pypi].

| | |
| --- | --- |
| Author | Microsoft Research |
| Licence | MIT |
| Language | Python, 3.10 or newer |
| Distribution | `pip install freehand-ai`, or `uv tool install freehand-ai`; the install script brings its own Python 3.12 through uv |
| Version read | 0.1.5, released 9 December 2026; 0.1.0 was the first release, on 2 December |
| Source | [github.com/microsoft/FreeHand](https://github.com/microsoft/FreeHand) |
| Paper | [arXiv 2612.02442](https://arxiv.org/abs/2612.02442) |

## The idea

The project applies the Bitter Lesson to harnesses rather than to models. Preset workflows help
a weak model, the argument goes, and hold a strong one back, so Freehand removes every preset
it can and leaves the rest to the model.

| Decision | A typical harness | Freehand |
| --- | --- | --- |
| How to approach the task | rules, workflows and reminders in a long system prompt | a descriptive runtime prompt, with no rules |
| Which tools to use | dozens of pre-designed tools | one `bash` tool, from which the model builds what the task needs |
| How long a command runs | fixed timeouts and poll intervals | the model sets each command's timeout, and can run jobs detached |
| What stays in context | compaction at a fixed threshold | the model manages its own context at run time |

## What the model sees

Roughly 0.35K tokens and one tool before the task begins. After every turn it also sees a meter
of context size, tokens with the cached share, cost and elapsed time.

Automatic compaction exists as an option and is off by default. With it off, a fallback
summarises only when the context would no longer fit the model's window, so a small model does
not end its turn there. That implementation is adapted from `pi`.

## Interfaces and install

Three front ends share one set of sessions and settings: the terminal, a browser interface
(`freehand web`) and a desktop app in beta. `freehand acp` exposes the same agent over ACP v1
for editors. The terminal runs interactively as `freehand`, resumes with `-c`, and runs headless
with `-p "<prompt>"`, where the activity goes to stderr and the final summary to stdout.

macOS and Linux are supported, with WSL2 for the CLI and the web interface. Native Windows is
announced rather than shipped.

`freehand login` signs in with a ChatGPT Plus or Pro plan, or an API key. Beyond OpenAI the
README lists Anthropic, GitHub Copilot (experimental), Amazon Bedrock, Azure OpenAI, Vertex AI,
any OpenAI-compatible Chat Completions endpoint and a gateway such as LiteLLM. `/model`
switches model and provider inside a running session.

## Against an OpenAI-compatible endpoint

The default provider is `openai-responses`, and against a compatible endpoint that is the wrong
half of OpenAI's API surface. OVH AI Endpoints refuses every Freehand Responses call over a field
Freehand always sends, so the usable path is `openai-chat` plus an `api_key_env` naming the key,
since Freehand will not hand `OPENAI_API_KEY` to an address that is not OpenAI's. The model that
works there is `Qwen3.5-397B-A17B`; `DeepSeek-V4.1-Flash-1017` fails on a separate effort field.
The configuration, the refusals and the meter's blind spot for OVH model names are the subject of
[a finding on running it this way](../findings/20261215_freehand_cannot_use_its_responses_provider_against_ovh_ai_endpoints.md).

## The benchmark claim, and where it stops

Five benchmarks across three model families, eleven settings: the README reports the highest
score and the lowest cost in every one, at a mean of 63.2%, $3.41 a task and 31.7 minutes. Its
summary against the first-party harnesses is 5.1 points more at 45% lower cost, and it also beat
[opencode](opencode.md), Pi, DeepSeek Harness and the bash-only mini-swe-agent. Those figures are
the authors' own, and the paper carries the ablations[^freehand-paper].

The claim does not extend downwards, and the README says so. On Terminal-Bench 4 a lower-tier
model inside its first-party harness scores higher than the same model inside Freehand: Codex
34.9% against 29.2% with GPT-6 Sol, Claude Code 41.6% against 34.9% with Claude Sonnet 5.5, and
DeepSeek Harness 28.9% against 23.8% with DeepSeek V4.1 Flash. That reversal is the project's own
argument turned around: a model that cannot make these decisions well needs the presets.

## No sandbox

There is no sandbox and no approval prompt. A command runs as the user, with their files,
network, credentials and environment variables, which makes a container or VM the boundary for
code the user does not trust.

`AGENTS.md` and project skills load only from folders marked as trusted, on the grounds that
repository content is untrusted input. Freehand sends no telemetry and talks only to the model
service and the MCP servers it is configured with, except that the web and desktop interfaces
fetch site favicons from Google's favicon service.

## What to know before adopting it

The package is thirteen days old at the time of writing, with 0.1.0 published on 2 December, and
the README calls it alpha. It has 12.1k stars and 964 forks already, which is a following, not a
track record.

It also carries no plugin layer. The agents and skills that [opencode](opencode.md) gets from
oh-my-openagent are not there to load; what it reads is `AGENTS.md` and project skills. Whether
the benchmark advantage survives the loss of that furniture is a question this page cannot
answer, and it is the question an evaluation would have to settle.
