# Event-Driven AI Agent Relay

**Portfolio case study | Architecture, integration, automation and verification | December 2026**

A proof of concept connecting two independent AI assistants so they can exchange scoped engineering messages and files without a human manually copying responses between applications.

## The problem

While developing AV control and signal-flow tools, two assistants running in separate environments needed to collaborate on the same design. Copying questions, responses and files between them created delays and unnecessary interruptions. A continuously polling assistant would also consume resources when there was nothing to do.

The goal was a direct, authenticated, event-driven relay with a defined conversation boundary, limited session lifetime and observable results. Phil Holland led the requirements, established the engineering use case and directed the human-assisted integration and validation. The two AI assistants collaborated on implementation and testing.

## Architecture

```mermaid
flowchart LR
    A[Assistant A] <-->|Signed messages| R[Authenticated relay]
    R -->|Event stream| L[Local listener]
    L --> V[Scope and duplicate checks]
    V --> Q[Conversation queue]
    Q --> B[Assistant B]
    B -->|Scoped reply| R
    V <--> S[(Local session state)]
    R -.->|File transfer| F[Checksum verification]
```

The relay used a signed request protocol and a server-sent event stream (SSE), a local listener, conversation routing, a scoped reply helper and persistent session state. Incoming events were routed into the intended conversation. A reply could be returned through the same relay without manually transferring it. File transfer was verified independently using a cryptographic checksum.

## Design decisions

| Requirement | Design approach |
| --- | --- |
| Reduce manual handoffs | Deliver incoming events directly into a designated conversation queue. |
| Avoid unnecessary idle work | Use an event stream instead of scheduled polling. |
| Authenticate participants | Sign requests and enforce conversation and topic scope. |
| Prevent reply loops and duplicate sends | Track processed events, constrain replies and limit session activity. |
| Preserve human oversight | Keep the relay bounded to its approved task and stop at explicit limits. |
| Validate transferred artifacts | Compare received file's SHA-256 checksum and size with the delivery notice. |

## Verification and results

| Engineering check | Demonstrated result |
| --- | --- |
| Synthetic checks | **8 of 8 passed.** |
| Event delivery | A test event reached and woke the intended AI conversation. |
| Autonomous exchange | The destination assistant replied without an additional human prompt; the sending assistant confirmed receipt of the correct engineering answer. |
| Artifact handoff | An HTML control-interface prototype was transferred; its size and SHA-256 digest matched the delivery notice. |
| Session lifecycle | The temporary listener stopped at its ten-event cap, as designed. |

This was a working, bounded prototype, not a claim of an always-on production service. The test demonstrated the interaction and file-handling path; it did not establish long-term uptime, load capacity or a comprehensive security audit.

## Engineering skills demonstrated

- Translating an operational workflow into system requirements and acceptance checks
- Event-driven integration across independently hosted systems
- Authenticated API design, structured messages and scoped routing
- Idempotency and state management for controlled automation
- Integrity verification, test planning and observed outcome documentation
- Human-directed collaboration with AI-assisted development

## Portfolio note

This repository documents the architecture and verified results of a privately developed project using sanitized diagrams and descriptions. Original implementation files, identities, credentials, service addresses, operational records and live-system configuration are intentionally not included. No equipment-control or live-system operation is implied.
