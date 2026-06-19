---
title: Posixfy
---

# Posixfy

Open-source file management with POSIX permissions.

Posixfy provides a secure, Unix-native approach to web-based file management. Users authenticate through a web interface, and all file operations are executed with their mapped Unix identity — the operating system kernel enforces permission isolation.

## Projects

### posixfy-bridge

Low-level file service that performs filesystem operations with Unix UID/GID identity switching. Built in Rust with [axum](https://github.com/tokio-rs/axum).

- `setfsuid` / `setfsgid` identity switching for all file operations
- Application-level file locking with TTL expiry
- Optimistic concurrency control via mtime + size headers
- SSE-based real-time file change notifications
- HTTP Range header support for partial downloads

[View on GitHub →](https://github.com/posixfy/posixfy-bridge)

### posixfy-cloud

Web UI and authentication layer for Posixfy Bridge. Built with Go (Gin) and Vue 3.

- JWT authentication with role-based access (admin / user)
- File operations: browse, upload, download, delete, create directory
- Real-time file change notifications via SSE
- Admin panel for user management
- SQLite for persistent storage

[View on GitHub →](https://github.com/posixfy/posixfy-cloud)

## Quick Start

Both components are available as Docker images on [GitHub Container Registry](https://github.com/orgs/posixfy/packages).

```bash
# Start the Bridge service
docker pull ghcr.io/posixfy/posixfy-bridge:latest

# Start the Web UI
docker pull ghcr.io/posixfy/posixfy-cloud:latest
```

## Documentation

- [Logging & Troubleshooting](./logging) — how to view logs across the stack, request tracing, and fixes for common issues (1970 timestamps, reappearing `.DS_Store`).

## License

All Posixfy projects are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
