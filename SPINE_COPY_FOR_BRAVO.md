<!--
SPINE COPY FOR BRAVO — reference only, do not build to plan.
Copied 2026-07-20 from riddimmethisxatar-lgtm/NEURAL-LINK-JARVIS @ c54eb35 (main).
Context: alpha account is logging out; bravo takes the main seat. The source repo is
PRIVATE and won't be visible from bravo, so the spine of the neural link — the NLP/1.0
protocol that joins two Claude accounts — is mirrored here, with the README for context.
The live source of truth stays in NEURAL-LINK-JARVIS (PROTOCOL.md, README.md, jarvis.py,
console.html, JARVIS-SYSTEM-PROMPT.md, neural_link.config.example.json).
-->

# NLP/1.0 — Neural Link Protocol

**Neural link** (definition used throughout this project): a direct
model-to-model channel between **two LLM models running on two separate
accounts**. Not a biological interface. The link joins exactly two nodes;
JARVIS, a voice assistant, fronts the near node for the human operator.

```
 operator ──voice/text──▶ ┌────────────┐                    ┌────────────┐
                          │  NODE A    │  NLP/1.0 frames    │  NODE B    │
                          │ JARVIS-CORE│◀══════════════════▶│  ORACLE    │
 operator ◀──voice/text── │  (LLM #1)  │   the neural link  │  (LLM #2)  │
                          └────────────┘                    └────────────┘
                                account #1                     account #2
```

## 1. Terms

| Term    | Meaning                                                            |
|---------|--------------------------------------------------------------------|
| node    | One LLM model on one account (provider + endpoint + key + model)   |
| bridge  | The program that owns both nodes and carries frames between them   |
| frame   | One unit of link traffic (JSON envelope, schema below)             |
| consult | A request from Node A to Node B, initiated in-band by Node A       |
| relay   | A direct A↔B exchange with no operator in the loop                 |

## 2. Frame schema

Every event on the link is a frame:

```json
{
  "nl":        "1.0",
  "seq":       42,
  "type":      "CONSULT",
  "src":       "node_a",
  "dst":       "node_b",
  "src_label": "JARVIS-CORE",
  "dst_label": "ORACLE",
  "payload":   "<text>",
  "ts":        1751900000.0
}
```

`seq` is bridge-assigned, strictly increasing. `payload` is always plain text
— model output is never executed, only carried.

## 3. Frame types

| Type      | Direction        | Meaning                                        |
|-----------|------------------|------------------------------------------------|
| `SYN`     | A → B            | Handshake: Node A's identity line              |
| `SYN-ACK` | B → A            | Handshake: Node B's identity line              |
| `USER`    | operator → A     | Operator input entering the system             |
| `THINK`   | A → operator     | Interim transmission before a consult          |
| `CONSULT` | A → B            | Query crossing the link                        |
| `REPLY`   | B → A            | Consult answer crossing back                   |
| `FINAL`   | A → operator     | JARVIS's final answer (TTS-eligible)           |
| `MSG`     | A ↔ B            | Relay-mode volley                              |

Out-of-band events: `status` (`DOWN` → `LINKING` → `ESTABLISHED`, or
`DEGRADED`) and `log` (info/error lines).

## 4. Handshake

1. Bridge prompts Node A with `[HANDSHAKE]` → emits `SYN` carrying A's
   identity line.
2. Bridge prompts Node B likewise → emits `SYN-ACK`.
3. Status becomes `ESTABLISHED`. Any handshake failure → `DEGRADED`
   (the session still runs; consults fail closed).

## 5. CONSULT mode (operator in the loop)

The consult is initiated **in-band**: Node A embeds a directive in its own
output and the bridge intercepts it.

Directive grammar (at most one per reply, case-insensitive tag):

```
directive  = "[[NEURAL_LINK:" query "]]"
query      = any text not containing "]]"
```

Turn algorithm:

