# AgentRally Examples

Deployable application examples for AgentRally components.
Each top-level directory contains examples for one component.

| Component | Examples |
| --- | --- |
| [Operator](operator/README.md) | HTTP API Agent, OpenClaw and [Hermes Agent](operator/hermes/README.md) |

Start with [HTTP API Agent](operator/http-api-agent/README.md), a minimal runnable Agent
for verifying deployment, HTTP access and suspend/resume.
Its default mode returns a fixed response without model credentials.

Check the [Operator prerequisites](operator/README.md#prerequisites), then follow the [deployment order](operator/README.md#deployment-order).
Each application guide includes its configuration and verification steps.

```text
operator/
  README.md
  http-api-agent/
    image/
  openclaw/
  hermes/
```

## License

Project manifests and supporting code use the [Apache License 2.0](LICENSE).
Built applications and installed packages retain their own licenses.
