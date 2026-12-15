---
type: Finding
title: Freehand cannot use its Responses provider against OVH AI Endpoints
description: The default provider sends two fields the OVH endpoint rejects, so every turn fails
  until the session is switched to the Chat Completions provider, which accepts the same calls.
tags:
- finding
- freehand
- ovh
- ai-agents
- llm-endpoints
- openai-api
status: stable
stale_after: '2027-06-15'
generated:
  by: opencode/deepseek-v4.1-flash-1017
  at: '2026-12-15T13:37:52Z'
---
[Freehand](../tools/freehand.md) defaults to `openai-responses`, and OVH AI Endpoints serves a
Responses surface that looks compatible until a real Freehand request arrives. Two fields
Freehand always sends are refused, and neither can be removed from the config.

| Request | Result |
| --- | --- |
| `POST /v1/responses` with `store: false` | 200 |
| the same, adding `include: ["reasoning.encrypted_content"]` | 400, `unknown variant` |
| a tool without `strict` | 422, `missing field strict` |
| `POST /v1/chat/completions` with tools, streaming and `reasoning_effort` | 200, `tool_calls` and usage returned |

Freehand hardcodes both refusals on every Responses call. `include` is written in
`Responses.body` with no config key behind it, and `store: false` is mandatory at OVH, so there
is no setting that makes this provider work. `request_extra` cannot help: it is a Chat
Completions-only field.

## The fix

Point Freehand at Chat Completions instead. Everything OVH advertises works there, including
streaming, `stream_options`, `reasoning_effort` and the `bash` tool round trip:

```json
{
  "provider": "openai-chat",
  "api_base": "https://oai.endpoints.kepler.ai.cloud.ovh.net/v1",
  "api_key_env": "OVH_AI_ENDPOINTS_KEY",
  "model": "Qwen3.5-397B-A17B",
  "reasoning_effort": "high",
  "context_window": 262144
}
```

`api_key_env` is not optional against OVH. Freehand sends `OPENAI_API_KEY` only to OpenAI's own
address, on purpose, so a key under any other name has to be named in the config, saved once
with `freehand login --key-env OVH_AI_ENDPOINTS_KEY`.

## Two things the meter needs

The OVH model names are not in Freehand's built-in price table, and `pricing_per_token` in
`config.json` is silently dropped, because it is not in the bundle's `USER_SETTINGS` tuple. The
meter falls back to `models.json`, and `freehand models --sync` fills that from models.dev,
which has an OVH entry only for the lowercase slug. A sync therefore writes the 397B model's
price under `qwen3.5-397b-a17b` and leaves `Qwen3.5-397B-A17B`, the name OVH's catalogue uses,
with the price of a different provider's listing. `context_window` survives in `config.json` and
reaches the status line; the price shows `$0.00` until `models.json` is corrected by hand.

## DeepSeek is a separate trap

`DeepSeek-V4.1-Flash-1017` is the largest model OVH serves, at a 1M-token window, and it fails
on this path for a different reason. Freehand's effort shim matches a `deepseek-v4` slug and
adds `"thinking": {"type": "enabled"}`, which OVH answers with
`feature 'extra arguments: {"thinking": ...}' is not currently supported`. Effort `none` sends
the disabled variant and fails the same way, so no effort setting works. With no effort field at
all the model answers and calls tools. `Qwen3.5-397B-A17B` takes plain `reasoning_effort` and is
the model to use until that shim learns to send nothing for this host.

## How to tell

`freehand check` proves the whole path in one command: it lists the models, runs a two-call
agent loop, exercises streaming and the `bash` tool, and does not touch a real project. Run it
before blaming a config, and read the refusal body it prints rather than the config file.
