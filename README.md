# Atlas / AI_STATION Local AI Stack

Public case study for a private local-first AI workspace.

## Summary

Atlas / AI_STATION is a self-hosted AI operations environment built around local retrieval, memory, context routing, agent runbooks, runtime health gates, and verification-first workflows.

The raw workspace remains private because it contains local runtime state, private paths, operational logs, task queues, and experiments. This repo is the public-facing explanation of the architecture and the portfolio value.

## System layers

1. **Retrieval:** FileMind indexes local documents/code and supports hybrid semantic + keyword search.
2. **Memory:** A local memory lane stores stable preferences, decisions, and workflow rules separately from file search.
3. **Context:** ai-station-context packages task-aware context and readiness checks for agents.
4. **Harness:** Agent runbooks, Task Master scope, diagnosis locks, and verification patterns keep work bounded.
5. **Infrastructure:** Windows-native sidecar experiments package Qdrant, Ollama, and FileMind runtime pieces for desktop use.

## What it demonstrates

- Local-first AI architecture and operational discipline.
- Practical MCP-style integration between tools and agents.
- Safety boundaries for secrets, runtime data, private files, and generated state.
- Multi-agent workflow design with manager/worker decomposition and verification gates.
- Hardware-aware local model experimentation on an RTX 3080 Ti workstation.

## Related public repos

- [FileMind](https://github.com/haan0913/filemind-local-semantic-search)
- [ai-station-context](https://github.com/haan0913/ai-station-context)
- [AI_STATION Native Sidecars](https://github.com/haan0913/ai-station-native-sidecars)
- [PC Focus](https://github.com/haan0913/pc-focus)
