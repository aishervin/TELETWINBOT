# Event Envelope — Draft

Normalize inbound activity into a versioned envelope before orchestration.

```json
{
  "schema_version": "1.0",
  "event_id": "globally-unique-id",
  "tenant_id": "tenant-reference",
  "source": {
    "platform": "telegram",
    "adapter": "bot-api",
    "identity_id": "identity-reference"
  },
  "conversation": {
    "platform_conversation_id": "opaque-reference",
    "canonical_conversation_id": "canonical-reference"
  },
  "kind": "message.received",
  "occurred_at": "2026-01-01T00:00:00Z",
  "received_at": "2026-01-01T00:00:01Z",
  "deduplication_key": "stable-adapter-key",
  "correlation_id": "task-reference",
  "payload_ref": "optional-controlled-payload-reference"
}
```

## Delivery rules
- Assume at-least-once delivery unless proven otherwise.
- Deduplicate using a stable event key.
- Ordering is scoped; global ordering across independent identities is not assumed.
- Preserve source identity and original platform identifiers.
- Minimize payload data and define retention/deletion.
- Reject unknown schema versions safely.

Examples are illustrative. Never put credentials, login codes, or unnecessary personal data in event payloads.
