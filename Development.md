# Development

## Layout

```
custom_components/dsh_bridge/
  __init__.py         setup, platform forwarding, reload on option change
  config_flow.py      config, reauth, reconfigure, options
  coordinator.py      status polling (10 s timeout)
  sensor.py           status, approvals, last answer
  binary_sensor.py    connectivity
  diagnostics.py      redacted diagnostics download
  const.py            domain, defaults, path
  manifest.json       manifest (config_flow, local_polling, version)
  strings.json        English source strings
  translations/       de.json, en.json
```

No external dependencies: only `aiohttp` and `voluptuous`, which Home Assistant
already ships. `requirements` stays empty.

## Checks

```bash
python3 -m py_compile custom_components/dsh_bridge/*.py
for f in custom_components/dsh_bridge/manifest.json \
         custom_components/dsh_bridge/strings.json \
         custom_components/dsh_bridge/translations/*.json; do
  python3 -c "import json,sys;json.load(open(sys.argv[1]))" "$f" && echo "ok $f"
done
```

Against a running bridge:

```bash
curl -s -H "Authorization: Bearer $TOKEN" "http://<DSH-HOST>:3080/api/ha-voice/status" | python3 -m json.tool
```

## Release

HACS installs releases only:

1. Bump `version` in `custom_components/dsh_bridge/manifest.json`.
2. Commit with a short description.
3. Tag `vX.Y.Z`, push it.
4. Create a GitHub **release** for exactly that tag.
5. Update in HACS.

Without step 4 HACS sees no new version.

## Conventions

- Keep entity IDs and translation keys stable; renames break automations.
- Extend the status endpoint additively and always read with defaults
  (`data.get(...)`), so older DSH versions keep working.
- Keep German and English texts in sync.
- No credentials, IP addresses, or local paths in the repository.
