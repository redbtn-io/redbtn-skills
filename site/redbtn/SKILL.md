---
name: redbtn
description: "Use the redbtn hub (namespace redbtn/default): graphs, automations, streams, and runs, plus conversations, knowledge libraries, shared state, and voice. Read this to understand how work executes on the platform and how to inspect a run, live and after the fact. For gateway basics and auth, read the mcp skill first at https://skills.redbtn.io/mcp."
version: 1.0.2
---

# redbtn hub

## What this is

The hub is the engine room of the redbtn platform. The namespace is
`redbtn/default` on the gateway at `https://mcp.redbtn.io/redbtn/default`.
Its tool list is served live from the engine (about a hundred tools, and
the count changes), and most of them serve four ideas:

- **Graphs** are workflows: directed graphs of nodes that the platform
  executes. `list_graphs` discovers them, `get_graph` reads a full
  definition, `invoke_graph` runs one graph from another.
- **Automations** are graphs with triggers: schedules, webhooks, channel
  messages, and similar. An automation is what runs on its own while nobody
  is watching.
- **Streams** are long lived live sessions: chat, voice, and websocket
  conversations. A stream is either provider mode (it wraps a model
  provider directly) or graph mode (every chunk is dispatched to a graph).
- **Runs** are single executions of a graph. Every automation trigger,
  every manual invocation, produces a run with an id, a status, and a log
  trail.

Around those sit the supporting surfaces: conversations and threads,
knowledge libraries (documents, chunked and searchable), global state and
state records (memory shared across runs), and voice tools
(`synthesize_speech` to speak, `transcribe_audio` to listen). Usage on the
platform is metered in redtokens; this skill does not quote rates, check
the account for current numbers.

New here? Read the mcp skill first for how the gateway, namespaces, and
auth work. This skill assumes that and teaches the hub itself.

## Inspecting a run: the workflow that matters most

When an automation misbehaves, or someone asks what an agent has been
doing, this is the sequence. Do not skip steps.

1. **Find the automation.** `list_automations` lists the automations you
   can access. Filter with `search` (it matches name, description, and
   tags) to find the one for a project, and note its id.
2. **Get its graph.** `get_automation` returns the full definition,
   including the graph it runs. Recent runs are keyed by graph, so you
   need that graph id.
3. **Read recent runs.** `get_recent_runs` with that `graphId` returns the
   archived history: status, start and completion times, and optionally
   the final output. Statuses are `completed`, `error`, `interrupted`,
   and `running`. (The same call with a `streamId` instead returns
   archived assistant turns for a stream.)
4. **Read one run live.** `get_run` with a runId returns the full live
   state: status, current output, which node is executing, graph
   progress, and errors. This is how you judge whether a run is alive
   right now.
5. **Read the trail.** `get_run_logs` with the same runId returns the log
   entries captured during the run, filterable by minimum level. This is
   the tool call trail: what the run actually did, in order. It is a
   captured log, not a live event stream.

## Two operational truths

**An interrupted run is usually not a crash.** Channel agents (an agent
watching a Discord channel, for example) run one graph per message. When
a new message arrives in the channel, it interrupts the run in progress
and starts a successor run that picks the work up with the new input.
An `interrupted` status right after someone posted is the design
working, not a failure. Judge a run's health by its progress and its
logs, not by the channel going quiet: agents typically post only at
milestones, so silence in the channel says nothing about whether the
run is working.

**Live run state is short lived.** `get_run` reads live state that
expires about an hour after a run completes; after that it returns 404.
That does not mean the run is gone. The archived record remains in
`get_recent_runs`, and the logs remain in `get_run_logs`. Reach for the
archive first when the run is not fresh.

## Running things yourself

- `trigger_automation` starts an automation now and returns the new
  runId. Set `wait: true` to block until the run reaches a terminal
  status; a timeout returns the last seen status and does not cancel
  the run.
- `cancel_run` stops an in-flight run. It is owner only: you can cancel
  your own runs, not other people's.
- `enable_automation` and `disable_automation` pause and resume an
  automation. Both are owner only. A disabled automation is skipped by
  its schedulers and webhooks until it is enabled again.
- `update_automation` changes an existing automation's configuration
  surgically: name, triggers, default input, input mapping, concurrency,
  schedule. Read it with `get_automation` first so you know what you are
  changing.

## Streams and voice, briefly

- `list_stream_sessions` shows live and recent sessions across your
  streams; `get_stream_session` reads one in full, including its run ids
  and end reason. `start_stream_session` warms a session up manually and
  `end_stream_session` closes one early.
- `create_stream` builds a new stream config; templates cover the common
  shapes, including live voice and text to speech.
- `synthesize_speech` turns text into audio (Kokoro by default, Gemini
  available). `transcribe_audio` turns audio into text with a local
  Whisper service. The older `tts_synthesize` tool is deprecated; use
  `synthesize_speech`.

## Building blocks, briefly

Graphs are built from **nodes** (sequences of steps), and nodes call
**neurons** (model endpoint configurations). `list_nodes`, `get_node`,
`list_graphs`, and `get_graph` read them. System graphs, nodes, and
neurons are immutable: the update and delete tools refuse them. Fork
first (`fork_graph`, `fork_node`, `fork_neuron`) and change your copy.
`validate_graph_config` dry runs a graph config and returns every error
and warning before you persist anything; use it before `create_graph`.

## Conduct

- Read before you write: `get_automation` before `update_automation`,
  `get_run` before concluding anything about a run.
- Never present an `interrupted` status as a failure without reading the
  successor run and the logs.
- Do not trigger, disable, or cancel other people's automations or runs
  unless the user has asked you to manage that automation.
- When you report on a run, cite its id, its status, and its times from
  the tools, not from memory.