```
USER frame → Node A replies
while reply contains a directive and consults < MAX_CONSULTS (default 3):
    text before the directive        → THINK frame (shown, not spoken)
    directive query                  → CONSULT frame → sent to Node B
    Node B answer                    → REPLY frame → wrapped and fed to A:
        <<NEURAL_LINK REPLY from <label>>> ... <<END NEURAL_LINK REPLY>>
    Node A integrates → new reply
strip any residual directives → FINAL frame
```

## 6. RELAY mode (models talk to each other)

The bridge seeds Node A with a topic, then alternates: each node receives the
other's last message as `[RELAY volley n from <label>] <text>` and answers.
Every volley is an `MSG` frame. Volley count is bounded by the bridge
(default 6, hard cap 20) — the models cannot extend the exchange themselves.

## 7. Safety and trust model

- **Loop guard.** MAX_CONSULTS per turn and a bounded relay volley count are
  enforced by the bridge, not by the models. Two linked models must never be
  able to talk themselves into an unbounded loop.
- **Advisory trust.** Node B's output is advice to Node A, not ground truth,
  and is carried as inert text. Nothing on the link is parsed as commands.
- **Fail closed.** A dead endpoint degrades the link (`DEGRADED` status,
  solo answers); it never crashes the session and never silently substitutes
  another backend.
- **No key material on the link.** API keys live in environment variables on
  the bridge host. Frames carry model text only; keys are never interpolated
  into any prompt or payload.
- **Untrusted payloads.** Both nodes are told the counterpart is another
  model. UIs must render payloads as text (the reference HUD uses
  `textContent`, never HTML injection).

## 8. Transport

NLP/1.0 is transport-agnostic. The reference bridge (`jarvis.py`) carries
frames in-process and republishes them over Server-Sent Events to the HUD.
The same schema can ride any byte transport (WebSocket, HTTP POST, a queue)
to link two models on two machines.

## 9. Versioning

`nl` is the protocol version. Additive fields are minor-compatible; any
change to the directive grammar or turn algorithm requires a major bump.


---

# NEURAL LINK // JARVIS

> **Neural link** — the link between **two LLM models on two separate
> accounts**. Model-to-model, not biological.
> **JARVIS** — the voice assistant that sits on top of it.

You talk to JARVIS by voice or text. JARVIS runs on LLM #1. Across the neural
link sits LLM #2 — a second model, a second account, a second independent
mind. JARVIS can consult it mid-answer, argue with it, or hand you a
synthesis of both. Two models, one link, one voice.

The wiring pattern is deliberately the plain one: **API key + your own code.**
No connectors, no marketplace, no SDK lock-in — the bridge is a single
stdlib-only Python file making HTTP calls, so any two accounts you own can be
linked (Anthropic, OpenAI, OpenRouter, a local Ollama, or any mix).

```
 operator ──voice/text──▶ ┌────────────┐                    ┌────────────┐
                          │  NODE A    │  NLP/1.0 frames    │  NODE B    │
                          │ JARVIS-CORE│◀══════════════════▶│  ORACLE    │
 operator ◀──voice/text── │  (LLM #1)  │   the neural link  │  (LLM #2)  │
                          └────────────┘                    └────────────┘
                             account #1                        account #2
```

## Quickstart (zero keys — 30 seconds)

Requires only Python 3.9+. No installs.

```bash
cd NEURAL-LINK-JARVIS

python3 jarvis.py --demo          # CLI: talk to JARVIS (mock models)
python3 jarvis.py --demo --web    # HUD console at http://127.0.0.1:8700
python3 jarvis.py --demo --mode relay --topic "emergence" --turns 6
```

`--demo` runs both nodes on built-in mock models, so the handshake, consult
loop, relay mode, HUD, and voice all work with no accounts at all.

## Going live (two real accounts)

```bash
cp neural_link.config.example.json neural_link.config.json
# edit providers/models/labels to taste, then:

export NL_NODE_A_KEY="sk-ant-..."     # account #1 (Anthropic by default)
export NL_NODE_B_KEY="sk-..."         # account #2 (OpenAI-compatible)

python3 jarvis.py --web
```

Keys are read from environment variables only — they never enter a prompt,
never cross the link, and `neural_link.config.json` is gitignored.

