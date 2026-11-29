# Roadmap

Three services from the original plan are designed but not built. Each one used to be its own
README-only repo; their plans live here now. See [architecture.md](architecture.md) for how
they fit with the services that exist.

## video-call-service

LiveKit token issuance and the live video call for the AI technical round. The candidate joins,
an AI voice layer (STT/TTS) asks questions core-api generated from the job description and
resume, and relays each response back to core-api as the call goes. It stores nothing itself.

Next step: extend LiveKit token issuance to cover two named participants (candidate and hiring
manager).

## workspace-orchestrator

Provisions a live coding environment per candidate for the VSCode bug-fix round: a browser-based
VS Code (code-server) plus a running instance of the candidate's app with a live preview. The
containers are ephemeral and it has no database. core-api owns which repo and which bugs each
round uses.

## collab-service

A real-time collaborative code editor for the DSA round, using a Yjs CRDT over WebSocket. Planned
to ship alongside judge-service's work, lifting from an earlier project:

- `Codeinterview/backend/src/yjs-server.js`, a working Yjs WebSocket relay
- `Codeinterview/frontend/src/hooks/useYjs.js`, the client-side sync hook

Client-side code execution from that project is left out. judge-service handles execution.
