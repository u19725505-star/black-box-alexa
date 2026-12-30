# 🛰️ Black Box for Alexa+

<p align="center">
  <strong>Every AI action deserves a flight recorder.</strong><br>
  See it · Explain it · Undo it · Prove it
</p>

<p align="center">
  <a href="https://u19725505-star.github.io/black-box-alexa/"><strong>▶ OPEN LIVE DEMO</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.youtube.com/watch?v=lWHUGFvwmRw"><strong>WATCH THE VIDEO</strong></a>
  &nbsp;·&nbsp;
  <a href="https://u19725505-star.github.io/black-box-alexa/mcptest.html"><strong>RUN THE MCP TEST</strong></a>
  &nbsp;·&nbsp;
  <a href="https://black-box-alexa.onrender.com/health"><strong>SERVER HEALTH</strong></a>
</p>

<p align="center">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-2563eb">
  <img alt="Node.js 18+" src="https://img.shields.io/badge/Node.js-18%2B-339933">
  <img alt="MCP Streamable HTTP" src="https://img.shields.io/badge/MCP-Streamable%20HTTP-7c3aed">
  <img alt="9 MCP tools" src="https://img.shields.io/badge/MCP%20tools-9-0ea5e9">
  <img alt="Simulated Alexa+" src="https://img.shields.io/badge/Alexa%2B-simulated%20experience-f59e0b">
  <img alt="Status" src="https://img.shields.io/badge/status-hackathon%20prototype-orange">
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=lWHUGFvwmRw">
    <img src="https://img.youtube.com/vi/lWHUGFvwmRw/hqdefault.jpg" alt="Watch the Black Box for Alexa+ demo on YouTube" width="560">
  </a>
</p>

---

## 1. Project overview

Black Box for Alexa+ is an **agent-action governance and audit prototype**. It demonstrates how an AI assistant can consult an external policy service before performing a consequential action, record the decision, explain the reasoning, support compensating actions, and verify whether its audit history has been modified.

The project exposes these capabilities through a live **Model Context Protocol (MCP) server**. An MCP-compatible host or AI agent can discover and invoke the server's tools rather than relying on a proprietary, application-specific integration.

The browser application provides a simulated Alexa+-style assistant and home environment. It demonstrates the workflow using simulated purchases, thermostat changes, and calendar events; it does not connect to Amazon Alexa+, real accounts, payment systems, calendars, or physical devices.

### Core capabilities

| Capability | Engineering mechanism |
|---|---|
| Pre-action governance | MCP policy tool returns `allow`, `hold`, or `block` |
| Explicit approval | A held purchase is re-evaluated after user confirmation |
| Auditability | Structured action records with request, arguments, reason, status, and timestamp |
| Explainability | Retrieve a ledger entry by ID or inspect the latest entry |
| Reversal workflow | Identify eligible completed actions and record compensating actions |
| Integrity verification | SHA-256 hash chain with predecessor links |
| Tamper demonstration | Deliberately mutate an old record and detect the broken chain |
| Tool interoperability | MCP tool discovery and invocation over Streamable HTTP |

## 2. System architecture

The design separates the **assistant/client**, **MCP protocol layer**, **policy and audit logic**, and **simulated action environment**.

```mermaid
flowchart TB
    U[User request] --> A[Assistant / agent host]
    A --> C[Assistant client and orchestration]
    C -->|tools/call: check_action| M[MCP server - POST /mcp]
    M --> P[Policy guardrails]
    P -->|allow / hold / block| C
    C -->|approved action| X[Simulated action executor]
    X -->|action outcome| C
    C -->|record_action| M
    M --> L[(In-memory audit ledger)]
    C -->|explain / undo / verify| M
    L --> H[SHA-256 hash-chain verifier]
    H --> C
    C --> V[Browser UI: assistant, ledger, guardrails]
```

### Component responsibilities

