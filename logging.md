---
title: Logging & Troubleshooting
---

# Logging & Troubleshooting

This page covers how to view logs across the Posixfy stack and how to diagnose
common issues.

## Logging & Observability

Both services log to **stdout**, so in a containerized deployment you read them
with:

```bash
docker logs <container>          # one-shot
docker logs -f <container>       # follow
```

### posixfy-bridge (Rust)

- Log level is controlled by the `RUST_LOG` environment variable (default
  `info`). For verbose troubleshooting use `RUST_LOG=debug`.
- Every filesystem operation is logged: `list`, `read`, `write`, `delete`,
  `mkdir`, `rename` — mutating operations at `info`, reads at `debug`, and any
  failure at `error`, always including the target path and the acting UID.
- All error responses are logged (4xx at `warn`, 5xx at `error`), so a failed
  delete or permission error is never silent.

```bash
docker run -e RUST_LOG=debug ghcr.io/posixfy/posixfy-bridge:latest
```

### posixfy-cloud (Go backend)

- Structured JSON logging via `slog`, level controlled by the `LOG_LEVEL`
  environment variable (`debug` / `info` / `warn` / `error`, default `info`).
- Failures calling the bridge are logged (operation, upstream URL, request id,
  and error) instead of being silently swallowed. Any upstream response with
  status `>= 400` is logged at `warn` with the response body.

### Request tracing

An `X-Request-Id` correlation id flows **browser → cloud → bridge**. The browser
generates one per request; the cloud backend echoes/generates it and forwards it
to the bridge. To follow a single user action across both services:

```bash
docker logs posixfy-cloud  | grep <request-id>
docker logs posixfy-bridge | grep <request-id>
```

### Frontend

Failed API calls (including upload, download, and delete) are now logged to the
browser **devtools console** with the method, URL, status, and response body.

## Troubleshooting

### "Modified" time shows 1970

Fixed. The bridge previously emitted modification times in **seconds**, but the
browser's `new Date()` expects **milliseconds** — a 1000× mismatch that landed
every timestamp ~20 days after the epoch (January 1970). The bridge now emits
milliseconds and the frontend reads milliseconds. Make sure both `posixfy-bridge`
and `posixfy-cloud` are updated together.

### I deleted a file (e.g. `.DS_Store`) but it comes back after refresh

The delete itself is reliable — the bridge only reports success after the file
is actually unlinked, and delete is now idempotent (removing an already-absent
file is treated as success). If a deleted file reappears, it is one of three
causes; the new logs tell you which:

1. **An external client recreates it.** System files like `.DS_Store`, `._*`,
   and `Thumbs.db` are written by clients (e.g. a Mac with the share mounted in
   Finder) directly onto the server filesystem. Posixfy cannot prevent a remote
   OS from recreating these files. Use the **"Show hidden" toggle** (off by
   default) so they stay out of the listing. To confirm recreation, watch the
   directory on the server before and after deleting:

   ```bash
   ls -la --full-time <mount-dir> | grep DS_Store
   # delete via the UI, then run again — a fresh mtime means it was recreated
   ```

2. **The delete failed.** Now visible as an `error`-level log line in the bridge
   (with path, UID, and the OS error such as permission denied).

3. **A cached listing.** Fixed: `/api/fs/list` now sends
   `Cache-Control: no-store`, so a refresh always reflects the real directory.

---

[← Back to home](./)
