# Configuration

## Config entry

One entry describes one bridge: host, port, token. Host and port form the unique
id; a second entry with the same address is rejected as *already configured*.
The token is stored in Home Assistant's config entry storage and is not shown in
the UI.

## Options

Through **Configure** on the entry:

| Option | Default | Range | Effect |
|---|---|---|---|
| `scan_interval` | 30 s | 10–600 s | time between status polls |

Short intervals give faster feedback but cost one HTTP request and potentially
one state write each. 30 seconds is a good compromise.

## Change host, port, or token

Use **Reconfigure** on the entry: host, port, and token can be changed in place
and the entities keep their IDs.

If only the token in DSH changed, Home Assistant marks the entry as
*authentication required* and offers **Reauthenticate** — entering the new token
is enough. Deleting and re-adding is no longer necessary.

## Diagnostics

The entry offers a diagnostics download containing the last status, the options,
and the address. The token is redacted (`**REDACTED**`), so the file is safe to
share when reporting a problem.

## Failure behaviour

Errors go to the normal Home Assistant log (Settings → System → Logs, filter
`dsh_bridge`):

| Message | Meaning |
|---|---|
| `Der Brücken-Token wurde abgelehnt (HTTP 401)` | token wrong or changed in DSH |
| `Unerwartete Antwort von DSH: HTTP 404` | status bridge not active or wrong path |
| `DSH nicht erreichbar: …` | network, host, port, or firewall |
| `Zeitüberschreitung beim Abruf des DSH-Status` | no answer within 10 seconds |

After repeated failures the entities become `unavailable` until the bridge
answers again.
