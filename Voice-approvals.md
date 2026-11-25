# Voice approvals

Voice approval lives on the DSH side, not in this integration: DSH asks through
the Assist satellite when a tool needs permission. The integration only shows
*that* something is pending (`offene_freigaben`, state `wartet auf Freigabe`).

## Flow

1. A DSH tool needs an approval (for example writing outside its workspace).
2. DSH checks presence: phone tracker first, then person, then presence sensor.
3. If someone is home, the satellite asks:
   "DeepSeek Harness asks: … Should I allow that? Say yes or no."
4. "Yes" grants a **one-time** permission, "No" rejects.
5. Unclear answers get one follow-up question ("Please say only yes or no").
6. No answer, nobody home, or voice approval disabled: the next channel takes
   over — usually Telegram, otherwise the browser prompt.

The voice path deliberately runs **before** Telegram so the same question is not
asked twice. While one spoken dialog is active, further approvals go straight to
Telegram.

## Settings on the DSH side

| Field | Default | Meaning |
|---|---|---|
| `voiceApproval` | `true` | ask approvals by voice |
| `requireHome` | `true` | only ask when someone is home |
| `approvalTimeoutSeconds` | `30` | wait time for the spoken answer |
| `announceEntity` | satellite | which satellite asks and announces |

## What the integration contributes

- It shows `wartet auf Freigabe` and the number of open requests.
- It does **not** show the content of the request; that only exists in the spoken
  dialog and in DSH's approval audit.
- The `sprachfreigabe` attribute shows whether DSH uses this path.

## Limits

- The satellite handles one question at a time.
- Speech recognition must understand "yes" or "no"; anything else falls back.
- Without presence nothing is spoken (`requireHome`).
- To disable voice approvals set `voiceApproval: false`; Telegram and the browser
  remain.