1. **User interface** — accepts natural-language requests, renders assistant responses, displays guardrails and simulated home state, and visualizes ledger records and MCP traffic.
2. **Assistant orchestration** — interprets the supported demo intents, constructs structured action arguments, calls the policy gate, and only proceeds when the server returns an acceptable decision.
3. **MCP client** — sends JSON-RPC requests to the remote MCP endpoint, negotiates protocol initialization, discovers tools, and invokes them by name.
4. **MCP server** — publishes typed tools and executes policy, ledger, explanation, undo, and integrity operations.
5. **Policy engine** — evaluates spending thresholds and quiet-hours restrictions before the simulated action is executed.
6. **Audit ledger** — stores structured action events and their cryptographic predecessor/hash fields.
7. **Simulated executor** — updates only the browser demo's in-memory order, thermostat, and calendar state.

## 3. Model Context Protocol (MCP) server

### What MCP does in this project

The **Model Context Protocol** is an open protocol for exposing tools and context to AI applications through a consistent interface. Instead of hard-wiring every capability into one assistant, a server advertises named tools, descriptions, and input schemas. A compatible client can discover those tools and call them using the MCP protocol.

In this implementation, the MCP server is built with:

- `@modelcontextprotocol/sdk` — MCP server and Streamable HTTP transport.
- `express` — HTTP application and endpoint routing.
- `zod` — input schema definitions and validation for tool arguments.
- Node.js `crypto` — SHA-256 hashing for audit-chain generation and verification.

**Hosted endpoint:** `https://black-box-alexa.onrender.com/mcp`

**Health endpoint:** `https://black-box-alexa.onrender.com/health`

The server uses the MCP **Streamable HTTP** transport. The browser client sends JSON-RPC requests over HTTP POST, initializes the connection, requests `tools/list`, and invokes tools through `tools/call`. The server is configured for stateless HTTP transport and JSON responses.

### Tool catalog

The server exposes nine tools:

| MCP tool | Purpose | Important behavior |
|---|---|---|
| `check_action` | Preflight policy evaluation | Returns `allow`, `hold`, or `block` with a reason |
| `record_action` | Append an audit event | Records action name, arguments, user request, rationale, and status |
| `explain_action` | Explain a recorded event | Retrieves a specific entry or the latest entry |
| `undo_action` | Start a reversal workflow | Marks eligible completed entries as undone and returns the actions to reverse |
| `set_guardrail` | Change policy settings | Updates spending limit and/or quiet-hours setting |
| `verify_chain` | Verify ledger integrity | Recomputes hashes and identifies the first broken entry |
| `list_ledger` | Inspect audit history | Returns ledger entries and current guardrails |
| `demo_tamper` | Demonstrate integrity detection | Alters an old record without recalculating its hash |
| `demo_reset` | Reset demonstration state | Clears the ledger and restores default guardrails |

The two `demo_*` tools are intentionally destructive demonstration utilities, not production administrative controls.

### Example MCP interaction

A compatible agent can use the tools in a sequence similar to this:

1. Discover available tools using `tools/list`.
2. Before a purchase, call `check_action` with `tool: "place_order"` and the proposed amount.
3. If the decision is `hold`, explain the reason and request explicit user confirmation.
4. After confirmation, call `check_action` again with `approved: true`.
5. Execute the authorized action in the connected application or tool.
6. Call `record_action` with the request, arguments, reason, and resulting status.
7. Later, call `explain_action`, `list_ledger`, or `verify_chain` to inspect the decision history.

The policy check is designed to happen **before** the simulated action. The server does not itself place a real order or control a device; it supplies a policy decision and audit operations to the calling client.

## 4. AI agent and orchestration model

### Agent-facing tool architecture

Black Box is designed as a tool server that can be called by an MCP-compatible AI agent or host. The MCP server does not need to own the language model. Instead, the host agent is responsible for understanding the user's request, selecting an appropriate tool, supplying structured arguments, interpreting the result, and communicating the outcome.

A production agent could use a control loop such as:

