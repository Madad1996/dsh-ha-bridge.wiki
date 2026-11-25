# DeepSeek Harness for Home Assistant

This integration shows the status of **DeepSeek Harness (DSH)** in Home
Assistant: is a turn running, is DSH waiting for an approval, what was the last
answer, and is the bridge reachable at all.

It is a **status-only** integration. It does not control DSH, provides no
conversation agent, and does not change existing pipelines, agents, or
automations.

## Two parts

1. **The integration** in Home Assistant (`custom_components/dsh_bridge`).
2. **The bridge plugin** on the DSH host (`dsh-plugin/`), which serves the status endpoint. Set it up first: [DSH bridge setup](DSH-bridge).

## Requirements

- Home Assistant 2025.1 or newer
- DSH reachable from Home Assistant on the same network
- The DSH status bridge active (`GET /api/ha-voice/status`)
- The bridge token from the DSH configuration

## Quick start

1. HACS → Integrations → ⋮ → *Custom repositories* → this repository, category
   **Integration**.
2. Install, restart Home Assistant.
3. Settings → Devices & Services → Add integration → **DeepSeek Harness** →
   host, port (default `3080`), bridge token.

## Pages

| Page | Content |
|---|---|
| [Installation](Installation) | HACS, manual install, restart, setup |
| [Configuration](Configuration) | Fields, options, reauthentication, reconfiguration |
| [How it works](How-it-works) | Data flow, status endpoint, availability |
| [Entities](Entities) | Every entity and attribute |
| [Examples](Examples) | Dashboard cards, automations, template sensors |
| [Voice approvals](Voice-approvals) | How DSH asks for permission by voice |
| [Troubleshooting](Troubleshooting) | 401, unavailable, stale values |
| [Development](Development) | Layout, checks, release process |
| [Changelog](Changelog) | Version history |