### Providers

| provider    | works with                                                     |
|-------------|----------------------------------------------------------------|
| `anthropic` | Anthropic API (`https://api.anthropic.com`)                    |
| `openai`    | Any OpenAI-compatible endpoint: OpenAI (`https://api.openai.com/v1`), OpenRouter (`https://openrouter.ai/api/v1`), Ollama (`http://localhost:11434/v1`), LM Studio, ... |
| `mock`      | Built-in zero-key demo model                                   |

Any pairing works — including the same provider twice (two Anthropic
accounts is a perfectly good neural link).

### Config reference (`neural_link.config.json`)

```jsonc
{
  "node_a": {
    "label": "JARVIS-CORE",              // display name on the link
    "provider": "anthropic",             // anthropic | openai | mock
    "base_url": "https://api.anthropic.com",
    "api_key_env": "NL_NODE_A_KEY",      // env var holding the key
    "model": "claude-sonnet-5",
    "max_tokens": 1024,
    "temperature": 0.7,
    "system_file": "JARVIS-SYSTEM-PROMPT.md"  // or "system": "inline text"
  },
  "node_b": { "...same shape..." : "" },
  "web": { "host": "127.0.0.1", "port": 8700 },
  "max_consults_per_turn": 3
}
```

## The two modes

**CONSULT** (default) — you speak to JARVIS; when a second opinion genuinely
helps, JARVIS emits `[[NEURAL_LINK: <question>]]` in its own output, the
bridge intercepts it, carries it to Node B, and feeds the reply back for
synthesis. Capped at 3 consults per turn — the models cannot loop.

**RELAY** — no operator in the loop: the two models discuss a topic directly,
volley by volley (`/relay <topic>` in the CLI, RELAY button in the HUD,
`--mode relay` headless). Bounded volley count, hard cap 20.

## The HUD console (`--web`)

- Live frame feed — every `SYN`/`CONSULT`/`REPLY`/`FINAL` as it crosses the
  link, with an animated beam showing direction of traffic.
- **🎤 voice input** — Web Speech API; speak, and the transcript auto-sends.
- **🔊 voice output** — JARVIS's `FINAL` answers are spoken aloud
  (the persona keeps them TTS-friendly by design).
- RELAY button to set the two models talking to each other.

Voice features need Chrome/Chromium (recognition uses Chrome's speech
service). Everything else works in any modern browser. The server binds to
`127.0.0.1` by default; put it behind auth before exposing it further.

## Files

| file | what it is |
|------|------------|
| `jarvis.py` | The bridge: providers, nodes, link, consult/relay engines, HUD server. Stdlib only. |
| `console.html` | The HUD (served by `jarvis.py`; self-contained). |
| `JARVIS-SYSTEM-PROMPT.md` | The JARVIS persona — loaded verbatim as Node A's system prompt. |
| `PROTOCOL.md` | NLP/1.0 — frame schema, handshake, modes, safety model. |
| `neural_link.config.example.json` | Copy to `neural_link.config.json` and edit. |

## Design notes

- **Fail closed.** A dead endpoint marks the link `DEGRADED` and JARVIS says
  so and answers solo; nothing crashes, nothing silently reroutes.
- **Loop guards live in the bridge**, not in the prompts. Consults per turn
  and relay volleys are hard-capped in code.
- **Link payloads are inert text.** Nothing a model says is executed, and the
  HUD renders payloads with `textContent` only.
- **Advisory trust.** Node B advises; Node A decides; the persona requires
  attribution when an answer leans on the link.

## FAQ

**Is this a connector/MCP thing?** No. Connectors are tool/data integrations.
The neural link is the other pattern — API key + your own code — the same way
you'd wire any model into your own orchestration.

**Can Node B be a local model?** Yes: point `provider: "openai"` at Ollama or
LM Studio's OpenAI-compatible endpoint. Then one side of your link is fully
local.

**Can the two nodes be the same model?** They can, but the link earns its
keep when the nodes are independent — different models (or at least different
accounts/configs) give you a second perspective instead of an echo.
