# Maintenance window

Everything that needs a Home Assistant restart is collected here, so the running
system is touched once and not for every small change.

## When a restart is required

- After installing or updating the integration through HACS.
- After editing files in `custom_components/dsh_bridge` by hand.

Python modules load only at startup; entities of a newer version keep running on
the old code until the restart.

## Before the window

1. Note which version is staged: HACS shows `pending-restart` with the version.
2. Check that the bridge answers (no restart needed):

   ```bash
   curl -s -H "Authorization: Bearer $TOKEN" "http://<DSH-HOST>:3080/api/ha-voice/status"
   ```

3. Announce the window: a restart interrupts Assist, the voice satellite, and
   every automation that depends on this integration for a short time.

## After the restart

1. The integration entry must be `loaded` and the device must show the new
   version.
2. Entity count and attributes:

   ```bash
   curl -s -H "Authorization: Bearer $HA_TOKEN" "http://<HA-HOST>:8123/api/states" \
     | python3 -c 'import json,sys; [print(s["entity_id"], s["state"]) for s in json.load(sys.stdin) if "deepseek_harness" in s["entity_id"]]'
   ```

3. Run the repository checks: `python3 verify_integration.py`.

## Reauthentication test

1. Rotate `bridgeToken` in the DSH configuration (keep a backup).
2. Wait one polling interval: Home Assistant marks the entry as
   *authentication required*.
3. Settings → Devices & Services → DeepSeek Harness → **Reauthenticate** and enter
   the new token.
4. Restore the old token if the test should not change anything.

## Outage test

1. Open **Reconfigure** and set a wrong port (for example `3999`).
2. After one interval `binary_sensor.deepseek_harness_verbunden` turns `off` and
   the other entities become `unavailable`.
3. **Reconfigure** back to the real port; the entities recover on the next poll.

Both tests change only configuration, never files, and need no restart.
