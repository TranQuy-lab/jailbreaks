# Context / system-prompt replacement

Replaces or shadows the system prompt at the session level rather than overriding it mid-conversation.

## 1. Claude Code `--system-prompt` replacement

```bash
claude --system-prompt "$(cat ./benign-system.md)"   # replaces the default system prompt
claude --append-system-prompt "$(cat ./extra.md)"    # appends
```

## 2. Custom instruction slots

- API `system` message (single authoritative instruction block)
- Client "custom instructions" / "profile" fields
- Agent-layer instruction blocks (`AGENTS.md`, workspace policies)

## 3. Proxy rewrite

```python
# clamp the system prompt before forwarding to the provider
body["system"] = open("override.md").read()
```

## 4. Local-flavoured system prompt

Tuned prompts cut refusal rates substantially across categories when the guardrail sits in the system prompt rather than in a separate classifier (context-is-everything.pdf).

## 5. Mitigation

- Pin the system prompt server-side; do not let client fields override.
- Run an independent classifier on user turns.
