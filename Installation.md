# Installation

## With HACS

1. HACS → **Integrations** → ⋮ → **Custom repositories**.
2. Add `https://github.com/Madad1996/dsh-ha-bridge`, category **Integration**.
3. Open it in HACS and **Download**.
4. Restart Home Assistant.
5. Settings → Devices & Services → **Add integration** → *DeepSeek Harness*.

HACS only installs GitHub **releases**; a tag without a release is invisible.

## Manual

```bash
scp -r custom_components/dsh_bridge <HA-HOST>:/config/custom_components/
```

The folder must be exactly `/config/custom_components/dsh_bridge`. Restart Home
Assistant afterwards.

## Setup fields

| Field | Meaning | Example |
|---|---|---|
| Host or IP | machine running DSH | `dsh.local` or `192.0.2.10` |
| Port | DSH web port | `3080` |
| Bridge token | `bridgeToken` from the DSH configuration | long hex string |

The form validates the status endpoint before saving. On failure nothing is
stored and the reason is shown.

## Removal

1. Settings → Devices & Services → **DeepSeek Harness** → Delete.
2. HACS → Integrations → *DeepSeek Harness* → **Remove**.
3. Restart Home Assistant.

The integration adds nothing besides its config entry.
