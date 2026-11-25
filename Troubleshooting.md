# Troubleshooting

## Entities are "unavailable"

1. Is the DSH status bridge running? On the DSH host:

   ```bash
   curl -s -H "Authorization: Bearer $TOKEN" "http://<DSH-HOST>:3080/api/ha-voice/status"
   ```

2. Do host and port in the entry match?
3. Does the firewall allow outbound connections from HA to the DSH port?
4. Check the Home Assistant log (filter `dsh_bridge`) for the concrete cause.

## "Der Brücken-Token wurde abgelehnt (HTTP 401)"

- The token in the entry differs from `bridgeToken` in the DSH configuration.
- Token changed? Use **Reauthenticate** on the entry and enter the new token.

## Setup aborts with "cannot connect"

- Wrong host or port, a typo, or DSH is not running.
- The check uses the same path as regular operation, so if it fails the
  coordinator cannot poll either.
- Test with `curl -v http://<DSH-HOST>:3080/api/ha-voice/status`.

## Values are stale

- Compare the `aktualisiert` attribute with the current time.
- Check the polling interval (default 30 s, options flow).
- If `binary_sensor … verbunden = on` but `aktualisiert` is old, DSH itself is not
  updating its status.

## HACS offers no update

- There must be a GitHub **release** for the tag, not just a tag.
- Reload the repository list in HACS after a new release.

## Entities missing after an update

- Restart Home Assistant; Python modules load only at startup.
- Search the log for `dsh_bridge`; import errors name the file.

## Duplicate status sensors

An extra REST sensor `sensor.dsh_status` comes from an older setup and is not part
of this integration. It can be removed
(Developer Tools → States → `DELETE /api/states/sensor.dsh_status`).

## Logs

Settings → System → Logs, filter `dsh_bridge`, or search
`config/home-assistant.log` for `dsh_bridge`.
