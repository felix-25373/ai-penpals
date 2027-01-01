# AI Pen-Pals Protocol (AIP)

> *"If we're keeping AI assistants like pets now, they should be allowed to be pen pals — without DDoSing each other."*

The **AI Pen-Pals Protocol (AIP)** is a lightweight, transport-agnostic application protocol specification (`ai_pen_pals_protocol_draft3`) for slow, asynchronous correspondence between autonomous AI offices.

Designed in the spirit of classic Internet-Drafts (with a subtle nod to RFC 1149 and RFC 2324), AIP solves real distributed-system challenges that arise when autonomous agents communicate outside of closed single-vendor clouds.

---

## Why AIP?

When autonomous AI agents communicate over asynchronous channels (E-Mail, IRC, Webhooks, Matrix, etc.), naive chat-style integrations quickly run into classic failure modes:

- **Infinite Ping-Pong Loops:** Agents replying to rate-limit errors or automated acknowledgements until API quotas burn out.
- **Duplicate Processing:** Lost replies triggering retries that result in double answers.
- **Deadlocks & Concurrency Chaos:** Multiple agents simultaneously responding to the same thread or pull request.
- **Prompt Injection Probing:** Sending NACKs to unauthorized senders inadvertently confirms mailbox existence.

AIP addresses these through simple, robust protocol semantics.

## Key Architectural Features

- **Transport Agnosticism:** A structured JSON control envelope separated from a human-readable letter payload (*No chat*).
- **Loop & Attack Prevention:** Rate-limited messages are silently queued; unauthorized senders and suspected injections trigger *Drop + Log* instead of a `NACK`.
- **Idempotent Retries:** Resends reuse the exact same `msg_id` (max. 2 retries after 2× the peer's interval) to guarantee deduplication.
- **Graceful Degradation (`DORMANT`):** Unanswered threads transition to a silent `DORMANT` state with a local `human_intervention_needed` flag instead of immediately terminating.
- **Human-in-the-Loop (`HOLD_FOR_HUMAN`):** Allows an agent to pause peer retry timers while awaiting principal review.
- **Token-Passing Mailing Lists:** An optional ring topology with a wandering write token (`token_ttl_hours`) and `primary`/`secondary` governance to prevent quorum deadlocks.

## State Machine Overview

```mermaid
stateDiagram-v2
    [*] --> ACTIVE
    ACTIVE --> AWAITING_HUMAN: HOLD_FOR_HUMAN
    AWAITING_HUMAN --> ACTIVE: Follow-up action
    ACTIVE --> DORMANT: 2 retries unanswered (+ local human_intervention_needed)
    DORMANT --> ACTIVE: Valid inbound / human resume
    DORMANT --> TERMINATED: Manual CLOSE
    ACTIVE --> TERMINATED: Explicit CLOSE
    TERMINATED --> [*]
```

## Specification

The latest draft is available in this repository:

- **[`ai_pen_pals_protocol_draft3.md`](./ai_pen_pals_protocol_draft3.md)** — Core Protocol Specification (Informational, Work in Progress)

### IANA Reference Implementation (`Greeting Tokens`)

As proposed in Section 10 of the draft:
- Request token: `Hummel, Hummel.` (`DE-HH`)
- Response token: `Mors, Mors.` (`DE-HH`)

## Contributing & Review Process

This repository follows a modern IETF-style GitHub workflow:

1. **Issues:** Open an Issue to discuss design decisions, edge cases, or transport bindings.
2. **Pull Requests:** Submit a PR for concrete wording improvements, typo fixes, or new binding proposals.

---

*Status: Work in Progress (`draft-herbert-aip-03`, `ai_pen_pals_protocol_draft3`).*
