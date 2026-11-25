# DSH bridge setup

The integration reads from a small bridge on the DSH host. Install the bridge
first, then the integration.

## 1. Prepare the bridge config

Copy `dsh-plugin/config.example.json` to a private path and fill in:

| Field | Meaning |
|---|---|
| `haUrl` | Home Assistant base URL reachable from the DSH host |
| `haToken` | Home Assistant long-lived access token |
| `bridgeToken` | shared secret; generate with `openssl rand -hex 24` |
| `presence` | sources used to decide whether the user is home (first usable wins) |
| `announceEntity` | Assist satellite for announcements and spoken approval questions |
| `agentCwd` | working directory for the voice agent |

Set permissions: `chmod 600 <config>`.

## 2. Install the plugin on DSH

1. Copy `dsh-plugin/` to a permanent location on the DSH host.
2. Install it as a bundle in the DSH profile (Plugins → Add plugin, or the plugin
   manager with that directory as target).
3. Point `configPath` in its `cordis.patch.yml` at your config file.

## 3. Verify the endpoint

```bash
curl -s -H "Authorization: Bearer $BRIDGE_TOKEN" \
  http://<DSH-HOST>:3080/api/ha-voice/status | python3 -m json.tool
```

Expect `"ok": true` and a `status` block. Without a valid token the bridge answers
`401`.

## 4. Add the integration

Settings → Devices & Services → Add integration → **DeepSeek Harness** → host,
port `3080`, and the same `bridgeToken`.

## Security

- The endpoint has no other authentication than the bearer token: keep it on a
  trusted network, never expose port `3080` to the internet.
- The Home Assistant token stays in the DSH config file, the bridge token in both
  sides; neither belongs in a repository.
- Rotating the bridge token requires reauthentication in Home Assistant, see
  [Maintenance window](Maintenance).