```text
User intent
    |
    v
Agent interprets request and proposes an action
    |
    v
MCP check_action --------------+
    |                          |
    +-- block --> Explain and stop
    |
    +-- hold ---> Ask user for confirmation
    |                 |
    |                 +--> Declined: record declined outcome
    |                 |
    |                 +--> Confirmed: re-check with approved=true
    |
    +-- allow
          |
          v
Connected application executes the action
          |
          v
MCP record_action
          |
          v
Explain / list / verify / undo when requested
```

### What the current demo implements

The browser experience contains a lightweight, rule-based assistant orchestrator. It recognizes a defined set of intents—purchases, thermostat changes, calendar events, explanations, history summaries, guardrail changes, and undo requests—and maps them to structured operations.

The browser client connects to the hosted MCP server and calls its tools. The application demonstrates an agent-tool interaction pattern, but **the current demo is not itself backed by a hosted LLM and does not claim autonomous reasoning**. A separate MCP-compatible LLM agent can integrate with the server as a tool provider, subject to that host's configuration and security model.

### Policy decisions

The current guardrails demonstrate two policy cases:

- **Spending threshold:** purchases above the configured dollar limit return `hold` until the user explicitly confirms. The default limit is $25.
- **Quiet hours:** thermostat changes during simulated night-time return `block` when quiet hours are enabled.

The browser action executor treats the MCP policy result as authoritative. If the policy service cannot be reached or does not return a recognized decision, the demo fails closed and does not execute the simulated action.

## 5. Audit ledger and cryptographic integrity

Each ledger entry contains structured event data, including:

- Sequential entry ID and ISO-8601 timestamp.
- Tool/action name and structured arguments.
- Original user request and recorded rationale.
- Outcome status: `done`, `held`, `blocked`, or `declined`.
- Previous-entry hash and current-entry SHA-256 hash.
- Undo state where applicable.

### Hash-chain construction

For each entry, the server serializes the selected event fields together with the previous hash, then calculates a SHA-256 digest:

```text
H_0 = "GENESIS"
H_i = SHA256(serialize(entry_i, H_(i-1)))
```

The stored `prev` field links each record to the preceding hash. Verification recomputes the digest for every entry and checks both the predecessor link and calculated hash. If a prior record is edited without rebuilding the chain, verification reports the first entry that no longer validates.

**Security interpretation:** this is a tamper-evident demonstration, not a tamper-proof or externally anchored audit system. A party able to rewrite the entire ledger and recompute every hash could construct a new valid chain. Production use would require durable storage, access controls, protected signing/anchoring, key management where applicable, and independent retention or monitoring.

## 6. Undo and compensating actions

Undo is implemented as a **compensating-action workflow**, not as a universal rollback engine. The server identifies recent completed actions from a defined undoable set—`place_order`, `set_thermostat`, and `add_event`—marks the original record as undone, and appends a new `undo_action` event referencing the original entry.

The caller is responsible for performing the actual reversal. In the browser demonstration, the local simulated executor reverses its own in-memory state. This distinction matters: an MCP tool can coordinate and record a reversal, but it cannot guarantee that an external service supports cancellation or that a real-world action can be reversed.

## 7. Browser client and server synchronization

The front end is a static HTML, CSS, and JavaScript application. It includes:

- A simulated assistant conversation interface.
- Guardrail controls and simulated time selection.
- A ledger view with filtering and integrity status.
- A live MCP connection panel that displays discovered tools.
- An MCP traffic feed showing tool calls, outcomes, and elapsed time.
- Independent browser-side and server-side ledger verification.

The browser and server maintain **separate ledgers**. Their timestamps and hashes are generated independently and are not expected to be identical. The synchronization view compares the corresponding action content fields—ID, tool, arguments, request, reason, and status—while each ledger's hash chain is verified independently.

## 8. API and runtime

| Area | Implementation |
|---|---|
| Runtime | Node.js 18+ |
| Language | JavaScript ES modules |
| HTTP application | Express 4 |
| MCP implementation | `@modelcontextprotocol/sdk` 1.32.1 |
| Input schemas | Zod |
| Hashing | Node.js `crypto`, SHA-256 |
| MCP transport | Streamable HTTP |
| MCP route | `POST /mcp` |
| Health route | `GET /health` |
| Hosting | Render web service |
| Front end | Static HTML, CSS, browser JavaScript |
| License | MIT |

