# Changelog

## 1.1.1 — 2026-11-25

- Repository and documentation are English; `strings.json` is now the English
  source, German stays in `translations/de.json`.

## 1.1.0 — 2026-11-25

- **Reauthenticate**: a rejected bridge token (HTTP 401) surfaces in Home
  Assistant and asks for a new token instead of leaving the entry broken.
- **Reconfigure**: host, port, and token can be changed in place; entities keep
  their IDs.
- **Diagnostics** download with the token redacted.
- Clearer coordinator error messages.

## 1.0.1 — 2026-11-25

- Sanitized repository: no local paths, IP addresses, or keys.
- `host` is required and has no baked-in default.

## 1.0.0 — 2026-11-25

- First release: status, open approvals, last answer, connectivity, config flow,
  polling interval option, German and English translations.
