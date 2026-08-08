# Security Policy

Organization-wide default. Repositories with code may define their own `SECURITY.md`
with project-specific scope; that one takes precedence.

## Reporting

Report privately through GitHub Security Advisories on the affected repository —
use the **Security → Report a vulnerability** tab — rather than opening a public
issue.

Include what you did, what happened, and what you expected. If it involves a local
HTTP or WebSocket server, include the exact request; headers matter there.

## What to expect

These are volunteer-maintained projects, so there is no guaranteed response window.
Reports that include a concrete reproduction get handled first.

## Design guarantees

Our tools run entirely on the user's machine. These are the properties an attacker
would have to break — if you find a way to break one, that is worth reporting:

- **Read-only process access.** Where a tool reads game memory it uses
  `PROCESS_VM_READ | PROCESS_QUERY_INFORMATION` only. No `PROCESS_VM_WRITE`, no
  `SeDebugPrivilege`, no elevation. Process-writing, input-synthesis, and hooking
  APIs are absent from our repositories and CI enforces this.
- **No file modification.** Game files are opened read-only. Settings changes are
  printed as a diff for the user to apply.
- **Local servers are defended in depth.** Bound to `127.0.0.1`, with `Host` header
  validation, `Origin` allowlisting on WebSocket upgrade, and a per-session bearer
  token. IP filtering alone is not a defense — any web page the user visits can
  reach a loopback server, because the request originates from their own machine.
- **Credentials are redacted at the parser boundary.** Config files that contain
  encrypted credentials have those values replaced with a sentinel in memory, so
  they cannot reach a report, a log, or a shared diff even by accident.
- **Nothing leaves the machine.** No telemetry, no crash reporting.

## Not vulnerabilities

- **Antivirus false positives.** Expected for memory-reading tools. Use the
  antivirus false positive issue template.
- **A stale offset after a game update.** Use the engine issue template. But note:
  our engines are designed to *fail loudly* rather than report wrong values. If one
  reported plausible-looking **wrong** values instead of failing, that **is** worth
  reporting — silent corruption is the failure mode we design against.