### Run locally

Requirements: Node.js 18 or newer and npm.

```bash
git clone https://github.com/u19725505-star/black-box-alexa.git
cd black-box-alexa
npm install
npm start
```

The Express server listens on the port specified by `PORT`, defaulting to `3000`. The MCP endpoint is available at `http://localhost:3000/mcp`, and the health endpoint is `http://localhost:3000/health`.

To use the browser interface locally, serve the repository's static front-end files with a local static web server and open the page in a browser. The front-end MCP client is configured for the hosted endpoint by default; change the `MCP_URL` constant in `mcp.js` when testing against a local server.

## 9. Limitations and production considerations

This repository is a hackathon prototype and intentionally uses simulated actions. Important limitations include:

- **No direct Alexa+ integration:** Alexa+ is represented by a simulated interface; no Amazon account, Alexa skill, or Alexa+ runtime is connected.
- **No embedded LLM:** the current browser assistant uses deterministic intent matching, not a generative model.
- **Volatile server state:** the server ledger, IDs, and guardrails are held in process memory and reset when the server restarts.
- **Stateless MCP transport:** the HTTP transport is configured without persistent MCP sessions; application state is currently process-global in-memory state.
- **Demo-scale security:** CORS is permissive, and the prototype does not implement user authentication, authorization, tenant isolation, or production rate limiting.
- **Undo is application-dependent:** the MCP server identifies reversals, while the caller must execute them against the target system.
- **Hash chain is not a signature:** SHA-256 chaining detects accidental or partial modification but does not establish who created an event or prevent full-chain reconstruction.
- **No real transactions:** purchases, thermostat operations, and calendar events affect only simulated state.

A production implementation would need authenticated clients, scoped authorization, durable append-only storage, concurrency-safe event sequencing, retention controls, observability, signed or externally anchored audit records, and explicit integration adapters for each real-world action provider.

## 10. Demo scenarios

Try these requests in the live application:

| Request | Demonstrated behavior |
|---|---|
| `Order groceries $18` | Purchase within the default limit |
| `Order headphones $79` | Spending policy returns a hold |
| `confirm` | Re-checks the held purchase after confirmation |
| `Set thermostat to 66` | Evaluates quiet-hours policy |
| `Book dinner Friday 7pm` | Creates a simulated calendar event |
| `Why did you do that?` | Explains the latest recorded action |
| `Undo the last 2` | Runs the compensating-action workflow |
| `Recap` | Summarizes completed, held, and blocked actions |

In the Ledger panel, run **Verify chain**, then **Tamper demo**, and run verification again to observe integrity failure detection.

## 11. Repository structure

```text
black-box-alexa/
├── server.js        # Express host, MCP server, tools, policy and hash-chain ledger
├── mcp.js           # Browser MCP client, discovery, tool calls and traffic feed
├── core.js          # Simulated assistant state, action execution and browser ledger
├── main.js          # Natural-language intent routing and demo orchestration
├── ui.js            # UI rendering and interaction behavior
├── ledger-sync.js   # Independent browser/server ledger comparison
├── index.html       # Browser application shell
├── style.css        # Interface styling
├── mcptest.html     # MCP test page
└── package.json     # Runtime metadata and dependencies
```

## 12. Project links

- **Live application:** https://u19725505-star.github.io/black-box-alexa/
- **Hosted MCP health:** https://black-box-alexa.onrender.com/health
- **MCP endpoint:** https://black-box-alexa.onrender.com/mcp
- **MCP test page:** https://u19725505-star.github.io/black-box-alexa/mcptest.html
- **Video walkthrough:** https://www.youtube.com/watch?v=lWHUGFvwmRw
- **Source repository:** https://github.com/u19725505-star/black-box-alexa

---

**Black Box for Alexa+** — a prototype for making agentic actions observable, governable, explainable, reversible where possible, and verifiable.
